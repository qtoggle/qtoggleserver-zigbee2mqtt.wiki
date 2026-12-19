 * [About](#about)
 * [What You Need](#what-you-need)
 * [How It Fits Together](#how-it-fits-together)
 * [Step 1: Install the Add-on](#step-1-install-the-add-on)
 * [Step 2: Set Up Mosquitto](#step-2-set-up-mosquitto)
 * [Step 3: Write the Zigbee2MQTT Config](#step-3-write-the-zigbee2mqtt-config)
 * [Step 4: Add the Containers](#step-4-add-the-containers)
 * [Step 5: Start Everything](#step-5-start-everything)
 * [Step 6: Add the Peripheral](#step-6-add-the-peripheral)
 * [Step 7: Pair and Enable Devices](#step-7-pair-and-enable-devices)
 * [Multiple Instances](#multiple-instances)
 * [Common Pitfalls](#common-pitfalls)
 * [Useful Commands](#useful-commands)

---


## About

This page shows how to run [Zigbee2MQTT](https://www.zigbee2mqtt.io/) (z2m) on a
[qToggleOS](https://github.com/qtoggle/qtoggleos) device. It also shows how to connect it to qToggleServer through
this add-on.

Everything runs in Docker containers on the same device. The page covers one z2m instance first. Then it shows how to
run more than one, for example one per floor.


## What You Need

 * A device running qToggleOS, with SSH access. See [SSH](https://github.com/ccrisan/thingos/wiki/SSH).
 * A Zigbee coordinator. This can be, for example:
    * a USB dongle, such as the Sonoff Zigbee 3.0 USB Dongle Plus;
    * a network coordinator, such as an SMLIGHT SLZB-06.
 * One coordinator for each z2m instance. Two instances can't share one coordinator.
 * Zigbee devices that z2m supports. Check them in the
   [list of supported devices](https://www.zigbee2mqtt.io/supported-devices/).

All commands below run on the qToggleOS device, as `root`.


## How It Fits Together

```
Zigbee devices <--> coordinator <--> Zigbee2MQTT <--> Mosquitto (MQTT) <--> qToggleServer (this add-on)
```

 * **Mosquitto** is the MQTT broker. z2m and qToggleServer both connect to it.
 * **Zigbee2MQTT** talks to the coordinator. It publishes device states on MQTT and listens for commands.
 * **This add-on** subscribes to the z2m topics. It turns each Zigbee device into qToggle ports.

On qToggleOS, all three run as Docker Compose services. qToggleOS starts the `qtoggleserver` service on its own. You
add Mosquitto and z2m in `/data/etc/docker-compose.yml`. qToggleOS merges that file with its own one at boot.

Everything you need to keep lives under `/data`. That is the only partition that survives OS updates.


## Step 1: Install the Add-on

Install the add-on with the `addons` command:

```bash
addons install qtoggleserver-zigbee2mqtt
```

See [Installing Add-ons](https://github.com/qtoggle/qtoggleos/wiki/Installing-Add-ons) for details. You will restart
everything in [Step 5](#step-5-start-everything), so you can skip the restart for now.


## Step 2: Set Up Mosquitto

Create the config folder:

```bash
mkdir -p /data/mosquitto
```

Create `/data/mosquitto/mosquitto.conf`:

```
listener 1883
allow_anonymous false
password_file /mosquitto/config/passwd

persistence true
persistence_location /mosquitto/data/
```

 * `listener 1883` opens the broker to your whole network. Use `listener 1883 127.0.0.1` if only this device should
   connect.
 * `allow_anonymous false` makes every client log in.
 * `persistence true` keeps retained messages when Mosquitto restarts. `/var/lib` is kept on `/data` on
   qToggleOS, so the data folder survives reboots.

Now create one MQTT user for z2m and one for qToggleServer. Pick your own passwords:

```bash
docker run --rm -v /data/mosquitto:/mosquitto/config eclipse-mosquitto:2.0.20 \
    mosquitto_passwd -b -c /mosquitto/config/passwd zigbee2mqtt <z2m-password>
docker run --rm -v /data/mosquitto:/mosquitto/config eclipse-mosquitto:2.0.20 \
    mosquitto_passwd -b /mosquitto/config/passwd qtoggleserver <qtoggleserver-password>
chmod 600 /data/mosquitto/passwd
```

Use `-c` only for the first user. It creates a new file and drops all users already in it.

See [mosquitto.conf](https://mosquitto.org/man/mosquitto-conf-5.html) and
[mosquitto_passwd](https://mosquitto.org/man/mosquitto_passwd-1.html) for all options.


## Step 3: Write the Zigbee2MQTT Config

Each z2m instance gets its own data folder. Name it after the instance, even if you plan to run only one. It makes
adding a second one easy later.

```bash
mkdir -p /data/zigbee2mqtt-1
```

Create `/data/zigbee2mqtt-1/configuration.yaml`:

```yaml
version: 5
homeassistant:
  enabled: false
frontend:
  enabled: true
  port: 8081
mqtt:
  base_topic: zigbee2mqtt-1
  server: mqtt://localhost
  user: zigbee2mqtt
  password: <z2m-password>
serial:
  port: /dev/zigbee-serial
  adapter: zstack
advanced:
  channel: 25
  pan_id: GENERATE
  ext_pan_id: GENERATE
  network_key: GENERATE
  log_level: info
  last_seen: disable
availability:
  enabled: true
  active:
    timeout: 60
  passive:
    timeout: 1500
device_options:
  retain: true
  optimistic: false
```

What each part does, and why it is set this way:

| Setting | Why |
|---|---|
| `homeassistant.enabled: false` | The add-on doesn't use Home Assistant discovery. It only adds MQTT traffic. |
| `frontend.port: 8081` | The z2m web UI. The default port is 8080. Give each instance its own port. |
| `mqtt.base_topic` | The root MQTT topic of this instance. It must match `mqtt_base_topic` in the add-on. |
| `mqtt.server` | Mosquitto runs on the same device, on the host network, so `localhost` works. |
| `serial.port` | The coordinator, as seen inside the container. See [Step 4](#step-4-add-the-containers). |
| `serial.adapter` | The coordinator type. `zstack` is for Texas Instruments chips (Sonoff Dongle Plus, SMLIGHT SLZB-06). Use `ember` for Silicon Labs chips (Sonoff Dongle-E). |
| `advanced.channel` | The Zigbee channel. Pick one of 11, 15, 20 or 25. Pick it away from your WiFi channels. |
| `pan_id`, `ext_pan_id`, `network_key` | `GENERATE` makes z2m create random values at first start. z2m then writes them back into this file. |
| `log_level: info` | `debug` logs grow fast and wear out the SD card. Turn it on only while you look for a problem. |
| `last_seen: disable` | The add-on doesn't use it. |
| `availability.enabled: true` | **Required.** The add-on uses it to mark ports online or offline. |
| `device_options.retain: true` | **Strongly advised.** The add-on doesn't ask devices for their state at startup. It uses the retained MQTT messages instead. |
| `device_options.optimistic: false` | **Strongly advised.** Ports then show what the device reports, not what was last sent to it. |

The `active` and `passive` timeouts are in minutes. `active` is for mains powered devices, `passive` for battery
powered ones. The z2m defaults are 10 and 1500 (25 hours). The example gives mains powered devices one hour.

If you use a network coordinator, set its address as the serial port:

```yaml
serial:
  port: tcp://<coordinator-host>:6638
  adapter: zstack
```

See [Configuration](https://www.zigbee2mqtt.io/guide/configuration/),
[Adapter settings](https://www.zigbee2mqtt.io/guide/configuration/adapter-settings.html),
[Zigbee network](https://www.zigbee2mqtt.io/guide/configuration/zigbee-network.html) and
[Devices and groups](https://www.zigbee2mqtt.io/guide/configuration/devices-groups.html) in the z2m docs.
[All settings](https://www.zigbee2mqtt.io/guide/configuration/all-settings.html) lists every option.


## Step 4: Add the Containers

First, find the stable path of your USB dongle:

```bash
ls -l /dev/serial/by-id/
```

You should see something like this:

```
usb-Silicon_Labs_Sonoff_Zigbee_3.0_USB_Dongle_Plus_0001-if00-port0 -> ../../ttyUSB0
```

Use the `/dev/serial/by-id/...` path, not `/dev/ttyUSB0`. The `ttyUSB` number can change after a reboot. If the folder
is missing, the OS has no driver for your dongle's USB chip.

Create `/data/etc/docker-compose.yml`:

```yaml
services:
  mosquitto:
    image: eclipse-mosquitto:2.0.20
    hostname: mosquitto
    container_name: mosquitto
    restart: unless-stopped
    network_mode: host
    volumes:
      - /data/mosquitto:/mosquitto/config
      - /var/lib/mosquitto:/mosquitto/data
      - /var/log/mosquitto:/mosquitto/log

  zigbee2mqtt-1:
    image: koenkk/zigbee2mqtt:${ZIGBEE2MQTT_VERSION}
    hostname: zigbee2mqtt-1
    container_name: zigbee2mqtt-1
    restart: unless-stopped
    network_mode: host
    depends_on:
      - mosquitto
    volumes:
      - /data/zigbee2mqtt-1:/app/data
      - /run/udev:/run/udev:ro
    devices:
      - /dev/serial/by-id/<your-dongle>:/dev/zigbee-serial
```

 * `network_mode: host` lets the containers reach each other, and qToggleServer, on `localhost`.
 * The `devices` line maps your dongle to `/dev/zigbee-serial` inside the container. That is the path in
   `configuration.yaml`.
 * `/run/udev` lets z2m detect the adapter.
 * For a network coordinator, leave out the `devices` section.

See [Docker installation](https://www.zigbee2mqtt.io/guide/installation/02_docker.html) in the z2m docs.

Create `/data/etc/docker-compose.env` with the z2m version:

```
ZIGBEE2MQTT_VERSION=2.14.2
```

Pick a real version from the [z2m releases](https://github.com/Koenkk/zigbee2mqtt/releases). Don't use `latest`.
qToggleOS pulls the images at every boot. With `latest`, a reboot can upgrade z2m when you don't expect it.


## Step 5: Start Everything

Restart the Docker Compose project:

```bash
service dockercompose restart
```

This also restarts qToggleServer, so it loads the add-on you installed in [Step 1](#step-1-install-the-add-on).

Check that all containers run:

```bash
docker ps
```

Then check the z2m log:

```bash
docker logs -f zigbee2mqtt-1
```

Look for a line saying z2m connected to MQTT and started. If it fails, see [Common Pitfalls](#common-pitfalls).

You can now open the z2m web UI at `http://<device-ip>:8081`.

Make a backup of `/data/zigbee2mqtt-1` now. It holds the network key and the coordinator backup. If you lose them, you
have to pair every device again.


## Step 6: Add the Peripheral

In the qToggleServer web app, open *Peripherals* and click *Add Peripheral*. Fill in:

 * **Driver**: `qtoggleserver.zigbee2mqtt.Zigbee2MQTTClient`
 * **Display Name**: something like `Zigbee`
 * **Parameters**:

```json
{
    "mqtt_server": "localhost",
    "mqtt_username": "qtoggleserver",
    "mqtt_password": "<qtoggleserver-password>",
    "mqtt_client_id": "qtoggleserver-1",
    "mqtt_base_topic": "zigbee2mqtt-1",
    "bridge_prefix": "z2m-1."
}
```

 * `mqtt_base_topic` must match `mqtt.base_topic` in `configuration.yaml`.
 * `mqtt_client_id` must be unique on the broker. See [Multiple Instances](#multiple-instances).
 * `bridge_prefix` goes in front of the bridge port id. With the value above, the port is `z2m-1.permit_join`.

Leave **Name** empty unless you have a reason to set it. See
[The peripheral name renames all ports](#the-peripheral-name-renames-all-ports).

You can also add the peripheral in `qtoggleserver.conf`, under `peripherals`. The web app can't edit it then. See
[Peripheral Drivers](https://github.com/qtoggle/qtoggleserver/wiki/Peripheral-Drivers).

All parameters are listed in the [README](https://github.com/qtoggle/qtoggleserver-zigbee2mqtt#peripheral-driver--parameters).

### Device Config

Some devices expose more properties than you want as ports. Others hide useful ones as attributes. Use
`device_config` to fix this per device. Keys are z2m friendly names, and can use wildcards:

```json
{
    "mqtt_server": "localhost",
    "...": "...",
    "device_config": {
        "*_light*": {
            "rename_properties": {
                "state_relay_left": "relay_1",
                "state_relay_right": "relay_2"
            },
            "force_attribute_properties": ["switch_type", "countdown", "do_not_disturb"]
        },
        "*_thermostat": {
            "force_attribute_properties": ["local_temperature_calibration", "min_temperature*", "max_temperature*"]
        },
        "*_water_sensor": {
            "force_port_properties": ["battery_low"]
        }
    }
}
```

 * `force_port_properties` turns a config or diagnostic property into its own port. `battery_low` is a good example.
   You can then use it in expressions or notifications.
 * `force_attribute_properties` moves a property off its own port. It becomes an attribute of the device's main port.
 * `rename_properties` changes the port or attribute name. Keys are regular expressions, matched on the full
   property path.

This works best when you name your devices with a pattern, such as `kitchen_light` or `garage_water_sensor`. See
[Device Configuration](https://github.com/qtoggle/qtoggleserver-zigbee2mqtt#device-configuration) for all options.


## Step 7: Pair and Enable Devices

1. In qToggleServer, open *Ports* and find `z2m-1.permit_join`. Enable it, then turn it on. Pairing stays open for
   240 seconds (see `permit_join_timeout`).
2. Reset or pair your Zigbee device, following its manual.
3. In the z2m web UI, give the device a friendly name, such as `kitchen_light`. Use only lowercase letters, digits and
   underscores. See [Friendly names become port ids](#friendly-names-become-port-ids).
4. Back in qToggleServer, a port named after the device shows up, such as `kitchen_light`. This is the device's main
   port. Enable it, then turn it on.
5. The device's other ports now show up, such as `kitchen_light.state`. Enable the ones you need.

Turning the main port on stores `qtoggleserver: {enabled: true}` in the device's z2m options. Turn it off to hide the
device's ports again.

You can also rename a device from qToggleServer. Set the *Friendly Name* attribute of its main port. Set it to an empty
value to remove the device from z2m.


## Multiple Instances

Each z2m instance runs its own Zigbee network, on its own coordinator. A common reason to run more than one is range:
one coordinator per floor, for example.

### What must differ

| Where | Setting | Example: instance 1 | Example: instance 2 |
|---|---|---|---|
| Docker Compose | service and container name | `zigbee2mqtt-1` | `zigbee2mqtt-2` |
| Docker Compose | data folder | `/data/zigbee2mqtt-1` | `/data/zigbee2mqtt-2` |
| Docker Compose | coordinator | USB dongle A | USB dongle B, or a network coordinator |
| z2m | `mqtt.base_topic` | `zigbee2mqtt-1` | `zigbee2mqtt-2` |
| z2m | `frontend.port` | `8081` | `8082` |
| z2m | `advanced.channel` | `25` | `15` |
| z2m | `pan_id`, `ext_pan_id`, `network_key` | generated | generated (different) |
| Add-on | `mqtt_base_topic` | `zigbee2mqtt-1` | `zigbee2mqtt-2` |
| Add-on | `mqtt_client_id` | `qtoggleserver-1` | `qtoggleserver-2` |
| Add-on | `bridge_prefix` | `downstairs-z2m.` | `upstairs-z2m.` |
| Both | device friendly names | `kitchen_light` | `bedroom_light` |

Mosquitto and the MQTT users can be shared by all instances.

### Example

This adds a second instance that uses a network coordinator. Add it to `/data/etc/docker-compose.yml`:

```yaml
  zigbee2mqtt-2:
    image: koenkk/zigbee2mqtt:${ZIGBEE2MQTT_VERSION}
    hostname: zigbee2mqtt-2
    container_name: zigbee2mqtt-2
    restart: unless-stopped
    network_mode: host
    depends_on:
      - mosquitto
    volumes:
      - /data/zigbee2mqtt-2:/app/data
      - /run/udev:/run/udev:ro
```

Create `/data/zigbee2mqtt-2/configuration.yaml`. Start from the template in
[Step 3](#step-3-write-the-zigbee2mqtt-config), and change these parts:

```yaml
frontend:
  enabled: true
  port: 8082
mqtt:
  base_topic: zigbee2mqtt-2
  # ...
serial:
  port: tcp://<coordinator-host>:6638
  adapter: zstack
advanced:
  channel: 15
  pan_id: GENERATE
  ext_pan_id: GENERATE
  network_key: GENERATE
  # ...
```

Then add a second peripheral in qToggleServer:

```json
{
    "mqtt_server": "localhost",
    "mqtt_username": "qtoggleserver",
    "mqtt_password": "<qtoggleserver-password>",
    "mqtt_client_id": "qtoggleserver-2",
    "mqtt_base_topic": "zigbee2mqtt-2",
    "bridge_prefix": "z2m-2."
}
```

Restart with `service dockercompose restart`.

### Keep device names unique across instances

Each peripheral makes port ids from the z2m friendly names. The `bridge_prefix` only applies to the `permit_join` port.
So two devices called `kitchen_light` on two instances want the same port id. The second one fails to load, and the
qToggleServer log says `A port with id kitchen_light already exists`.

You have two ways out:

 * Keep friendly names unique across all instances. This is the simplest way. Names like `upstairs_bathroom_light`
   help.
 * Set a **Name** on each peripheral, such as `up` and `down`. Port ids then become `up.kitchen_light`,
   `down.kitchen_light`, and so on. Decide this before you use the ports anywhere. See
   [The peripheral name renames all ports](#the-peripheral-name-renames-all-ports).


## Common Pitfalls

### All ports stay offline

The add-on marks a device online only after z2m reports it online. Make sure `availability.enabled` is `true` in
`configuration.yaml`.

### Ports have no value after a restart

The add-on doesn't ask devices for their state when qToggleServer starts. It relies on the retained MQTT messages. Set
`device_options.retain: true` in `configuration.yaml`. Battery powered devices only report when they wake up, so they
need retain the most.

### Ports show a value the device never reached

With `optimistic` on, z2m reports the new state right after a command, before the device confirms it. If the command is
lost, the port is wrong. With `retain` on, the wrong value even survives restarts. Set
`device_options.optimistic: false`. If you use z2m groups, set `optimistic: false` on them too.

### Two peripherals keep disconnecting each other

Both peripherals use the same `mqtt_client_id`. The broker allows one connection per client id. It drops the old one
each time the other connects. Give each peripheral its own client id. The default is `qtoggleserver`, so set it
explicitly when you have more than one.

### "A port with id ... already exists"

Two instances without a `bridge_prefix` both create a `permit_join` port. Set a different `bridge_prefix` on each.
Duplicate device names cause the same error. See
[Keep device names unique across instances](#keep-device-names-unique-across-instances).

### The second instance copied the first one's network

Don't copy the data folder or `configuration.yaml` of a working instance. After the first start, that file holds the
real `pan_id`, `ext_pan_id` and `network_key`. A copy makes two networks with the same ids and key, and they interfere.
Start each new instance with a fresh `configuration.yaml`, with these three set to `GENERATE`.

### z2m can't open the dongle after a reboot

You used `/dev/ttyUSB0` or `/dev/ttyACM0`, and the number changed. Use the `/dev/serial/by-id/...` path in
`docker-compose.yml`.

If you have two identical dongles, they can show the same `by-id` name. The dongle in this page's example has the
serial number `0001`, for instance. Use the `/dev/serial/by-path/...` paths then. They are tied to the USB port the
dongle is plugged into.

### z2m fails with "address in use", or the web UI doesn't open

All containers share the host network. Each z2m web UI needs its own port, and none can use a port that is already in
use. qToggleServer uses port 80 on qToggleOS. The z2m default is 8080. Use 8081, 8082 and so on.

### Friendly names become port ids

Port ids may only have letters, digits, hyphens, underscores and dots. They must start with a letter or an underscore,
and can be at most 64 characters long. A friendly name with spaces or other characters
gives an invalid port id. Don't use `/` either. z2m allows it, but the add-on reads the first `/` in a topic as the end
of the device name. Use names like `kitchen_light`.

A device that has no friendly name gets a port id made from its address, such as `device_a4c1389101403b5c`. Rename it
in z2m before you enable its ports.

### Renaming a device in z2m breaks expressions

Port ids follow the friendly name. If you rename `kitchen_light` to `kitchen_main_light`, all its port ids change.
Expressions, dashboards and other settings that use the old ids stop working. Choose names before you use the ports.

### The peripheral name renames all ports

If you set or change a peripheral's **Name**, every port id of that peripheral gets the new name in front. The same
thing happens as when you rename a device: expressions and dashboards that use the old ids break.

### The z2m channel is hard to change later

Changing the channel of an existing network may mean you have to pair some devices again. Some devices don't support
it at all. Pick the channel before you pair anything. Keep it away from your WiFi channels. If you run two instances,
put them on different channels. See
[Improve network range and stability](https://www.zigbee2mqtt.io/advanced/zigbee/02_improve_network_range_and_stability.html).

### The SD card fills up

`log_level: debug` writes a lot. On a busy network it can reach more than 100 MB over a few days. Use `info`, and
switch to `debug` only while you look for a problem. See
[Logging](https://www.zigbee2mqtt.io/guide/configuration/logging.html).

### The device needs the internet at boot

qToggleOS pulls all images when it starts Docker Compose. Pin exact versions in `/data/etc/docker-compose.env`, so a
reboot doesn't upgrade anything on its own. Don't add `QTOGGLESERVER_VERSION` there unless you want to override the
version that qToggleOS picks.

### z2m starts its setup page

z2m 2.x starts a setup page on port 8080 at its first start, if it finds no config. Write `configuration.yaml` before
you start the container, as shown in [Step 3](#step-3-write-the-zigbee2mqtt-config).


## Useful Commands

```bash
# Show the containers and their state
docker ps

# Follow a z2m log
docker logs -f zigbee2mqtt-1

# Restart one container
docker restart zigbee2mqtt-1

# Restart the whole Docker Compose project, qToggleServer included
service dockercompose restart

# Watch all MQTT messages of one instance
docker exec -it mosquitto mosquitto_sub -u qtoggleserver -P <qtoggleserver-password> -t 'zigbee2mqtt-1/#' -v

# Upgrade the add-on
addons upgrade qtoggleserver-zigbee2mqtt
```

To upgrade z2m, change `ZIGBEE2MQTT_VERSION` in `/data/etc/docker-compose.env`. Then run
`service dockercompose restart`. Back up the z2m data folders first.

To see the add-on's own logs, set `mqtt_logging` or `bridge_logging` to `true` in the peripheral parameters. The logs
go into the qToggleServer log:

```bash
docker logs -f qtoggleserver
```
