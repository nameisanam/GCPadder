# GCPadder (rumble fork)

GCPadder lets you use your GameCube controller on your computer through a modded Wii, either over the network or with a USB Gecko.

This is an unofficial fork of [GCPadder by InvoxiPlayGames](https://github.com/InvoxiPlayGames/GCPadder) that adds rumble. See the [changelog](CHANGELOG.md).

## What's new

- Analog rumble: the one on/off motor is pulsed to give different strengths (network mode only)
- The PC client can reconnect without restarting the Wii app (network mode)

Rumble needs a client that supports it. Right now that is [my Linux client](https://github.com/nameisanam/gcpadder-linux/tree/added-rumble-and-removed-libevdev). The original Windows client has no rumble.

## Building the Wii app

The downloads on the original project don't include rumble, so build this fork yourself:

1. Set up [devkitPro pacman](https://devkitpro.org/wiki/devkitPro_pacman) and install `wii-dev`.
2. Run `make` in this folder.
3. Rename the `.dol` it creates to `boot.dol` and put it in `apps/gcpadder/` on your SD card or USB drive.

## How to use (Linux)

1. Start the app on the Wii and press A for network mode.
2. Build and run the client with the IP shown on the Wii:

```bash
g++ -O2 -o gcpadder main.cpp
sudo ./gcpadder <wii-ip>
```

## How to use (Windows, no rumble)

1. Install [ViGEmBus](https://github.com/ViGEm/ViGEmBus/releases/latest) and download the [original PC client](https://github.com/InvoxiPlayGames/GCPadder/releases/latest). Older Windows versions may also need the .NET Framework runtime.
2. Start the app on the Wii and choose a connection method.
3. In the PC client, enter the IP shown on the Wii (or pick USB Gecko) and click **Connect**.

## For developers

Send the bytes `09 AD 09 AD` to the Wii on UDP port 2477 (or over USB Gecko). The Wii then sends controller data in this format (`buttons` is big-endian):

```c
struct NETPADData {
	uint16_t buttons;
	int8_t stickX;
	int8_t stickY;
	int8_t substickX;
	int8_t substickY;
	uint8_t triggerL;
	uint8_t triggerR;
} paddata;
```

Over the network, packets are sent when the input changes (at most about 200 per second), plus a periodic keepalive.

**Rumble (network only):** send 1 byte with the strength, from 0 (off) to 255 (full). Repeat it every 100 ms while rumbling, otherwise the Wii stops the motor.

## Credits

Original app by InvoxiPlayGames, MIT licensed. The rumble code was mostly written by Claude, and reviewed and tested by me.
