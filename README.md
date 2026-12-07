# Cyber Dock

Devices of any brand joined into one workspace: seamless control and access to information from any of them.

**Stage: beta.** Product site: [cyber-dock.ru](https://cyber-dock.ru)

This repository is a description of the product. The product code is closed and does not live here.

## The problem

A person has several devices of different brands, and they do not work as one. Context, attention and hands are moved by the person: through messengers, email, flash drives and clouds.

Cyber Dock takes this work over: the connection runs on an in-house protocol, applications work on Windows and Android, and a hardware module covers what software alone cannot.

## What already works

- **Shared clipboard.** Copy on the phone, paste on the computer.
- **Files and links.** Files and links go directly between devices, without messengers or clouds.
- **Voice keyboard.** Speak into the phone, text appears on the computer: recognition runs on the device itself.
- **Seamless control.** One mouse and keyboard drive the computer and the phone: the cursor moves between screens.
- **Control without installing.** The hardware module controls devices that do not run our application.

## How it is built

- In-house binary protocol: frames, CRC8, protocol versions, message priorities.
- UDP device discovery on the local network.
- Applications: C# (WPF) on Windows, Kotlin (Compose) on Android.
- Account server and personal account area: Python and Flask.
- Firmware for RP2040 with USB HID and CDC.

## In progress

- A personal agent running on the Windows computer, with a thin client on a wearable device, so the agent is reachable at any second.

## Scope

- All parts are built: Windows and Android applications, the personal account area and account server, the hardware module firmware.
- Features work in beta; a release is not announced yet.
- The product code and the firmware are closed source.
- Questions: [@vvvostr](https://t.me/vvvostr).
