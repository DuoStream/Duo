<p align="center">
  <img src="Files/Readme/Images/duo-hero.svg" width="800" alt="Duo: one Windows PC, several desktops, everyone plays at the same time">
</p>

# Windows multiseat game streaming for Moonlight

**Gaming hardware keeps getting more expensive. Share it.** Duo turns one Windows PC into several independent gaming desktops and streams each one to its own [Moonlight](https://moonlight-stream.org/) client.

<p align="center">
  <img src="Files/Readme/Images/duo-multiseat-streaming.svg" width="720" alt="One Windows PC runs your own desktop plus two Duo instances. Your desktop stays on your monitor, while Moonlight streams one instance to a handheld and the other to a living-room TV.">
</p>

## One gaming PC for the whole household

Graphics cards, memory and storage have all gone up in price. Instead of buying a gaming PC for every player, friends and family can split the cost of one powerful machine.

* **Buy the expensive parts once.** Everyone plays on the same machine.
* **Reuse what you already own.** An old laptop, tablet, handheld or TV only has to run Moonlight.
* **Nobody waits their turn.** Each player gets a desktop of their own, and yours stays free.

*How many can play at once depends on your PC and your games.*

## How it works

<p align="center">
  <img src="Files/Readme/Images/duo-how-it-works.svg" width="720" alt="How Duo works: a Duo instance opens its own Windows desktop, Sunshine streams that desktop, and Moonlight plays it on your device">
</p>

Each Duo instance is a Windows desktop with its own user account and its own Sunshine host. Pair it with a Moonlight client of your choice, and it behaves like a PC of its own.

## Features

| | Free | Supporter |
| --- | :---: | :---: |
| **Dynamic virtual display** that follows the client's resolution and refresh rate | ✅ | ✅ |
| **Support for multiple Steam instances** | ✅ | ✅ |
| **Microphone passthrough support** (using [moonlight-mic](https://github.com/DuoStream/moonlight-mic)) | ✅ | ✅ |
| **Number of instances** | 1 | ∞ |
| **Maximum refresh rate** | 30Hz | 500Hz |
| **Resolution super-sampling support** | ❌ | ✅ |
| **HDR support** (on Windows 11 23H2 or newer) | ❌ | ✅ |

### Supporter benefits

Your support goes straight back into Duo: it keeps the lights on and pays for long-term maintenance.

To unlock the supporter benefits, contribute a lifetime total of $10 or more to [my Patreon campaign](https://patreon.com/blackseraph), or get the [Duo Supporter Benefits on Ko-Fi](https://ko-fi.com/s/41d9781cb3), then log in to Duo Manager with your platform of choice.

## Getting Duo

Download the latest release [from GitHub](https://github.com/DuoStream/Duo/releases/latest) or [from Patreon](https://www.patreon.com/posts/duo-1-pc-users-89568993).

Duo requires an AMD64 build of Windows 10 21H1 or newer (Windows 11 25H2 or newer recommended).

1. Run the installer and open **Duo Manager**.
2. Click on **New** and choose a local Windows user account, preferably a dedicated one.
3. Click on **Start** to start Duo, then start your instance.
4. Open your instance and click on **Pair New Client** to connect your Moonlight client.

Need help? See the [Setup Guide](https://github.com/DuoStream/Duo/wiki/Setup-Guide), [Troubleshooting](https://github.com/DuoStream/Duo/wiki/Troubleshooting) and [Known Issues](https://github.com/DuoStream/Duo/wiki/Known-Issues).

## FAQ

<details>
<summary><b>Do I need to install Sunshine separately?</b></summary>

No. Duo ships its own fork of Sunshine and runs a separate host for every instance.
</details>

<details>
<summary><b>How do I run Steam more than once on the same PC?</b></summary>

1. Turn on **Enable Process Patching** and **Isolate Steam** in Duo Manager.
2. Log each instance into a separate Steam account.
</details>

<details>
<summary><b>How do I enable HDR?</b></summary>

1. Disable **Memory Integrity** in Windows and reboot.
2. Turn on **Enable Kernel Patching** in Duo Manager.
3. Make sure your Moonlight client has HDR enabled.
</details>

## Credits

Duo builds on [TermWrap](https://github.com/DuoStream/TermWrap), [Sunshine](https://github.com/DuoStream/Sunshine) and [HIDMaestro](https://github.com/DuoStream/HIDMaestro).
