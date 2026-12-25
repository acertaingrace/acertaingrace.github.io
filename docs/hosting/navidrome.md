# Navidrome

## Tagging

I use Quod Libet/Ex Falso for tagging.

## Linux Client

I used to just use the Navidrome UI but I wanted backup offline cache downloading, in the very unlikely chance I don't have wifi to connect to the server. 

* The Nocturne UI wasn't that good even though I use GNOME/GTK.
* Navibeat was pretty ok.
* Ended up using Pysonic, which is frankly perfect. Pretty, offline cache, extremely customisable, can add songs from playlist views.

## Android Client

My requirements:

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

(The '-' means I never got far enough to test)

|  Client |  Free |  Connects |  Local |  Playlist View Add |  Filter Shared Playlists |  Offline |
|---|---|---|---|---|---|---|
|  Substreamer |  ✅ |  ✅ |  ❌ |  ❌ |  ❌ |  ✅ |
|  Symphonium |  ❌ |  - |  ✅ |  - |  - |  - |
|  Jellybox |  ✅ |  ✅ |  ❌ |  ❌ |  ❌ |  ✅ |
|  Subsonic Player |  ✅ |  ❌ |  - |  - |  - |  - |
|  Resonus |  ✅ |  ❌ |  - |  - |  - |  - |
|  Solound |  ❌ |  ✅ |  ✅ |  - |  - |  - |
|  Muliber |   |   |   |   |   |   |
|  Naviamp |   |   |   |   |   |   |
|  CassetteCat |   |   |   |   |   |   |
|  Yuzic |   |   |   |   |   |   |
|  Navic |   |   |   |   |   |   |
|  MusicLab+ |   |   |   |   |   |   |
|  Wavio |   |   |   |   |   |   |


## Other

Interested in Trackhop; haven't used it yet.
