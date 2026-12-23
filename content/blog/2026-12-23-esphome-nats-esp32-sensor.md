---
title: "ESPHome on NATS: An ESP32 Sensor With Its Own Identity"
date: "2026-12-23"
author: "Brian Miller"
slug: "esphome-nats-esp32-sensor"
excerpt: "Moving an off-the-shelf ESPHome sensor onto NATS and Stone-Age.io over the air, with a key generated on the ESP32 itself"
tags: ["esphome", "esp32", "nats", "iot"]
image: "/images/blog/esphome-on-nats.jpg"
imageAlt: "Illustration of a Stonehenge-like stone circle at dusk with an ESP32 board set into the largest stone, circuit traces and cables running between the stones, and a stone console showing ESPHome connected to NATS"
---
![Illustration of a Stonehenge-like stone circle at dusk with an ESP32 board set into the largest stone, circuit traces and cables running between the stones, and a stone console showing ESPHome connected to NATS](/images/blog/esphome-on-nats.jpg)

Apollo Automation's [MSR-1](https://github.com/ApolloAutomation/MSR-1) is a small ESPHome multisensor made for Home Assistant. It has an ESP32-C3, a presence radar, and sensors for temperature, humidity, pressure and light. One of ours was still on its 2023 firmware when we sent it a new image over Wi-Fi earlier this month. It booted, we typed an email and a password into a web page the sensor serves, and it came up on our NATS server as `M01`.

When we [introduced Stone-Age.io](https://www.816tech.com/blog/stone-age-platform) in November, we said most equipment can't hold an identity of its own, and that the day something can, you attach one to the record you already have. A sensor with 4 MB of flash can. It can also generate its own private key and keep it, which the platform didn't support when we wrote that post.

### Creating the record

The sensor starts as a row in the inventory, the same as a video server or a door controller would. With a `sensor` Thing Type already defined, it's one command:

```bash
stone thing provision --code M01 --name "Apollo MSR-1 test unit" \
  --type sensor --nats-mode auto --nats-device-key
```

That prints an email and a password for the new Thing, once. The row has a NATS user attached, but no credential exists yet, because `--nats-device-key` tells the platform to wait for the device to send a public key. In the console it's a checkbox labeled "Key held by device".

The [README](https://github.com/stone-age-io/stone-esp32#the-nats-role) lists the NATS permissions a device like this needs. Every subject on the publish side contains the device's own code, so with that list in place `M01` has no way to write a reading that claims to come from `M02`.

### Replacing the firmware

The new image is still [ESPHome](https://esphome.io), which does the hard work of talking to the sensors, with one extra component, [stone-esp32](https://github.com/stone-age-io/stone-esp32). The part that concerns the platform is short:

```yaml
stone_esp32:
  id: stone
  web_config: true
  platform_url: https://platform.example.com
  servers: wss://nats.example.com:443
```

Nothing in it identifies a particular sensor, so all three of ours run the same image. Reporting a value is an action on any sensor ESPHome already knows how to read:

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

Our first attempt kept Apollo's firmware and added the component on top. The result was 22 KB too big for the sensor's 1.75 MB app partition, since Apollo's image also carries Bluetooth, the Home Assistant API and an updater. Apollo publishes its ESPHome configuration, which is how we knew which pin the radar was on, so we wrote a separate config from those hardware details and left the rest out. It comes to about 1.2 MB and boots on the partition table the sensor shipped with, so the whole move happens over the air:

```bash
git clone https://github.com/stone-age-io/stone-esp32
cd stone-esp32/esphome
esphome compile apollo-msr-1.yaml
esphome upload apollo-msr-1.yaml --device apollo-msr-1-xxxxxx.local
```

Before compiling, put your Wi-Fi and passwords in `secrets.yaml` and your own URLs in place of the example ones. The comments at the top of `apollo-msr-1.yaml` cover the update password, which has to match what's on the sensor now.

This does take the sensor out of Home Assistant. If yours is doing a job there, leave it alone and try this on a spare. The component also builds alongside Home Assistant's encrypted API, so a board with more flash can run both.

### Signing in

The sensor serves a page at `/stone`. It asks for the platform's URL, the email and password from the provision step, a subject prefix (`sensor.M01` for this one) and the NATS servers.

![M01's Stone Age settings page: connected as M01, credential from the Stone Age platform, with fields for the platform URL, the Thing's email and password, its code and its subject prefix](/images/blog/esphome-m01-stone-page.png)

*`M01`'s settings page, with an example address in the email field. The NATS servers are further down, under Advanced.*

After you save, the sensor signs in over HTTPS as its own Thing, which is how our agent does it on a Linux box. It sees that the platform has no key for it, generates a seed from the chip's random number generator, writes that to flash and sends the public half. The platform signs a JWT for the key. The sensor puts the JWT and the seed together into its own `.creds` and connects.

From then on it has everything it needs in flash and restarts without calling the control plane. If the control plane is down for an afternoon, sensors that have already signed in don't notice.

![ESPHome's page on M01: presence, temperature, humidity, pressure and light, the calibration settings with a chip temperature of 140.7 °F, and a Stone Age group reading Connected as M01](/images/blog/esphome-m01-device-page.png)

*ESPHome's own page on `M01`. The Stone Age group is the part we added.*

### Readings and calibration

Readings go into a KV bucket called `twin`, which only devices write. Presence is sent when it changes, and the rest once a minute. Operators write to a second bucket, `twin_desired`, and the sensor watches its own keys there.

We ended up using that for calibration. The temperature sensor sits next to a chip running at about 140 °F, so the raw reading is high. Apollo's 2023 firmware subtracted 7.11 °C to compensate, and its current config subtracts 14.54 °C. The right number depends on the firmware and on where the sensor is mounted, so we made it a setting (ours is in Fahrenheit):

```bash
stone kv put twin_desired thing.M01.temp_correction -- -24.5
```

The bare `--` is there because the CLI would otherwise read a negative number as a flag. The sensor checks the value, applies it, saves it across restarts and copies it back to `twin`. If you send 99, which is out of range, it changes nothing and copies nothing back, and the console shows the desired and reported values disagreeing.

![M01's live state in the console: humidity, light, presence, pressure and temperature readings, with humidity_correction reported as 18.86 against a desired 99, and temp_correction matching at -26.17](/images/blog/esphome-m01-live-state.png)

*`M01` in the console. We asked for a humidity correction of 99, which is outside the range the sensor accepts, so it kept 18.86 and the console flags the difference. The temperature correction matches.*

### Revoking a key

We tested this on an ESP32-C6 development board running the same component, provisioned as `S03`:

```bash
stone nats-user update S03 --revoke
```

The NATS server disconnected the board with `User Authentication Revoked`. The board signed in to the platform again with its stored password, generated a new key, enrolled it, and was back on the bus in about 13 seconds without restarting.

That's what you want if a key leaked. It's no help if the device itself was stolen, because whoever has it can let it sign in and enroll a new key. In that case reset the Thing's password first and then revoke. We ran that on the same board, and it stopped trying to connect until we gave it the new password.

### Keys the platform doesn't have

The November post admitted that a control plane backup is as sensitive as the live database, partly because an issued `.creds` file contains the device's private seed. For a Thing that holds its own key, the database has a public key and a signed JWT, and you can't connect with those. A stolen backup has no working credential for that device. All three of our MSR-1s are set up this way, and the platform's record for `M01` has no seed and no `.creds` file in it.

![The security panel of M01's NATS identity in the console: status active, key held by device, and the public key](/images/blog/esphome-m01-key-held-by-device.png)

*The top of `M01`'s NATS identity page. The platform shows the public key because that's the only half it has.*

Device-held keys arrived in platform v0.21.0, nine days after that post. The agent has supported them since v0.11.0 for both its NATS user and its Nebula host key, so it covers the Linux, Windows and FreeBSD boxes as well as the microcontrollers.

The signing keys are still on the control plane: the NATS operator key, the account keys and each organization's Nebula CA. Anyone who takes over the running server can still mint new identities. Holding keys on the device is also off by default and has to be chosen when the identity is created. Things you already have keep the keys the platform generated for them.

### The libraries underneath

There was already a NATS client for ESP-IDF, and ours is a hard fork of it. [nats-esp32](https://github.com/stone-age-io/nats-esp32) comes from [debsahu/espidf-nats](https://github.com/debsahu/espidf-nats), which came from [daed/espidf-nats](https://github.com/daed/espidf-nats), which was ported from [isobit/arduino-nats](https://github.com/isobit/arduino-nats).

We started by deleting. Creating streams and buckets is an admin's job, so those calls are gone from the device. Two of the first fixes were pull requests by [SwissArmyBud](https://github.com/SwissArmyBud) that were open upstream, for [mutual TLS](https://github.com/debsahu/espidf-nats/pull/26) and [a socket leak](https://github.com/debsahu/espidf-nats/pull/28). Then we added what a device does need: loading a `.creds` file as issued, NATS services, firmware updates over NATS, and generating its own key. CI runs the client on an emulated ESP32 against a real `nats-server` on every push. It knows nothing about our platform, so you can use it if all you want is NATS on an ESP32.

stone-esp32 is the layer that does know: where the identity is stored, which subjects to use, how the twin works, commands and a health check. It's one C++ header of about a thousand lines, and the ESPHome component is a wrapper around it.

### Problems we ran into

A NATS server gives a client 2 seconds to finish its TLS handshake by default, and an ESP32 verifying a public certificate chain needs longer than that. We measured it against `demo.nats.io` and against a server on our own network:

| Board | Clock | Public certificate chain | Local server, one certificate |
|---|---|---|---|
| ESP32-S3 | 160 MHz | 3255 ms | about 400 ms |
| ESP32-S3 | 240 MHz | 2278 ms | 353 ms |
| ESP32-C6 | 160 MHz | 2883 ms | 349 ms |

The error is confusing when it happens. The board finishes its side, logs a successful TLS upgrade, and then fails on the first read because the server has already hung up. If your devices connect to NATS over `tls://`, set `timeout: 10` in the server's `tls` block.

ESP-IDF also refused to build our NATS client next to ESPHome's encrypted API, because each brought its own package of libsodium. We used it mainly for Ed25519 signatures, so we replaced ours with [Monocypher](https://monocypher.org) and checked its signatures against libsodium's and against Go's `nkeys`.

Then there was a build that failed on some commits and worked on others. ESPHome clones a component into a directory named with eight hex digits from a hash, and that name ends up in a YAML manifest. One of ours was `5179e658`. ESP-IDF's YAML parser read it as 5179 times ten to the 658th, rounded that to infinity, and rejected the manifest as invalid. By our math about one hash in 27 looks like a number to YAML. We now copy the library into a directory called `stone-esp32`, and CI builds it from a directory named `5179e658` every time so we find out if it comes back.

### Limits

It's for the ESP32 family under ESP-IDF only. The platform URL has to be `https://` with a publicly trusted certificate, so the `localhost` install from the November post won't work for sign-in. You can load a `.creds` file on the same page instead, though then the platform generated the key.

The seed and the password sit in the chip's flash unencrypted unless you turn on ESP-IDF's flash encryption. The `/stone` page is plain HTTP behind a password, so do the setup on a network you trust.

The device can't look up its own subject prefix or server list yet, which is why the page asks for them. A role change on the platform doesn't reach the device until its next sign-in. And while it's offline it remembers only the latest value of each reading, so if you can't afford gaps, put a gateway with a leaf node at the site and let that do the storing.

### Trying it

The [ESPHome guide](https://github.com/stone-age-io/stone-esp32/blob/main/docs/esphome.md) starts with the smallest config that connects and works up. If you'd rather write C++, the header works in a plain ESP-IDF project. We've had it on three kinds of ESP32 so far, the C3, the C6 and the S3, and if you try it on something else we'd like to know how it went.

* Firmware: [github.com/stone-age-io/stone-esp32](https://github.com/stone-age-io/stone-esp32)
* NATS client: [github.com/stone-age-io/nats-esp32](https://github.com/stone-age-io/nats-esp32)
* Platform: [github.com/stone-age-io/platform](https://github.com/stone-age-io/platform)
* Docs: [docs.stone-age.io](https://docs.stone-age.io/doc/platform/device-on-its-own)
