# Changelog

## 2.0.0

Orbit is rewritten in Rust and has a new Liquid Glass look. Your settings, history and paired iPhone carry over.

**Liquid Glass**
- The whole window is glass: your desktop and the windows behind Orbit show through live and bend at the edges, with a hint of colour fringing and highlights that follow your pointer
- Content slides under the floating toolbar and softens as it nears the title
- Prefer something calmer? Settings › Appearance › Background also has Orbit's own artwork and the standard Windows material
- Switches, sliders, tabs and the dial pad are made of glass too
- Text and icons are easier to read on glass, in light and dark

**Faster and simpler**
- No more .NET to install. Orbit runs on its own
- Orbit rests while it's in the tray

**Fixed**
- Updates are checked every day even if Orbit stays in the tray for weeks
- Global shortcuts work when Orbit starts in the tray
- Turning off "Keep running when the window is closed" now quits Orbit when you close it
- The Universal Clipboard, Mirror notifications and other switches that did nothing now work
- Connecting an iPhone no longer shows a notification for every old message, or adds the same messages twice
- Notifications you clear on your iPhone also leave Orbit's list
- The iPhone Shortcut and QR codes use your real network address on PCs with Hyper-V or WSL
- Files from the share sheet get the right file type when the iPhone leaves it out, and half-received files are removed
- Declining a file no longer trusts its sender
- Contacts with grouped or accented entries come through correctly
- Conversations show the date once instead of the time twice

## 1.0.0

The first version of Orbit: your iPhone, on your Windows PC.

**iPhone**
- Notifications from your iPhone show up as Windows notifications. Reply, clear them, or use their actions without picking up your phone
- Read and send text messages
- See your recent calls and contacts, and call from the keypad
- Control the music playing on your iPhone, including with your keyboard's media keys
- See your iPhone's battery level and get an alert when it runs low
- Pair once over Bluetooth. Nothing to install on your iPhone

**Sharing**
- Send files both ways with the free LocalSend app, and approve or decline each transfer
- "Send to PC" from any iPhone app's share sheet with a Shortcut
- Copy on one device and paste on the other
- Send a file or text to your iPhone with a QR code you scan with the Camera
- AirDrop with your iPhone through the optional AirDrop bridge (needs a small Linux computer, see the airdrop-bridge folder)
- Send files to your iPhone from File Explorer: right-click, then Send to › iPhone (Orbit)

**More**
- Lock your PC automatically when your iPhone walks away
- Join your iPhone's Personal Hotspot in one click
- A see-through Liquid Glass design with light and dark looks and your Windows accent color
- Ctrl+K opens a command palette, and global shortcuts show Orbit from anywhere
- Orbit checks for updates once a day and offers to install them
