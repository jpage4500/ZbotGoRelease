# BleacherCam Privacy Policy

_Last updated: December 21, 2026_

BleacherCam is an app for filming youth sports with an XbotGo Chameleon camera. It records the game on your
phone and can live-stream it to YouTube or another streaming server. This page explains what the app
accesses, where that data goes, and how to remove it. It covers the Android app and the iPhone and iPad app;
"your phone" means whichever device you use.

In short: your videos stay on your phone or go to the streaming service you pick. BleacherCam has no
accounts and no ads, and it never sells or shares your data.

## What stays on your phone

- **Recordings** are saved to your phone (`Movies/BleacherCam`), and their trimmed copies to
  `Movies/BleacherCam/Trimmed`. Games recorded when the app was called ZbotGo stay in
  `Movies/ZbotGo`. On an iPhone or iPad they're in the app's own folder, which the Files app shows as
  BleacherCam; they aren't included in iCloud backups. A recording leaves your phone only when you share it or upload it to YouTube
  (see below).
- **Settings**: the camera and remote you added, stream and recording quality, the sport, and a stream
  server and key if you entered one.
- **Teams and players** you enter for the scoreboard, and who scored in each game. A second phone you pair
  gets the teams too, directly over Bluetooth. While the Remote team editor page is open, a computer on the same
  network that has the code shown there can see and change them. That connection isn't encrypted, so use a network
  you trust. If you import a roster from a link, your phone downloads that web page, and that website sees your IP
  address. The same goes for Search MaxPreps and Update roster, which load pages and logos from maxpreps.com; it
  also gets what you search for.
- **Your YouTube sign-in**, if you use it (see below).
- **A log file** of what the app did, used to fix problems. It contains no video, no stream key and no
  sign-in token.

On Android, uninstalling BleacherCam deletes all of this except your recordings, which stay in `Movies`
until you delete them. On an iPhone or iPad, deleting the app deletes the recordings too: save the ones you
want to Photos first.

## Permissions

| Permission | Why |
|---|---|
| Camera and microphone | To record the game and live-stream it. |
| Bluetooth | To connect to the XbotGo camera and remote. |
| Location (Android only) | Android requires it for finding Bluetooth devices: the XbotGo remote advertises as a "beacon", which Android shows only to apps with location access. BleacherCam never reads or stores your location. The iPhone and iPad app doesn't ask for it. |
| Internet | To live-stream, sign in to YouTube, test your upload speed, check for updates and send crash reports. |
| Photos (iPhone and iPad only) | To add a video to your photos when you choose Save Video. BleacherCam can't see the photos and videos you already have. |
| Notifications and running in the background (Android only) | To keep a game's export going with the screen off, and show its progress. |

## Live streaming

When you go live, the video goes straight from your phone to the destination you chose under Live stream:

- **YouTube**, using your YouTube account (see below), or
- **a custom server** (an RTMP address and stream key you entered). That service's own privacy policy
  applies to the stream.

BleacherCam doesn't send the stream anywhere else and doesn't store it.

**Speed test.** To pick a stream size your connection can carry, BleacherCam uploads random data (nothing
from your phone) to Cloudflare's public speed test server, speed.cloudflare.com, for about 8 seconds. It
runs when the Go live page opens, where you can skip it, and when you tap Test under Live stream.
Cloudflare sees your IP address, as any website does; its
[privacy policy](https://www.cloudflare.com/privacypolicy/) applies.

## YouTube

BleacherCam uses **YouTube API Services** to go live on your channel without you copying a stream key. By
using this feature you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms), and
Google's use of your data is covered by the [Google Privacy Policy](https://policies.google.com/privacy).

**What BleacherCam accesses.** When you sign in, you grant BleacherCam the YouTube permission
(`https://www.googleapis.com/auth/youtube`). With it, the app:

- reads your **channel's name**, to show which channel you're signed in to;
- creates one reusable **live stream** called "BleacherCam" on your channel ("ZbotGo" if you
  signed in before the app was renamed), and reads its stream address;
- reads the address and key of your channel's **default stream** in YouTube Studio, to go live on it if
  YouTube can't start a new broadcast;
- **creates, starts and ends live broadcasts** with the title, description and privacy (public,
  unlisted or private) you enter when you go live;
- **uploads a video** of a game you recorded, only if you choose "Upload from BleacherCam instead" (not
  in the Google Play version; shown when Debug mode is on), with the title, description and privacy you enter, and reads back its id and
  privacy to link to it.

**Uploading a game.** Upload normally opens the YouTube app and hands it the video you picked. The YouTube
app does the upload, with the account you use there, and BleacherCam copies the description to your
clipboard for you to paste. On an iPhone or iPad, Upload opens the share sheet instead, and the video goes to
the app you pick there.

BleacherCam doesn't read your videos, comments, subscriptions, watch history, email address or any other
account data.

**Where it's kept.** The sign-in token is stored only on your phone. It's sent only to Google, never to
the developer or anyone else. The "BleacherCam" stream's key is read from YouTube when you go live and
isn't saved. Your default stream's key is saved on your phone until you sign out. Neither is ever
logged.

**Sharing.** Nothing BleacherCam receives from YouTube or Google is shared, sold, used for advertising, or
sent to the developer.

BleacherCam's use and transfer of information received from Google APIs follows the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

**Removing access.**
- **In the app:** Live stream → YouTube account → Sign out deletes the token from your phone and revokes
  BleacherCam's access at Google.
- **From Google:** remove BleacherCam at any time from your Google Account's
  [third-party access page](https://myaccount.google.com/connections). You can also use
  [Google security settings](https://security.google.com/settings/security/permissions).
- **Uninstalling** the app deletes the token too.

The broadcasts BleacherCam created stay on your channel, like any other video, until you delete them in
YouTube Studio.

## What is sent to the developer

BleacherCam sends a small amount of data to a server the developer runs, to count usage and fix bugs:

- **Usage counts.** The iPhone and iPad app doesn't send these. On Android, when the app starts and stops, it may send a record with:
  - a random install ID (not tied to you or your accounts)
  - the app version
  - the OS and its version, the device model and the CPU type
  - phone or tablet
  - the language setting
  - how the app was installed
  - how long it was open and whether it closed normally

  The record has no names, accounts, locations, videos or free text.
- **Crash reports.** If BleacherCam crashes, the next launch uploads the app's log file so the bug can be
  fixed. You can also send the log yourself from the About and Logs screens. The log describes what
  the app was doing (for example, connecting to the camera by its Bluetooth name). It never contains
  video, a stream key or a sign-in token.

This data is used only to understand how the app is used and to fix problems. It isn't sold, shared or
used for advertising.

## Update checks

If you installed BleacherCam from the App Store or Google Play, the store keeps it up to date and the app
doesn't check for updates itself. If you installed it from GitHub, the app asks GitHub about once a day whether a newer
version has been released. GitHub sees the request
the same way it sees any visit to a web page; BleacherCam sends nothing else with it.

## Children

BleacherCam is meant for the adults filming a game, such as parents and coaches. It doesn't knowingly collect
personal information from children. The people you film appear only in your recordings and in the
streams you choose to make.

## Changes

If this policy changes, the new version will be posted here with a new date.

## Contact

Questions, or a request to delete data sent to the developer: open an issue at
[github.com/jpage4500/ZbotGoRelease/issues](https://github.com/jpage4500/ZbotGoRelease/issues).
