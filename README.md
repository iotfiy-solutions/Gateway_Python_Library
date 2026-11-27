# IOTFIY Python Library Guide

## How it works

IOTFIY connects your Raspberry Pi (3 / 4 / 5) to the IOTFIY dashboard. You link your variables once, then call `launch()` inside a `while True` loop.

| You call | What it does |
|---|---|
| `IOTFIY.config()` | Saves WiFi name, WiFi password and Device ID |
| `IOTFIY.begin()` | Prepares the server connection (does not connect yet) |
| `IOTFIY.write()` | Sends your variable's value |
| `IOTFIY.read()` | Puts the dashboard's value into your variable |
| `IOTFIY.launch()` | Connects, reconnects, receives commands, sends data |

Order in every script: `config()` → `begin()` → `write()` / `read()` → `launch()` in the loop.

## Quick start

You need a Raspberry Pi 3, 4 or 5 with internet, and a Device ID.

**Where to get your Device ID:** open the IOTFIY gateway dashboard at [gateway.iotfiysolutions.com](https://gateway.iotfiysolutions.com), sign in and create a device. The dashboard gives you its Device ID.

1. `pip install iotfiy`
2. Install the one package it needs, `paho-mqtt`: `pip install paho-mqtt`
3. Save the script below as `main.py` and fill in your three values.
4. Run `python3 main.py`. Stop it with Ctrl+C.

```python
import time
from iotfiy import IOTFIY

IOTFIY.config("YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD", "YOUR_DEVICE_ID")
IOTFIY.begin()

while True:
    IOTFIY.launch()
    time.sleep(0.01)
```

## config(ssid, password, device_id)

| Parameter | Meaning |
|---|---|
| `ssid` | Your WiFi name |
| `password` | Your WiFi password |
| `device_id` | Your device's ID, plain or Base64 |

## begin()

Prepares the server connection and the handler for incoming commands. It raises `ValueError` if `config()` is missing or the Device ID is empty. The connection happens later, in `launch()`.

## write(): device to dashboard

`write()` links a variable to the dashboard. Call it once, before the loop. After that, just change the value; `launch()` sends it.

```python
sensorValue = [0.0]                         # a one-element list

IOTFIY.write("pin6", sensorValue)           # before the loop
sensorValue[0] = 25.5                       # change it like this
```

Always define your variable as a one-element list. It replaces Arduino's `&`: the library keeps the list, so it always sees the latest value. Change the value with `[0]`.

```python
sensorValue[0] = 25.5    # correct
sensorValue = 25.5       # wrong: the library no longer sees your changes
```

The first value sets the type:

| You define | Type |
|---|---|
| `[0.0]` | float |
| `[0]` | integer |
| `[False]` | boolean |

## All the ways to write it

### 1. Pin only (the pin is also used as the name)

```python
IOTFIY.write("pin6", value)
IOTFIY.write("pin6", value, store=True)
IOTFIY.write("pin6", value, 0, 100)
IOTFIY.write("pin6", value, 0, 100, store=True)
```

### 2. Name + pin

```python
IOTFIY.write("temperature", "pin6", value)
IOTFIY.write("temperature", "pin6", value, store=True)
IOTFIY.write("temperature", "pin6", value, 0, 100)
IOTFIY.write("temperature", "pin6", value, 0, 100, store=True)
```

### 3. Name + type + pin

```python
IOTFIY.write("temperature", "float", "pin6", value)
IOTFIY.write("temperature", "float", "pin6", value, store=True)
IOTFIY.write("temperature", "float", "pin6", value, 0, 100)
IOTFIY.write("temperature", "float", "pin6", value, 0, 100, store=True)
```

## Parameters

| Parameter | Meaning |
|---|---|
| `name` | Label for the value. Optional |
| `type` | `"float"`, `"integer"` or `"boolean"`. Optional; normally taken from your variable |
| `pin` | Channel name, such as `"pin6"`. A label, not a GPIO setting |
| `value` | Your one-element list |
| `min, max` | Optional range (see warning below) |
| `store=True` | Save history on the server (InfluxDB). Default is `False` |

Write `store=True`, not just `True`; a plain `True` raises `TypeError`.

## min and max wrap the value

The range does not stop at the limit. It jumps to the other end and changes your variable:

- With range 0 to 100, a value of 101 becomes 0.
- A value of -1 becomes 100.

To stop at the limit instead, leave out min/max and use `value[0] = max(0, min(100, value[0]))`.

## Sending text

`write()` does not accept text. Use `publishStringOutput()`:

```python
IOTFIY.publishStringOutput("status", "V2", "Motor running")
```

It sends immediately, every time you call it, so call it only when the text changes. It returns `False` if the server is not connected.

## read(): dashboard to device

`read()` links a variable to a dashboard control. When a command arrives, the library updates your list. You then use `value[0]` to drive your hardware.

```python
import time
from gpiozero import LED
from iotfiy import IOTFIY

relay = LED(17)                   # GPIO17
relayState = [False]

IOTFIY.config("YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD", "YOUR_DEVICE_ID")
IOTFIY.begin()
IOTFIY.read("V1", relayState)

while True:
    IOTFIY.launch()
    relay.value = relayState[0]
    time.sleep(0.01)
```

## All the ways to write it

### 1. Pin only

```python
IOTFIY.read("V5", value)
IOTFIY.read("V5", value, 0, 100)
```

### 2. Name + pin

```python
IOTFIY.read("Display", "V5", value)
IOTFIY.read("Display", "V5", value, 0, 100)
```

### 3. Name + type + pin

```python
IOTFIY.read("Display", "float", "V5", value)
IOTFIY.read("Display", "float", "V5", value, 0, 100)
IOTFIY.read("Message", "string", "V6", text)            # text = [""]
```

`read()` has no `store` option.

## Variable types

| You define | Type on dashboard | min/max | What it accepts |
|---|---|---|---|
| `[0.0]` | float | Yes | A number |
| `[0]` | integer | Yes | A whole number |
| `[False]` | boolean | No | `true`, `"true"`, `"on"` or `1` mean true; anything else is false |
| `[""]` | string | No | Text |

For numbers, min/max also limit the value on the device. With range 0 to 100, a command of 500 becomes 100. This is different from `write()`, which wraps.

Send the right kind of value. Text such as `"abc"`, or a missing value, sent to a number control raises an error that can stop your script.

A command looks like this:

```json
{"control": "Display", "value": 50}
{"pin": "V5", "value": 50}
```

If you gave only a pin, the control's name is the pin.

## launch(): default and interval

`launch()` does all the ongoing work. Call it inside your `while True` loop. The only choice is when your data is sent.

| You write | When data is sent | Best for |
|---|---|---|
| `IOTFIY.launch()` | Only when a value changes (default) | Switches, states, slow changes |
| `IOTFIY.launch(0)` | Same as `launch()` | — |
| `IOTFIY.launch(5000)` | All values every 5 seconds, changed or not | Sensors, graphs, history |

The interval is in milliseconds: 1000 = 1 second.

```python
import time
import random
from iotfiy import IOTFIY

sensorValue = [0.0]
controlValue = [0.0]

IOTFIY.config("YOUR_WIFI_SSID", "YOUR_WIFI_PASSWORD", "YOUR_DEVICE_ID")
IOTFIY.begin()
IOTFIY.write("pin6", sensorValue)
IOTFIY.read("V5", controlValue, 0, 100)

while True:
    sensorValue[0] = float(random.randint(0, 100))  # replace with your sensor
    IOTFIY.launch(5000)                             # send every 5 seconds
    time.sleep(0.01)
```

- With an interval, the first send happens one interval after connecting.
- With an interval, a change waits for the next send.
- Commands from `read()` are handled on every call, whatever the interval.
- In default mode, a value that changes every loop is sent every loop. Use an interval for noisy sensors.
- Keep `time.sleep()` in the loop short. A long sleep delays commands and sending.

## What happens inside, on every call

1. Network check. It tests that the IOTFIY server can be reached.
2. Server check. If disconnected, it tries 5 times, 5 seconds apart. On success it marks the device online and registers your controls and values.
3. Receive. It processes incoming commands.
4. Status print. If the connection state changed, it prints it.
5. Send. It sends your `write()` values, by change or by interval. Without a server connection this step is skipped.

## Device status

Online/offline status is automatic. The Quick start script is enough to show your device online.

| When | Status sent |
|---|---|
| Device connects to the server | `online` |
| Script, power or network stops unexpectedly | `offline`, sent by the server on the device's behalf (Last Will) |

The offline status can take a short while to appear, because the server must first notice the device is gone.

To check the connection in your own code:

```python
if IOTFIY.isMQTTConnected():
    print("connected to the IOTFIY server")
else:
    print("not connected")
```

## Common mistakes and troubleshooting

- Call `write()` and `read()` before the loop. Inside it they add a new item every time.
- Change values with `[0]`. Do not replace the list.
- Give each item a unique name and pin.
- Maximum 10 `write()` and 10 `read()` items. Extra ones are ignored and return `None`.

| You see | What to check |
|---|---|
| `No module named 'paho'` | Run `pip install paho-mqtt` |
| `No module named 'iotfiy'` | Run `pip install iotfiy` |
| `variable must be a one-element list` | Use `[0.0]`, not `0.0` |
| `Network unreachable to MQTT broker` | Internet connection |
| `MQTT connection attempt ... failed` | Internet connection; if it continues, contact IOTFIY support |
| `ERROR: No matching control or pin found` | Command's name or pin must match your `read()` |
| `JSON parse failed` | The command is not valid JSON |
| `Send data published: FAILED` | Connection to the server |
