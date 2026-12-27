# Music Player

Plays your own music files around the house. It runs on a Windows PC that can
reach your music, and you use it from a web browser on any computer, phone or
tablet at home.

- Plays FLAC, MP3, AAC, ALAC (`.m4a`), WAV and DSD (`.dsf`), also hi-res.
- Plays to the browser, to UPnP/DLNA players and to Squeezebox players,
  without gaps where the player can.
- The queue is also a history, for each player.
- Playlists, favorites, and a Listen later list.
- Classical music by composer, work and recording.
- Equalizer, crossfeed and other processing, for an album or a player.
- Several versions of an album are shown as one.

## Download

**[Download the newest version](https://github.com/polygonhell/music-player-releases/releases/latest)** for Windows 10 or 11
(64-bit). There is nothing else to install.

1. Unpack the zip into a folder of its own, such as `D:\MusicPlayer`. The library
   will be kept there too, in `data`.
2. Start `music-player.exe`. Windows may warn that it doesn't know the program,
   as it isn't signed: choose **More info**, then **Run anyway**. When the
   firewall asks, allow private networks, or players and other devices can't
   reach it.
3. Open http://localhost:3040 in a browser. In **Settings**, under **Music
   folders**, add the folders your music is in, such as `D:\Music` or
   `\\server\Music`.
4. From other devices, open `http://<this computer's address>:3040`.

Close its window to stop it. Your music files are only read, never changed.

This is an early version. Anyone on your network can open the app until you
[set a password](#a-password).

## Starting by itself

To have it start without a window when you sign in to Windows, run this in the
program's folder, in a PowerShell opened as administrator:

```powershell
powershell -ExecutionPolicy Bypass -File start-at-sign-in.ps1
```

This also lets it through the firewall. Its messages are then in
`data/server.log`. By default it answers on every network this computer is on. To choose, add
for example `-Bind "192.168.1.10"`, with this computer's address; a list is
separated by commas, inside the quotes. `-Remove` takes it all back, except the
program and its data.

To stop and start it by hand:

```powershell
Stop-ScheduledTask "Music Player"
Wait-Process music-player -Timeout 15 -ErrorAction SilentlyContinue
Start-ScheduledTask "Music Player"
```

## Updating

If it starts by itself, unpack the new version anywhere and run its
`start-at-sign-in.ps1` as above. It replaces the program where it is installed and
starts it again. Otherwise close the program and copy the new files over the old
ones. The `data` folder stays as it is.

## Moving to another machine

1. Stop the music player (see [Starting by itself](#starting-by-itself)), and copy the whole `data` folder to its new place
   beside the program.
2. If the music is reached differently from there, for example as `D:\Music`
   rather than `\\server\d\Music`, run this in the program's folder:

   ```powershell
   .\music-player.exe move
   ```

   It shows each drive or share the library uses and asks what it is called
   now. Or say it at once, also for single folders:
   `move --from \\server\d --to D:\`. With `--check` it only tells what would
   change. It looks whether every file is there first, and
   leaves a copy of the library as it was. Playlists, history, favorites and
   edits stay, and nothing is scanned again.
3. Start it there, and no longer on the old machine: both would control the
   same players. If the app is opened [from outside](#from-outside-your-home),
   set `MP_HTTPS_DOMAIN` there and have the router forward to the new machine.

## Picking up additions from another copy

If both machines go on running the app for a while, one can fetch what was
added on the other: albums, playlists, favorites,
classical recordings and Listen later. On the one with the additions, switch on **Let other copies pick
up from this one** in Settings. On the other, type its address under **Another
copy of this app**. The first time it asks where the folders are; after that
**Look for additions** is enough. It shows what it found before adding it, and
never changes or removes what is there.

## A computer as a player

A computer can play the music without the app open in a browser, with
[Squeezelite](https://sourceforge.net/projects/lmsclients/files/squeezelite/), a
free Squeezebox player. For Windows, take the newest `squeezelite-…-win64.zip`
from its `windows` folder and unpack it. Then:

```powershell
.\squeezelite-x64.exe -l
.\squeezelite-x64.exe -s 192.168.1.10 -n "Study" -o "Speakers (USB DAC) [Windows WASAPI]" -R -u hLE -Z 192000
```

The first line lists the sound outputs. In the second, `-s` is this server's
address, `-n` the name it gets in the player list, and `-o` the output, as listed
but without its number, which can change. `-R -u hLE` converts what the output
can't play, such as DSD: without it those tracks get stuck. `-Z 192000` lets it
be given tracks up to 192 kHz.

Other programs can use the output meanwhile, and Windows then plays all of it at
one sample rate. Add `-a 40:1` to have the output to itself, at each track's own
rate if it can. To start it when you sign in, put a shortcut with the second line
in the folder that `shell:startup` opens.

The server has to have Squeezebox players switched on. If it runs on the same
computer with `MP_BIND=127.0.0.1`, it also needs `MP_SQUEEZE=1`.

## Playing files outside the library

The **Files** page (on a phone: under More) shows the drives and
network shares of the server's computer. Click a file to play it, or **Play
all** for a folder. Nothing is added to the library. Anyone who can open the
app can look through these folders, but sees only folders and audio files.

## A password

Anyone on your network can open the app until you set a password under
**Settings**, Password. Each browser then has to give it once, at home too, and
stays signed in; Settings lists them and can sign them out. UPnP and Squeezebox
players go on playing without it, and another copy of the app asks for it once.

If it is forgotten, stop the server and run
`.\music-player.exe remove-password` in its folder. If
the data folder isn't the usual one, set `MP_DATA_DIR` as for the server.

Without a password, anyone on your network can also have the app open any folder
its computer can reach, on other computers too, which are then sent that
computer's Windows sign-in. So set one if you don't trust everyone on it.

A copy of the app that picks up additions from this one stays signed in here, so
give that copy a password as well.

## From outside your home

The app can be opened over HTTPS (TLS 1.3) from anywhere, by a domain of yours.
It gets a free certificate from Let's Encrypt by itself, and renews it.

1. Set a [password](#a-password). Without one nothing is answered over HTTPS.
2. Have a domain, or a free dynamic DNS name, that leads to your home's public
   IP address. IPv4 only (an A record, no AAAA one), and it has to be an address
   of your own: some providers share one among many homes, and then this can't
   work.
3. In your router, forward TCP port 443 to port 443 of the computer the app runs
   on. Only that one: never 3040, 1900 or 3483.
4. Set the domain and start the app again:

   ```powershell
   [Environment]::SetEnvironmentVariable("MP_HTTPS_DOMAIN", "music.example.com", "User")
   ```

   (Programs that are open don't notice: use a new terminal. An app started
   at sign-in notices after you sign in to Windows again.)
   The first time, set `MP_HTTPS_TEST` to `1` as well: Let's Encrypt allows only a
   few failures an hour with real certificates.
5. The messages (or `data/server.log`) say when there is a certificate, or what
   Let's Encrypt found wrong. After changing something, start the app again:
   it then tries at once. If all is well, set `MP_HTTPS_TEST` to `$null` the
   same way and start the app again.

Getting a certificate accepts Let's Encrypt's
[terms](https://letsencrypt.org/repository/), and puts the domain's name in public
lists, so strangers will find it: choose a good password. The certificate and its
private key are in `data/https`, so keep copies of `data` to yourself.

At home everything stays as it was, on port 3040 and unencrypted; players always
use that. Some routers can't open your own domain from inside: use the IP address
there.

A VPN, or a proxy with HTTPS in front of port 3040, works too. A proxy should not
pass on `/jsonrpc.js` and `/squeeze/`, which are for players at home.

## Favorites, Listen later and playlists

- The heart marks a track, album or artist as a favorite.
- The clock on an album puts it on Listen later. The album leaves the list by
  itself once you have heard about three quarters of it, and can be put back.
- "Add to playlist…" is in the menu of every track and album.

## Changing the sound

Under **Settings → Sound presets** you make lists of steps the sound goes
through on the server: an equalizer, crossfeed for headphones, less stereo
width, a lower level. Equalizer settings can be pasted as Equalizer APO, REW
and AutoEq write them.

- **For an album:** "Sound…" in the album's menu. The preset is used whenever
  that album plays.
- **For a player:** the sliders button in the player bar. That preset comes
  last, after the album's: for the headphones or speakers on that player.
- The same button bypasses all processing on that player, or tries another
  preset on the album that plays.

Without a preset nothing is processed. Processed sound goes to browsers and
network players as 24-bit WAV, which takes more of the network than the file
itself. A player that doesn't play WAV gets the files untouched; the button says
so.

## Classical music

**Classical** lists composers, their works, and the recordings of each work.
Playing a recording plays only that work, not the rest of its album, and lists
it under "In your library" from then on. The star keeps a recording first.
The works on your own albums are found by their titles, a little after the
albums are added. Where that is wrong or missing, open "Works on this album…"
in the album's "…" menu: tick the tracks that belong together and choose the
work. Your music files aren't changed.
The list of works is from [Open Opus](https://openopus.org) and is built in;
the portraits are fetched from there by your browser.

## Covers

"Change cover…" in an album's "…" menu shows the pictures in the album's folder
and files, and covers found on the web. You can also drop, paste or choose a
picture of your own. The new cover is kept in the app; the music files stay as
they are. Opening it sends the artist's and album's name to MusicBrainz, and
your browser gets the pictures from the Cover Art Archive.

## Settings from environment variables

Everything works without these. They are read when the program starts.

| Variable | Without it | |
|---|---|---|
| `MP_PORT` | `3040` | The port the app is opened at. |
| `MP_DATA_DIR` | `data` beside the program | Where the library is kept. |
| `MP_BIND` | every network | This computer's addresses to answer on, separated by commas. Include the one on your players' network. `127.0.0.1` keeps the app to this computer, without network players. |
| `MP_ALLOWED_HOSTS` | none | Other names the app may be opened by, separated by commas. Addresses, plain computer names and local names always work. |
| `MP_UPNP` | on | `0` turns UPnP players off. |
| `MP_SQUEEZE` | on | `0` turns Squeezebox players off. They need port 3483, so Lyrion Music Server can't run on the same computer. |
| `MP_WATCH` | on | `0`: music folders are only scanned when you ask. |
| `MP_HTTPS_DOMAIN` | none | See [From outside your home](#from-outside-your-home). |
| `MP_HTTPS_PORT` | `443` | The port for that on this computer. |
| `MP_HTTPS_TEST` | off | `1` gets a test certificate, for trying out the router's settings. |

## Software by others

The program includes open source software; `THIRD-PARTY-NOTICES.txt` in the
download lists it with its licences and where to get its source code.
