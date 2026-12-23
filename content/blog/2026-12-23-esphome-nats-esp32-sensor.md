---
title: "ESPHome on NATS: An ESP32 Sensor With Its Own Identity"
date: "2026-12-23"
author: "Brian Miller"
slug: "esphome-nats-esp32-sensor"
excerpt: "Moving an off-the-shelf ESPHome sensor onto NATS and Stone-Age.io over the air, with a key generated on the ESP32 itself"
tags: ["esphome", "esp32", "nats", "iot"]
image: "/images/blog/apollo-msr-1-sensors.jpg"
imageAlt: "Two Apollo Automation MSR-1 sensors on a countertop, one closed and one open to show its green Apollo circuit board, beside a mounting bracket"
---
![Two Apollo Automation MSR-1 sensors on a countertop, one closed and one open to show its green Apollo circuit board, beside a mounting bracket](/images/blog/apollo-msr-1-sensors.jpg)

We've enjoyed watching [Apollo Automation](https://apolloautomation.com) grow over the years. We bought a few of their [MSR-1](https://github.com/ApolloAutomation/MSR-1) sensors back when they were first getting started, and they've kept new hardware coming ever since. There's a new PoE sensor on the way now that we're interested in, the [ROOM-1](https://apolloautomation.com/products/room-1-poe-mmwave-and-air-quality-sensor), with presence and air quality in the same box.

The MSR-1 is a small ESPHome multisensor made for Home Assistant. It has an ESP32-C3, a presence radar, and sensors for temperature, humidity, pressure and light. One of ours was still on its 2023 firmware earlier this month when we sent it a new image over Wi-Fi. It rebooted, we typed an email and a password into a web page on the sensor, and it showed up on our NATS server as `M01`.

When we [introduced Stone-Age.io](https://www.816tech.com/blog/stone-age-platform) in November, we said most equipment can't hold an identity of its own, and that the day something can, you attach one to the record you already have. It turns out a sensor with 4 MB of flash can. It can also make its own private key and never hand it over, which the platform didn't support when we wrote that post.

### Creating the record

The sensor starts as a row in the inventory, same as a video server or a door controller. If you already have a `sensor` Thing Type, it's one command:

```bash
stone thing provision --code M01 --name "Apollo MSR-1 test unit" \
  --type sensor --nats-mode auto --nats-device-key
```

That prints the new Thing's email and password, once. It has a NATS user at this point but no credential, because `--nats-device-key` tells the platform to wait for the device to send a public key. In the console it's a checkbox labeled "Key held by device".

The [README](https://github.com/stone-age-io/stone-esp32#the-nats-role) lists the NATS permissions to give it. Every subject it can publish to has its own code in it, so `M01` can't send a reading that claims to be from `M02`.

### Replacing the firmware

The new image is still [ESPHome](https://esphome.io), which does the hard work of talking to the sensors. We add one component, [stone-esp32](https://github.com/stone-age-io/stone-esp32), and this is the part that concerns the platform:

```yaml
stone_esp32:
  id: stone
  web_config: true
  platform_url: https://platform.example.com
  servers: wss://nats.example.com:443
```

There's nothing in there about a particular sensor, so all three of ours run the same image. To report a value, you add an action to any sensor ESPHome can already read:

```yaml
sensor:
  - platform: wifi_signal
    name: rssi
    update_interval: 60s
    on_value:
      - stone_esp32.report:
          prop: rssi
          json: !lambda 'return to_string((int) x);'
```

At first we kept Apollo's firmware and added our component on top. That came out 22 KB too big for the sensor's 1.75 MB app partition, because Apollo's image also carries Bluetooth, the Home Assistant API and an updater. So we wrote our own config without them. Apollo publishes theirs, which saved us from working out which pin the radar was on. Ours is about 1.2 MB and boots on the partition table the sensor shipped with, so you can make the whole move over the air:

```bash
git clone https://github.com/stone-age-io/stone-esp32
cd stone-esp32/esphome
esphome compile apollo-msr-1.yaml
esphome upload apollo-msr-1.yaml --device apollo-msr-1-xxxxxx.local
```

Put your Wi-Fi and passwords in `secrets.yaml` first, and swap the example URLs for your own. The update password has to match the one on the sensor now, and the comments at the top of `apollo-msr-1.yaml` cover that.

This does take the sensor out of Home Assistant. If yours is doing a job there, leave it alone and try this on a spare. A board with more flash can do both, since the component builds alongside Home Assistant's encrypted API.

### Signing in

The sensor serves a page at `/stone`, where you fill in the platform's URL, the email and password from the provision step, a subject prefix and the NATS servers.

![M01's Stone Age settings page: connected as M01, credential from the Stone Age platform, with fields for the platform URL, the Thing's email and password, its code and its subject prefix](/images/blog/esphome-m01-stone-page.png)

*`M01`'s settings page, with an example address in the email field. The NATS servers are further down, under Advanced.*

When you save, the sensor signs in over HTTPS as its own Thing, the same way our agent does on a Linux box. It sees the platform has no key for it yet, so it generates one, writes it to flash and sends the public half. The platform signs a JWT for that key, and the sensor puts the two together into its own `.creds` and connects.

After that, everything it needs is in flash and it can restart without calling the control plane. If the control plane is down for an afternoon, sensors that have already signed in don't notice.

![ESPHome's page on M01: presence, temperature, humidity, pressure and light, the calibration settings with a chip temperature of 140.7 °F, and a Stone Age group reading Connected as M01](/images/blog/esphome-m01-device-page.png)

*ESPHome's own page on `M01`. The Stone Age group is the part we added.*

### Readings and calibration

Readings go into a KV bucket called `twin` that only devices write to. Presence goes out when it changes, and everything else once a minute. Operators get a second bucket, `twin_desired`, and the sensor watches its own keys in it.

We ended up using that for calibration. The temperature sensor sits right next to a chip running at about 140 °F, so it reads high. Apollo's 2023 firmware subtracted 7.11 °C for that and their current config subtracts 14.54 °C. The right number depends on the firmware and where you mount the sensor, so we made it a setting, in Fahrenheit:

```bash
stone kv put twin_desired thing.M01.temp_correction -- -24.5
```

The bare `--` keeps the CLI from reading a negative number as a flag. The sensor checks the value, applies it, saves it and copies it back to `twin`. If you send something out of range, it ignores you, and the console shows that what you asked for and what the sensor has don't match.

![M01's live state in the console: humidity, light, presence, pressure and temperature readings, with humidity_correction reported as 18.86 against a desired 99, and temp_correction matching at -26.17](/images/blog/esphome-m01-live-state.png)

*We asked `M01` for a humidity correction of 99. It kept 18.86.*

### Revoking a key

We tried this on an ESP32-C6 dev board running the same component, provisioned as `S03`:

```bash
stone nats-user update S03 --revoke
```

The NATS server dropped it with `User Authentication Revoked`. The board signed back in with its stored password, made a new key, and was back on the bus in about 13 seconds without restarting.

That takes care of a leaked key. A stolen device is a different problem, because whoever has it can just let it sign in again. For that, reset the Thing's password first and then revoke. We ran that one too, and the board stopped trying to connect until we gave it the new password.

### Keys the platform doesn't have

In the November post we admitted that a control plane backup is as sensitive as the live database, partly because an issued `.creds` file has the device's private seed in it. When the device holds its own key, all the database has is a public key and a signed JWT, and you can't connect with those. All three of our MSR-1s are set up this way.

![The security panel of M01's NATS identity in the console: status active, key held by device, and the public key](/images/blog/esphome-m01-key-held-by-device.png)

*The top of `M01`'s NATS identity page. The public key is the only half the platform has.*

Device-held keys went in with platform v0.21.0, nine days after that post. The agent has had them since v0.11.0, for its NATS user and its Nebula host key, so this works on Linux, Windows and FreeBSD boxes too.

The signing keys are still on the control plane: the NATS operator key, the account keys and each organization's Nebula CA. Anyone who takes over the running server can still mint new identities. Device-held keys are also off by default. You pick them when you create the identity, and the Things you already have keep the keys the platform generated for them.

### The libraries underneath

There was already a NATS client for ESP-IDF, and ours, [nats-esp32](https://github.com/stone-age-io/nats-esp32), is a hard fork of it. The family tree goes [isobit/arduino-nats](https://github.com/isobit/arduino-nats), then [daed/espidf-nats](https://github.com/daed/espidf-nats), then [debsahu/espidf-nats](https://github.com/debsahu/espidf-nats), then us.

We started by deleting code. Creating streams and buckets is an admin's job, so the device can't do it anymore. Two of the first fixes were pull requests from [SwissArmyBud](https://github.com/SwissArmyBud) that were open upstream, for [mutual TLS](https://github.com/debsahu/espidf-nats/pull/26) and [a socket leak](https://github.com/debsahu/espidf-nats/pull/28). Then we added what we needed: loading a `.creds` file as issued, NATS services, firmware updates over NATS, and generating a key on the device. CI runs it on an emulated ESP32 against a real `nats-server` on every push. There's nothing in it about our platform, so if all you want is NATS on an ESP32, help yourself.

stone-esp32 is the part that knows about Stone-Age.io: where the identity is stored, which subjects to use, how the twin works, commands and a health check. It's one C++ header of about a thousand lines, and the ESPHome component wraps it.

### Problems we ran into

By default a NATS server gives a client 2 seconds to finish its TLS handshake, and an ESP32 checking a public certificate chain can't make that. We timed it against `demo.nats.io` and against a server on our own network:

| Board | Clock | Public certificate chain | Local server, one certificate |
|---|---|---|---|
| ESP32-S3 | 160 MHz | 3255 ms | about 400 ms |
| ESP32-S3 | 240 MHz | 2278 ms | 353 ms |
| ESP32-C6 | 160 MHz | 2883 ms | 349 ms |

It's a confusing one to debug, because the board logs a successful TLS upgrade and then fails on the first read. By then the server has already hung up. If your devices connect over `tls://`, set `timeout: 10` or something a little more forgiving in the server's `tls` block.

ESPHome's encrypted API and our client also each brought their own libsodium, and ESP-IDF wouldn't build with both. We mostly used it for Ed25519 signatures, so we switched ours to [Monocypher](https://monocypher.org) and checked its signatures against libsodium's and Go's `nkeys`.

Our favorite was a build that failed on some commits and worked on others. ESPHome clones a component into a directory named with eight hex digits, and one of ours came up `5179e658`. ESP-IDF's YAML parser read that as 5179 times ten to the 658th, rounded it to infinity and rejected the manifest. By our math about one hash in 27 looks like a number to YAML. We now copy the library into a directory with a normal name, and CI builds from one called `5179e658` every time in case it comes back.

### Limits

This only runs on the ESP32 family under ESP-IDF. The platform URL has to be `https://` with a publicly trusted certificate, so the `localhost` install from the November post won't work for signing in. You can load a `.creds` file on the same page instead, but then the platform generated the key.

The seed and the password are in the chip's flash unencrypted unless you turn on ESP-IDF's flash encryption. The `/stone` page is plain HTTP behind a password, so do the setup on a network you trust.

The device can't look up its own subject prefix or server list yet, which is why the page asks. It won't pick up a role change until the next time it signs in. And while it's offline it only remembers the latest value of each reading, so if you can't afford gaps, put a gateway with a leaf node at the site to do the storing.

### Trying it

The [ESPHome guide](https://github.com/stone-age-io/stone-esp32/blob/main/docs/esphome.md) starts with the smallest config that connects and works up from there. If you'd rather write C++, the header works in a plain ESP-IDF project. So far we've run it on a C3, a C6 and an S3. If you try it on something else, let us know how it goes.

* Firmware: [github.com/stone-age-io/stone-esp32](https://github.com/stone-age-io/stone-esp32)
* NATS client: [github.com/stone-age-io/nats-esp32](https://github.com/stone-age-io/nats-esp32)
* Platform: [github.com/stone-age-io/platform](https://github.com/stone-age-io/platform)
* Docs: [docs.stone-age.io](https://docs.stone-age.io/doc/platform/device-on-its-own)
