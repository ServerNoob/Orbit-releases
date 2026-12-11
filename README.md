# Orbit

Your iPhone, on your Windows PC.

- Get your iPhone's notifications on your PC, and reply to them
- Read and send text messages, see recent calls and contacts, and call from your PC
- Control the music playing on your iPhone, with your keyboard's media keys too
- Send files both ways, and paste on one device what you copied on the other
- AirDrop with your iPhone through the optional AirDrop bridge
- Lock your PC when your iPhone walks away, and join its hotspot in one click

Nothing to install on your iPhone: pair it once over Bluetooth.

## Download

1. Go to the [latest release](https://github.com/ServerNoob/Orbit-releases/releases/latest).
2. Under **Assets**, download `Orbit-<version>.zip`. Don't download the `-update.zip`: that's what Orbit uses to update itself.
3. Right-click the zip, choose **Extract All**, and put the `Orbit` folder somewhere you own, like Documents.
4. Open `Orbit.exe` and choose **Connect iPhone**. Keep your iPhone's **Settings › Bluetooth** screen open while you pair.
5. On your iPhone, tap **(i)** next to your PC and turn on **Show Notifications** and **Sync Contacts**.

## Requirements

- Windows 10 (version 2004 or later) or Windows 11, 64-bit, with Bluetooth
- [.NET 8 Desktop Runtime and ASP.NET Core Runtime](https://dotnet.microsoft.com/download/dotnet/8.0). Windows offers to install them the first time you open Orbit if they're missing.
- WebView2 Runtime. It comes with Windows 11.
- For AirDrop: a small Linux computer with a compatible Wi-Fi adapter. See `airdrop-bridge\README.md` in the download.

## Updating

See what's new in each version in [CHANGELOG.md](CHANGELOG.md), or on the [releases page](https://github.com/ServerNoob/Orbit-releases/releases).

Orbit checks for new versions once a day and offers to install them. Click **Update now** and it restarts on the new version. You can also go to **Settings → About** to check now, turn automatic checks off, or use **Install from file…** with a zip downloaded from this page.

## License

Orbit is free to use. See [LICENSE.txt](LICENSE.txt). The AirDrop bridge is MIT-licensed; see `airdrop-bridge\LICENSE.txt` in the download.

Orbit is not affiliated with Apple. iPhone, AirDrop and iMessage are trademarks of Apple Inc.

Found a problem? [Open an issue](https://github.com/ServerNoob/Orbit-releases/issues).
