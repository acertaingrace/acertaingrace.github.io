---
layout: w-nav
title: Navidrome
---

# Navidrome

## Tagging

I use Quod Libet/Ex Falso for tagging.

## Linux Client

I used to just use the Navidrome UI but I wanted backup offline cache downloading, in the very unlikely chance I don't have wifi to connect to the server. 

* The Nocturne UI wasn't that good even though I use GNOME/GTK.
* Navibeat was pretty ok.
* Ended up using Pysonic, which is frankly perfect. Pretty, offline cache, extremely customisable, can add songs from playlist views.

## Android Client

I chose Substreamer from amongst other options for reasons I forgot now. It works decently, but after Pysonic, I decided to go through the available clients again.

My current requirements:

* It actually connects to my server
    * I use a self-signed certificate. Adding a certificate to the Android Root Store is low-key useless; unless it's specified by the app, it doesn't use user-added certs.
    * Could be other reasons too, but I can connect through my browser & quite a few of the client apps so I don't know what the problem is
* Can play local files too
    * To reduce number of apps on my phone
* Can add songs from within playlist view
    * Easier than adding songs to playlists from song view
* Can filter out shared playlists
    * Admin user so I see every playlist even if it's private
* Offline cache
    * I don't want to use data during everyday commute
* Free

Legend:

* **-:** I never got far enough to test if it had that feature or not
* **PL:** Playlist

|  Client |  Free |  Connects |  Local |  PL View Add |  Filter Shared PL |  Offline |
|---|---|---|---|---|---|---|
|  Substreamer [^1] |  ✅ |  ✅ |  ❌ |  ❌ |  ❌ |  ✅ |
|  Nori |  ✅ |  ✅ |  ✅ |  ❌ |  ✅[^2] |  ✅ |
|  CassetteCat |  ✅ |  ✅ |  ✅ |  ✅[^4] |  - |  ✅ |
|  Yuzic |  ✅ |  ✅ |  ✅ |  ❌ |  ❌ |  ✅ |
|  Navic |  ✅ |  ✅ |  ✅ |  ❌ |  ❌ |  ✅ |
|  Wavio |  ✅ |  ✅ |  ✅ |  ❌ |  ❌ |  ✅ |
|  Chora |  ✅ |  ✅ |  ✅ |  ❌ |  ❌ |  ✅ |
|  Rufin |  ✅ |  ✅ |  ✅ |  ❌ |  ❌ |  ✅ |
|  Muliber |  ✅ |  ✅ |  ✅ |  ❌ |  [^3] |  ✅ |
|  Tempus |  ✅ |  ✅ |  ❌ |  ❌ |  ❌ |  ✅ |
|  Naviamp |  ✅ |  ✅ |  ❌ |  ❌ |  ❌ |  ✅ |
|  Jellybox[^5] |  ✅ |  ✅ |  ❌ |  ❌ |  ❌ |  ✅ |
|  Vibrdrome  |  ✅ |  ❌[^6] |  ❌ |  ✅ |  ❌ |  ✅ |
|  Subsonic Player |  ✅ |  ❌ |  - |  - |  - |  - |
|  Resonus |  ✅ |  ❌ |  - |  - |  - |  - |
|  Nocturne |  ✅ |  ❌ |  - |  - |  - |  - |
|  Sylvakru |  ✅ |  ❌ |  ✅ |  - |  - |  - |
|  Lucify |  - |  ❌ |  - |  - |  - |  - |
|  MusicLab+ |  - |  ❌ |  - |  - |  - |  - |
|  Solound |  ❌ |  ✅ |  ✅ |  - |  - |  - |
|  Symphonium |  ❌ |  - |  ✅ |  - |  - |  - |

Also tested ink music, Resonance, Project Blue, and Firmium but I couldn't figure out how to use it (blank, couldn't connect, complicated etc.). Skipped a few because cost & doesn't play local files. A few clients had customisable themes (especially Catpuccin Mocha), which was nice, except for the fact they failed almost everything else.

So, now debating between Nori & CassetteCat…

<table><thead>
  <tr>
    <th>CassetteCat</th>
    <th>Nori</th>
  </tr>
</thead>
<tbody>
  <tr>
    <!--CassetteCat-->
    <td>
        <ul>
            <li>Can add songs from playlist view</li>
            <li>Have to import playlist manually; doesn't sync</li>
            <li>Easy switch between seeing Navidrome and local files (or both)</li>
            <li>Very granular customisation appearance-wise</li>
            <li>Clean Up Library function to find duplicates</li>
        </ul>
    </td>
    <!--Nori-->
    <td>
        <ul>
            <li>Separates shared playlists from personal playlists</li>
            <li>Integrates with Navidrome (listening data, playlist sync)</li>
            <li>Can connect 2 users from Navidrome as separate profiles without logging out</li>
            <li>Can choose between different Navidrome libraries</li>
            <li>Really granular filters/views when browsing library</li>
        </ul>
    </td>
  </tr>
</tbody>
</table>

So basically, Nori just has better Navidrome integration while CassetteCat has better UI. Both doesn't do periodic backup of .m3u files nor automatic import of .m3u files (unlike Augustro). Was thinking to hack CassetteCat playlist syncing problems by periodically backing up Navidrome playlist to a shared folder.

## Other

* I would like to use Trackhop to sync playlists; however requires Spotify premium (experimental currently doesn't work on Desktop/Docker)
    * SyncDisBoi also has same problem
* I use Augustro Music Player to play local files on my phone
    * I want to replace with a client that can read both Navidrome & local but there are some unique features that I would miss
        * Circular playback interface
        * Periodic backup of playlists to .m3u files

## Notes

[^1]: Can change playback speed, which was a feature I wanted before but probably wasn't the deciding factor for Substreamer… 
[^2]: Well, it's not filtered out, it's just delineated, but that's better than the majority of client apps
[^3]: You have to manually pick which playlists to sync; the picker doesn't distinguish between personal & shared playlists
[^4]: Doesn't automatically sync playlists between server & app; have to import from m3u file
[^5]: Can choose between Navidrome libraries; a few other clients can do that too
[^6]: Doesn't work on Android app; works on web app