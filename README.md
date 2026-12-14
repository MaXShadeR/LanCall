<p align="center">
  <a href="https://github.com/MaXShadeR/LanCall/releases/latest/download/LanCall-3.02.apk">
    <img src="docs/badges/download.svg" alt="Download the latest version">
  </a>
</p>

<p align="center">
  <img src="docs/banner.png" alt="LanCall" width="880">
</p>

<p align="center">
  <img src="docs/badges/version.svg" alt="version 3.02">
  <img src="docs/badges/min-build.svg" alt="minimum supported build 3.02">
  <img src="docs/badges/apk.svg" alt="APK 496 KB">
  <img src="docs/badges/android.svg" alt="Android 7.0 or newer">
  <img src="docs/badges/languages.svg" alt="English and Arabic">
</p>

<p align="center">
  Calls, video calls, chat and file transfer between phones on the same Wi-Fi.<br>
  No account, no server. Your messages go straight from phone to phone.
</p>

<p align="center" dir="rtl">
  مكالمات صوت وفيديو وشات وملفات بين الموبايلات اللي على نفس الواي فاي.<br>
  مفيش حساب ومفيش سيرفر. رسايلك بتروح من موبايلك للموبايل التاني مباشرة.
</p>

## What it looks like

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|:--:|:--:|:--:|:--:|:--:|
| <img src="docs/screens/screen-01-home.png" width="180"><br><sub>Phones on your Wi-Fi</sub> | <img src="docs/screens/screen-02-chat.png" width="180"><br><sub>Chat, photos, files, voice notes</sub> | <img src="docs/screens/screen-03-video-call.png" width="180"><br><sub>A video call</sub> | <img src="docs/screens/screen-04-group-chat.png" width="180"><br><sub>Group chat</sub> | <img src="docs/screens/screen-05-group-menu.png" width="180"><br><sub>Group menu</sub> |
| <img src="docs/screens/screen-06-group-details.png" width="180"><br><sub>Group details</sub> | <img src="docs/screens/screen-07-screen-share.png" width="180"><br><sub>Screen sharing</sub> | <img src="docs/screens/screen-08-settings.png" width="180"><br><sub>Settings</sub> | <img src="docs/screens/screen-09-add-by-ip.png" width="180"><br><sub>Call by IP</sub> | <img src="docs/screens/screen-10-queue.png" width="180"><br><sub>Waiting to send</sub> |

## Finding the other phone

The app opens on your network and lists the phones running LanCall. Nothing to pair and no address
to type. Each phone shows whether it can be reached right now.

If your network blocks that, call by IP: type the address once, save it under a name, and tap it
later from the saved list.

## Calls

Voice and video, one to one or with a group. A call takes over the screen the way a phone call
does, even when the phone is locked. Mute, camera on or off, flip between cameras, and a call that
keeps running with the screen off.

## Chat and files

Messages with delivery and read receipts and a typing indicator. Photos, any file, and voice notes
you record with one tap. Search across every conversation, and pin the message you keep coming
back to.

## Screen sharing

Share this phone's screen into a call or a chat and the other side sees it full screen. A bar in the
chat takes you back to a share that is still running.

## Groups

Make a group, name it, pick the phones in it. The owner can rename it, add or remove members, hand
it to someone else, or delete it. Group chat and group calls, and the group stays on the other
phones if you leave it.

## When the other phone is away

Anything that could not be delivered is kept and sent again when the phone is back. The message
sits there marked "Waiting to send" until it goes, and a retry never sends it twice.

## Language and theme

English and Arabic, light and dark. Text size follows the phone, or you can pick one.

## Backup

Chats, settings, call history and voice notes are backed up to a hidden folder in your own Google
Drive, and come back on a new phone from the same account. Photos and files are not copied.

## Updates

The app checks for a newer version, verifies the file against its published checksum and signature,
and installs it itself.

## Install

1. Open the [latest release](https://github.com/MaXShadeR/LanCall/releases/latest).
2. Download `LanCall-3.02.apk` and open it. Android will ask once to allow installs from this app.
3. Android 7.0 or newer.

Every release raises the minimum supported build. A phone on an older build is refused on the
network until it updates, and the installer never puts an older build over a newer one. That is on
purpose: an old build can be missing a fix that matters.

## Limits

- **Same network, or no network at all.** Both phones are on the same Wi-Fi, on a VPN that carries
  discovery, or connected directly to each other with Connect directly. Nothing is relayed over the
  internet.
- **No cloud copy.** Messages live on the two phones. The only thing that leaves is the backup you
  ask for, to your own Drive.
- **Android only.** There is no iPhone or desktop build.
- **Paired keys.** Each chat is encrypted between the two phones, and the two phones have to see
  each other once to set that up.

## Under the hood

- Java, the plain Android SDK, no third-party libraries.
- About 500 KB.
- Calls, chat, files and screen sharing run over the local network directly between the phones.
- Every chat is encrypted with its own key pair, generated on the phone.

## Typeface

IBM Plex Sans Arabic, used under the SIL Open Font License 1.1. The licence text ships inside the
app.
