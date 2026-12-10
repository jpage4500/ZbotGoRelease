# ZbotGo Privacy Policy

_Last updated: December 9, 2026_

ZbotGo is an app for filming youth sports with an XbotGo Chameleon camera. It records the game on your
phone and can live-stream it to YouTube or another streaming server. This page explains what the app
accesses, where that data goes, and how to remove it.

In short: your videos stay on your phone or go to the streaming service you pick. ZbotGo has no
accounts and no ads, and it never sells or shares your data.

## What stays on your phone

- **Recordings** are saved to your phone (`Movies/ZbotGo`), and their trimmed copies to
  `Movies/ZbotGo/Trimmed`. ZbotGo uploads one only when you tap Upload, and only to your YouTube
  channel (see below).
- **Settings**: the camera and remote you added, stream and recording quality, the sport, and a stream
  server and key if you entered one.
- **Your YouTube sign-in**, if you use it (see below).
- **A log file** of what the app did, used to fix problems. It contains no video, no stream key and no
  sign-in token.

Uninstalling ZbotGo deletes all of this except your recordings, which stay in `Movies/ZbotGo` until you
delete them.

## Permissions

| Permission | Why |
|---|---|
| Camera and microphone | To record the game and live-stream it. |
| Bluetooth | To connect to the XbotGo camera and remote. |
| Location | Android requires it for finding Bluetooth devices: the XbotGo remote advertises as a "beacon", which Android shows only to apps with location access. ZbotGo never reads or stores your location. |
| Internet | To live-stream, sign in to YouTube, upload a game you choose to YouTube, test your upload speed, check for updates and send crash reports. |
| Notifications and running in the background | To keep a game's export or upload going with the screen off, and show its progress. |

## Live streaming

When you tap GO LIVE, the video goes straight from your phone to the destination you chose in Settings:

- **YouTube**, using your YouTube account (see below), or
- **a custom server** (an RTMP address and stream key you entered). That service's own privacy policy
  applies to the stream.

ZbotGo doesn't send the stream anywhere else and doesn't store it.

**Speed test.** Settings → Live stream → Test uploads random data (nothing from your phone) to
Cloudflare's public speed test server, speed.cloudflare.com, for about 8 seconds, only when you tap
it. Cloudflare sees your IP address, as any website does; its
[privacy policy](https://www.cloudflare.com/privacypolicy/) applies.

## YouTube

ZbotGo uses **YouTube API Services** to go live on your channel without you copying a stream key, and
to upload a recorded game when you ask it to. By
using this feature you agree to the [YouTube Terms of Service](https://www.youtube.com/t/terms), and
Google's use of your data is covered by the [Google Privacy Policy](https://policies.google.com/privacy).

**What ZbotGo accesses.** When you sign in, you grant ZbotGo the YouTube permission
(`https://www.googleapis.com/auth/youtube`). With it, the app:

- reads your **channel's name**, to show which channel you're signed in to;
- creates one reusable **live stream** called "ZbotGo" on your channel, and reads its stream address;
- **creates, starts and ends live broadcasts** with the title, description and privacy (public,
  unlisted or private) you enter when you go live;
- **uploads a video** of a game you recorded, only when you tap Upload, with the title, description
  and privacy you enter, and reads back its id and privacy to link to it.

ZbotGo doesn't read your videos, comments, subscriptions, watch history, email address or any other
account data.

**Where it's kept.** The sign-in token is stored only on your phone. It's sent only to Google, never to
the developer or anyone else. The stream key is read from YouTube when you go live; it isn't saved or
logged.

**Sharing.** Nothing ZbotGo receives from YouTube or Google is shared, sold, used for advertising, or
sent to the developer.

ZbotGo's use and transfer of information received from Google APIs follows the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

**Removing access.**
- **In the app:** Settings → YouTube account → Sign out deletes the token from your phone and revokes
  ZbotGo's access at Google.
- **From Google:** remove ZbotGo at any time from your Google Account's
  [third-party access page](https://myaccount.google.com/connections). You can also use
  [Google security settings](https://security.google.com/settings/security/permissions).
- **Uninstalling** the app deletes the token too.

The broadcasts ZbotGo created stay on your channel, like any other video, until you delete them in
YouTube Studio.

## What is sent to the developer

ZbotGo sends a small amount of data to a server the developer runs, to count usage and fix bugs:

- **Usage counts.** When the app starts and stops, it sends a record with:
  - a random install ID (not tied to you or your accounts)
  - the app version
  - the OS and its version, the device model and the CPU type
  - phone or tablet
  - the language setting
  - how the app was installed
  - how long it was open and whether it closed normally

  The record has no names, accounts, locations, videos or free text.
- **Crash reports.** If ZbotGo crashes, the next launch uploads the app's log file so the bug can be
  fixed. You can also send the log yourself from the About and Logs screens. The log describes what
  the app was doing (for example, connecting to the camera by its Bluetooth name). It never contains
  video, a stream key or a sign-in token.

This data is used only to understand how the app is used and to fix problems. It isn't sold, shared or
used for advertising.

## Update checks

About once a day, ZbotGo asks GitHub whether a newer version has been released. GitHub sees the request
the same way it sees any visit to a web page; ZbotGo sends nothing else with it.

## Children

ZbotGo is meant for the adults filming a game, such as parents and coaches. It doesn't knowingly collect
personal information from children. The people you film appear only in your recordings and in the
streams you choose to make.

## Changes

If this policy changes, the new version will be posted here with a new date.

## Contact

Questions, or a request to delete data sent to the developer: open an issue at
[github.com/jpage4500/ZbotGoRelease/issues](https://github.com/jpage4500/ZbotGoRelease/issues).
