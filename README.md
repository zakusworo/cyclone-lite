<div align="center">

# Cyclone Lite

**A bike computer for older and low-end Android phones.**<br>
Cyclone for Android 6.0 and newer: big numbers, offline maps, turn-by-turn, climbs and Bluetooth sensors, on phones with 1–2 GB of memory.

[![Latest release](https://img.shields.io/github/v/release/zakusworo/cyclone-lite?label=latest%20lite&color=0e7490)](https://github.com/zakusworo/cyclone-lite/releases/latest)
[![Android 6.0+](https://img.shields.io/badge/Android-6.0%2B-3ddc84?logo=android&logoColor=white)](#get-started)
[![Downloads](https://img.shields.io/github/downloads/zakusworo/cyclone-lite/total?color=db2777)](https://github.com/zakusworo/cyclone-lite/releases)

### ⬇ [Download Cyclone Lite](https://github.com/zakusworo/cyclone-lite/releases/latest/download/cyclone-lite.apk)

Free · no account · no ads · about 3 MB

<img src="docs/img/ride.jpg" width="200" alt="Ride screen on a Galaxy J2 Prime: turn arrow with 'Right onto Jalan Jendral Sudirman', speed, timer, distance, averages and distance to go">&nbsp;
<img src="docs/img/map.jpg" width="200" alt="Map page on the offline map of Java: the route in pink, your position and the next turn">&nbsp;
<img src="docs/img/home.jpg" width="200" alt="Home screen with CYCLONE LITE, the clock, a big Ride card and tiles for routes, workouts, history, stats, gear, sensors, options and online">&nbsp;
<img src="docs/img/insights.jpg" width="200" alt="Ride insights on a Galaxy J2 Prime: a short story of the ride, a new 5 km best, power bests and the longest ride">

</div>

## Cyclone or Cyclone Lite?

Both are the same bike computer. Pick by your phone's Android version (Settings → About phone):

| | [Cyclone](https://github.com/zakusworo/cyclone-beta) | **Cyclone Lite** |
|---|---|---|
| Android | 8.0 and newer | **6.0 and newer** |
| New features | First | A little later, once they have proven themselves in Cyclone |
| Fixes | As soon as they are ready | Bug-fix updates as needed |
| Small screens | Fits any screen | Also draws everything a little smaller on narrow phones (like 5" 540×960 screens) |
| Home shortcuts | Komoot, Strava | Organic Maps (Komoot and Strava need Android 8) |

The two are separate apps: you can install both, and each keeps its own rides and settings.

## What's new in Lite 0.21.2 "Lorne"

- **Fixed: climbing read far too low on slow climbs** on phones without a barometer (found after a rider reported 160 m on a ride from 696 m up to 1007 m). Metres climbed are no longer lost when you slow down or stop.
- **Pushing the bike uphill counts too:** on those phones altitude and climbing now follow you from about 3 km/h.

From 0.21.1 "Mayoral":

- **Climbing while you ride is closer to the final figure** on phones without a barometer (one 75 km ride read 1149 m live and 485 m after the upload; GPS height is now smoothed over a minute). The share card also shows the final figure.
- **Cleaner ride files** after terrain heights, a filled GPS gap or estimated power are added.
- **Problem reports** no longer go out empty when you tap *Send* twice.
- **Google Maps links** planned for a motorbike or car now say that Cyclone's bike route can use different roads.

From 0.21.0 "Emily":

- **GPS lost? The ride keeps going.** When GPS is back, the way in between is filled in (along your route, by road, or a straight line), so distance and the saved track stay whole.
- **"Ride is paused" alarm** when you ride on with the ride paused.
- **Intervals.icu workouts** keep heart rate (bpm) and cadence targets, cool-downs that go down, and the coach's notes (spoken with the voice on).
- **Fixed:** one tap on Start could pause the ride straight away, so nothing was recorded.

<p>
<img src="docs/img/gps-back.jpg" width="230" alt="Ride screen after a GPS gap: the banner says GPS BACK · +0.9 KM (ROUTE), and the distance carries on as if GPS had never gone">&nbsp;
<img src="docs/img/workout-ride-day.jpg" width="230" alt="Ride screen during an Intervals.icu workout: step 1 of 8, the coach's note Easy spin, relax your shoulders, the time left, the heart-rate target 100–106 bpm and the next step">
</p>

From 0.20.0 "Ponsonby":

- **Estimated power in uploads:** no power meter? *Ride options → After a ride → Add estimated power to uploads* (off by default) sends Cyclone's estimate to Strava and Intervals.icu. Your ride on the phone keeps sensor data only.
- **Fixed:** new maps show under *On this phone* straight away; a second map download no longer waits forever; the live segment colour clears when you leave a segment.

From 0.19.1 "Symonds":

- **Fixed:** offline map stuck at *0 / 0 MB · waiting to start*. It now says when it waits for Wi-Fi (*Use mobile data now*), and *Download in Cyclone instead* gets the map when the phone's downloader will not.
- **City maps** for Indonesia, 8–155 MB instead of a whole island: Bandung, Jakarta, Surabaya, Semarang, Yogyakarta, Solo, Malang, Bali, Palembang. *Find maps for my location* puts your city first.

From 0.19.0 "Khyber Pass":

- **Segments:** keep any stretch of a ride (a climb, your fastest 5 km…) and every ride over it is timed and ranked; *History → Segments*.
- **Live segments:** *SEGMENT AHEAD*, then your time and gap to your record on the ride screen, and *RECORD!* at the finish.
- **No power meter? Estimated power**, live (*POWER W EST*) and in the summary, always marked as estimated.
- **Watches that hide their heart rate:** *Sensors → Pair → Show all Bluetooth devices*, tap to check, then pair.
- **Delete a ride** (long-press twice in History), **share card with up to 9 numbers**, **fresh insight wordings**, **clear glass Home**.
- **Fixed:** offline map downloads on IPv6-only networks (mirror + automatic retry + *Try again*), and *LOCATION OFF* instead of *NEEDS OPEN SKY*.

From Lite 0.18.0 "Vulcan":

- **Cyclone on your watch: [Cyclone-Wearable](https://github.com/zakusworo/cyclone-wearable)** for Wear OS watches (Galaxy Watch4 and newer). Rides on the watch alone with map, elevation, stops ahead and turn cues; open *History* near the watch and they come to this phone; picking a route sends it to the watch.
- **Watch as heart-rate sensor:** fixed `--` after the watch changed its Bluetooth address.
- **Brighter ride screen:** full brightness while riding (*Ride options → Bright screen while riding*); battery saver no longer dims to 12 %.
- **Home fits every screen:** on small phones or with large text it scales down instead of scrolling.
- **Map page fields:** *Ride options → Map page fields*, up to 4 numbers above the map.

From Lite 0.17.0 "Nuffield":

- **Share card:** after a ride, Summary → *Share card (picture)*. Your route, distance and numbers on your own photo, contour lines, day, night or a clear sticker; Story, Post or Square; share to WhatsApp or save it.
- **Make it yours:** pick the line colour, write your own title, and drag or pinch the route to move and resize it. The first and last 500 m stay hidden.
- **Import FIT routes:** Routes → *Import file* (or *Open with* / *Share*) takes FIT courses from Garmin Connect, Komoot, RideWithGPS or Strava, and recorded rides.
- **Accent colours** (Options → Colours) and a **home wallpaper**: patterns, 12 built-in photos or your own.

<p>
<img src="docs/img/share-card.jpg" width="280" alt="A share card in Post 4:5: a rider on a white bike at golden hour, the title Golden hour loop, the route drawn in orange over the hills, 34.01 km and moving time, climbing and energy">&nbsp;
<img src="docs/img/share-card-editor.jpg" width="230" alt="The share card screen: the live preview and buttons for Look, Shape, Line colour, Title and Choose a photo">
</p>

<sub>Card photo: Abigail Keenan, <a href="https://commons.wikimedia.org/wiki/File:Alpine,_United_States_(Unsplash_8jqna7aA-vs).jpg">CC0 via Wikimedia Commons</a>.</sub>

From Lite 0.16.0 "Quay":

- **Choose your data fields:** Options → *Data page fields*. Tick what the data page shows under the speed dial and put them in order with ▲ ▼. 19 to choose from, new: speed, total time, descent, gradient, VAM, climbing left, lap and clock.
- **↺ Default fields** brings back the original 11 in one tap.
- **Fixed: altitude spikes and too much climbing** on phones without a barometer. GPS height drifts while you stand still, and each stop showed as a spike. Cyclone now holds the height while stopped and, after the ride, uses smoothed terrain heights (like Strava). Older rides are fixed the next time you open them online; their climbing will change, usually down.
- Small tuning of the ride detection thresholds.
- Also in 0.15.4: stops along long routes, long KML imports, sharing from older Google Maps.

<p>
<img src="docs/img/ahead-stops.jpg" width="230" alt="Ahead page: Stops ahead, the next stop of each kind, and below it All stops to the finish, every stop in order with its distance">&nbsp;
<img src="docs/img/gear-tyre.jpg" width="230" alt="Size on the tyre: 26x1.50 typed in, and below it 26 × 1.50 = 2010 mm, measured, from Garmin's wheel-size table">&nbsp;
<img src="docs/img/gear-brand.jpg" width="230" alt="Brand list starting with Generic (no brand) and Not listed? Type your own brand…, then Bianchi, BMC, Brompton">
</p>

From 0.15.2 "Jervois":

- **Fixed: stops ahead missing on some routes**, including ones made in Google Maps. They come back at the next sync.
- **Fixed: an empty GPX no longer replaces your route.** A file with no points is refused, and your route stays.
- **Faster sync for a new route:** stops first, weather warnings after, and a busy server is left sooner.

From 0.15.1 "Britomart":

- **Faster GPS start.** When the last fix is old, Cyclone Lite asks for fresh GPS time and orbit data, so a first fix under open sky takes seconds on most phones.
- **Why GPS is slow, on screen.** No fix after 90 seconds? The ride screen says whether the phone hears no satellites at all (go under open sky) or is still searching.
- **GPS log in problem reports**, so GPS trouble can be looked into.

From 0.15.0 "O'Connell":

- **Ride insights.** Every ride summary now starts with a few friendly sentences on how the ride went: new personal bests, how it compares with your other rides, pacing, wind and heat at the time, effort and recovery (with a heart-rate sensor or power meter), climbs and stops. All worked out on your phone.
- **Fixed: thousands of metres of climbing** on some rides without altitude, after a GPS jump. Affected rides fix themselves the next time they are opened.

<img src="docs/img/insights.jpg" width="230" alt="Ride summary on a Galaxy J2 Prime with the new Insights card: a short story of the ride and notes on a new 5 km best, power bests and the longest ride">

From 0.14.6:

- **Fixed: weather forecast not updating** after syncing rides recorded without altitude. The forecast now updates first, and Cyclone Lite waits out the weather service's per-minute limit instead of giving up.
- **Fixed: Bluetooth sensors not found with Location off.** On Android 6 to 11 the pairing window now asks you to turn Location on.

From 0.14.5:

- **Fixed: stops along the route never appeared** (water, minimarkets, toilets, bike shops on the Ahead page). Their usual map server now only accepts a newer kind of secure connection that Android 6 to 9 don't have; Cyclone Lite now asks other servers that still accept these phones, one after another until one answers.
- **Fixed: "Finish" at the start of out-and-back routes.** On a route that comes back along the same road, the turn card could say "Finish" and the distance to go read almost nothing a few hundred metres in. You now stay on the way out until you have turned around.

From 0.14.4, the first Cyclone Lite: everything in Cyclone 0.14.4, made to run on Android 6.0 and 7.

- **Runs on Android 6 and 7**, tested on a Samsung Galaxy J2 Prime (Android 6.0.1, 1.5 GB): GPS, recording, offline maps, turn-by-turn with street names, and saving rides.
- **Online services work on old Android.** Android before 7.1.1 doesn't trust the certificates most of Cyclone's services use (weather, routing, map search, update checks); Cyclone Lite brings its own.
- **Fits small screens.** On narrow phones the whole app is drawn a little smaller, so the home screen and the ride screen fit without cut-off buttons.
- **CYCLONE LITE** on the home screen, so you always know which app you are in.

All versions: [CHANGELOG.md](CHANGELOG.md)

## Get started

1. **Download** [`cyclone-lite.apk`](https://github.com/zakusworo/cyclone-lite/releases/latest/download/cyclone-lite.apk) on the phone, wait until it has finished, and open it. On Android 6 and 7, turn on **Settings → Security → Unknown sources** first if Android asks.
2. **Open Cyclone Lite** and allow location.
3. **Get the map for your area:** Options → Offline maps → **Find maps for my location**. Pick the smallest map that covers where you ride (Java is 918 MB, Sumatra 310 MB, Bali in Nusa Tenggara 180 MB), and check the phone has room for it. Wi-Fi recommended.
4. **Keep the recording steady:** Options → This phone → turn battery optimisation **off** for Cyclone Lite. On Samsung phones, also leave it out of the phone's own app sleeping list.
5. **Ride:** tap the big **Ride** card, then **► Start** (or press Vol+).

Already have Cyclone Lite? You don't need to download again: the app tells you when a new version is out.

<details>
<summary><b>"There was a problem parsing the package"</b></summary>

The download is incomplete, or the phone is older than Android 6.0. Delete the download and try again, on Wi-Fi if you can. On the [Releases](https://github.com/zakusworo/cyclone-lite/releases/latest) page, take `cyclone-lite.apk`, not "Source code".
</details>

## What it does

| Feature | What you get |
|---|---|
| 🚴 **Ride screen** | Speed, time, distance, averages, heart rate, cadence, power, altitude, calories. Four pages (data, map, climb, ahead) switched with a button or the volume keys, so it works with gloves. |
| 🌗 **Day and night** | Black on white in the sun, white on black after dark. Auto by sunrise and sunset, or pick one in Options. |
| 🗺️ **Maps and routes** | Offline maps for your area. Routes from Google Maps (share the link to Cyclone), GPX, FIT, KML or KMZ. Turn-by-turn with street names, an off-course alarm, and the way back worked out offline. |
| ⛰️ **Climbs** | The climb profile coloured by gradient, the next climb on your route, and metres left to the top. |
| 📡 **Sensors** | Bluetooth heart rate, speed, cadence and power. ANT+ too on phones that have it. Each bike keeps its own tyre size and sensors. |
| 🏋️ **Training** | Heart rate and power zones, structured workouts (.zwo files or from Intervals.icu), auto-lap, eat and drink reminders, spoken cues. |
| 🌦️ **Ahead** | Weather along your route, BMKG weather warnings (Indonesia) and stops ahead: water, minimarkets, fuel, toilets, mosques, bike shops, medical help. |
| 📊 **After the ride** | Insights in plain words (bests, pacing, wind, effort and recovery), a summary with charts, climbs and best efforts; history, personal records, weekly goals and streaks. Rides are saved as .fit and .gpx files for Strava, Intervals.icu, Garmin Connect or Komoot. |
| 🆘 **Safety** | Crash detection: after a hard fall and no movement, a message with your location goes to your contact (via ntfy or Telegram) unless you press I'M OK. |

How to use every screen: the [Cyclone tutorial](https://github.com/zakusworo/cyclone-beta/blob/main/TUTORIAL.md) (the screens are the same in Lite).

## Known limits on old Android

- **Stops along the route** come from public map servers that are often busy; on old Android they can take several minutes to appear the first time.
- **Offline maps on Android 6 and 7** download over a plain connection, because Android's own downloader can't use the certificates Cyclone Lite brings. Each map is checked against its known size and header before it is used.
- **Strava's app** needs Android 8, so "Strava (web)" opens Strava's upload page in the phone's browser instead. Old browsers may struggle with it; uploading from a computer always works.
- **Altitude** comes from GPS on phones without a barometer, and is corrected from terrain data once the phone is online.

## Questions

<details>
<summary><b>Which phones work?</b></summary>

Any phone with Android 6.0 or newer and GPS. Cyclone Lite was tested on a Samsung Galaxy J2 Prime (SM-G532G, Android 6.0.1, 1.5 GB of memory, 540×960 screen). On a phone with Android 8.0 or newer you can also use [Cyclone](https://github.com/zakusworo/cyclone-beta), which gets new features first.
</details>

<details>
<summary><b>Does it need internet?</b></summary>

No, not while riding: GPS works without mobile data, and with the offline map and routing data for your area (downloaded once, on Wi-Fi) maps, routes and the way back all work offline. Weather, warnings and uploads update whenever the phone is online.
</details>

<details>
<summary><b>The map takes a lot of space. What can I do?</b></summary>

Pick the smallest map that covers where you ride: Indonesia comes as one map (1.85 GB) or by island (Java 918 MB, Sumatra 310 MB, Sulawesi and Nusa Tenggara 180 MB, Kalimantan 167 MB, Papua 59 MB, Maluku 52 MB). Without an offline map the map page loads online maps instead.
</details>

<details>
<summary><b>How do I get my rides on Strava?</b></summary>

After a ride, tap **Strava (web)** on the summary (or in Online → your rides). Cyclone Lite saves the ride into **Download/Cyclone** and opens Strava's upload page in your browser: tap **Choose Files** and pick it. If the phone's browser can't manage, copy the .fit file to a computer and upload it there. **Intervals.icu** uploads by itself: paste your free API key and athlete ID in Online.
</details>

<details>
<summary><b>What happens to my data?</b></summary>

Rides stay on your phone. Nothing is uploaded unless you connect Intervals.icu or Strava, press Strava (web), send a problem report, or a crash alert goes to your contact. Weather, warnings and terrain heights come from free public services (Open-Meteo, BMKG, OpenStreetMap), which get the route or your position to answer. No account, no ads, no tracking.
</details>

## Updates

Cyclone Lite checks for a new version twice a day and shows a notification when one is out. Tap it to download and install (Android asks you to confirm). You can also check in **Options → Beta & updates**. Your rides and settings are kept.

## Found a problem?

**Cyclone Lite closed by itself or froze?** Go to **Options → Beta & updates → Send problem report**, or tap the "Cyclone Lite closed unexpectedly" notification. Your e-mail app opens addressed to Cyclone support (cyclonebikeco@gmail.com) with the report attached; press Send. The report holds the app's own log, the phone model, the app version and the active route's name, not your rides.

For anything else, open an [issue](https://github.com/zakusworo/cyclone-lite/issues/new). Say what you did, what happened and what you expected, and your phone model and Android version (**Options → Beta & updates → Copy phone details** gives them).

---

This repository hands out the Cyclone Lite builds; the app's source code is not here.<br>
Maps: © OpenStreetMap contributors, built by the [Mapsforge](https://github.com/mapsforge/mapsforge) project. Bike routing: the [BRouter](https://github.com/abrensch/brouter) engine (MIT licence) with routing data from brouter.de. Weather and terrain heights: [Open-Meteo](https://open-meteo.com). Weather warnings: BMKG.
