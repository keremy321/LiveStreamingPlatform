# LiveStreamingPlatform

A small Twitch-style streaming site built with ASP.NET Core. Users create a channel, stream to it from OBS, and chat with viewers in real time.

## Features

- Accounts with ASP.NET Core Identity, and one channel per user
- Live chat over SignalR, with messages saved to the database
- Follow and unfollow, follower counts, and a page for followed channels
- Browse all channels or only the live ones
- Streamer dashboard with OBS settings, a stream key you can regenerate, and Go Live / End Stream buttons
- HLS playback in the browser with hls.js

## How streaming works

```text
OBS  --RTMP-->  media server  --HLS-->  viewer's browser
                                          |
                    ASP.NET Core app  <---+  pages, chat, follows
```

The web app does not process video. You need a separate media server that accepts RTMP and serves HLS, such as [MediaMTX](https://github.com/bluenviron/mediamtx). The default addresses in `appsettings.json` match MediaMTX's default ports.

## Run it

You need the .NET 10 SDK and SQL Server LocalDB (Windows).

```powershell
dotnet tool install --global dotnet-ef
dotnet ef database update --project LiveStreamingPlatform
dotnet run --project LiveStreamingPlatform
```

Open `http://localhost:5168`, register, and create a channel.

To stream, start the media server and set OBS to a custom service with the server `rtmp://localhost:1935/live`. For now, use `channel-<id>` as the stream key, where `<id>` is the number in your channel page's URL. Then press **Go Live** on the dashboard.

## Known limitations

- The key shown on the dashboard doesn't work for playback yet: the watch page looks for `channel-<id>` instead. Nothing checks stream keys either, so run this locally only.
- Channels are marked live by hand. The app doesn't detect when a stream starts or stops.
- Chat history is saved but not shown when you open a channel.

## Built with

ASP.NET Core MVC (.NET 10), SignalR, Entity Framework Core, SQL Server, hls.js
