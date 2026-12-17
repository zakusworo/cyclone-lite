# Changelog

All releases of Cyclone Lite, the Android 6.0+ edition of [Cyclone](https://github.com/zakusworo/cyclone-beta).
Download them from [Releases](https://github.com/zakusworo/cyclone-lite/releases); the app also offers each new
version as a notification.

Version numbers follow the Cyclone version a release is built from (Lite 0.14.4 = Cyclone 0.14.4); the last
number goes up for Lite's own fixes.

## 0.21.2 · 2026-12-17 · Lorne

Climbing during the ride no longer reads far too low on slow climbs.

**Fixed**
- **Climbing read far too low on phones without a barometer.** Every time you slowed below 5.4 km/h, metres already climbed but not yet counted were thrown away. A slow climb with a few stops could lose half of its climbing or more. Those metres are now kept. Found after a rider reported 160 m on a ride from 696 m up to 1007 m. Phones with a barometer are not affected.
- **Pushing the bike uphill now counts.** On phones without a barometer the altitude stood still below 5.4 km/h; it now follows you from about 3 km/h.

## 0.21.1 · 2026-12-14 · Mayoral

Climbing during the ride now matches the upload, cleaner ride files and problem reports that no longer go missing.

**Fixed**
- **Climbing read far too high on phones without a barometer.** GPS height wanders by 10 m or more even on flat road: one 75 km ride showed 1149 m climbed during the ride and 485 m after the upload. Cyclone now counts climbing from GPS height smoothed over a minute, so the number you see while riding is much closer to the final one. Phones with a barometer are not affected.
- **The share card shows the final climbing figure.** When you are online it adds the terrain heights first (as the ride summary and *Strava (web)* already did), so the card and the upload agree.
- Ride files that got terrain heights, a filled GPS gap or estimated power could carry the old GPS height as a second value in the altitude and speed fields. They are now written cleanly.
- **Problem reports:** if you tapped *Send* twice (for example after closing the share sheet), the second report came out empty. Every report now includes the problems from the last 3 days again, so nothing is lost.

**Changed**
- Routes from a Google Maps link planned for a motorbike or car: Cyclone now says that its bike route can use different roads than Google's. To keep a road, drag the route onto it in Google Maps and share the link again.

## 0.21.0 · 2026-12-04 · Emily

Safer recording, a GPS-loss failsafe and full Intervals.icu workout targets.

**New**
- **GPS lost mid-ride? The ride keeps going.** The timer keeps running (and a wheel sensor keeps the distance). When GPS comes back, Cyclone works out the way you rode in between: along your route if you follow one, else by road with the built-in router on the offline routing data, else a straight line with a detour allowance. The distance is added straight away, and the saved ride gets positions across the gap, so Strava draws one continuous ride.
- **"Ride is paused" alarm:** paused by hand but riding (over 9 km/h for 20 s)? Cyclone sounds an alarm, vibrates, says "Ride is paused" (with the voice on) and wakes the screen, every minute until you resume.
- **Workouts from Intervals.icu keep every target:** heart rate targets in bpm (ramps go the right way, so a cool-down goes down), cadence targets, and the coach's notes for each step (spoken with the voice on). Heart rate, power and cadence held off target are called out (*Options → zone alerts*).
- **.zwo workouts:** cadence targets and text notes are read; a cool-down always goes down.
- No GPS and no wheel sensor, and the phone has not moved for a minute: the ride auto-pauses (it resumes when you move).

**Fixed**
- One tap on Start could count twice and pause the ride in the same second, so it recorded nothing. A second Start/Pause within 1.5 s is now ignored.

## 0.20.0 · 2026-11-26 · Ponsonby

Estimated power for Strava and Intervals.icu, plus fixes.

**New**
- **Estimated power in uploads** (for rides without a power meter): *Ride options → After a ride → Add estimated power to uploads* (off by default). The file sent to Strava or Intervals.icu gets watts worked out from speed, gradient, your weight and the wind (±15–25 %). The ride on your phone keeps sensor data only. Strava and Intervals.icu show these watts like a power meter's, so Cyclone adds "Power estimated by Cyclone" to the description where it can; with *Strava (web)* the file is named `…-estpower.fit` and you add the note yourself. Rides averaging over 35 km/h get none.

**Fixed**
- Offline maps: a map downloaded with *Download in Cyclone instead* now shows under *On this phone* straight away, and city maps show their name (not `bandung-city`) on first open.
- Offline maps: a second map started while the first was finishing could wait forever; Android's daily limit for background downloads now keeps the part already downloaded and says *Try again*.
- Live segments: the green/yellow colour no longer stays after you leave a segment.

## 0.19.1 · 2026-11-23 · Symonds

Incident fix for offline maps.

**Fixed**
- **Map download stuck at "0 / 0 MB · waiting to start".** On mobile data or a hotspot, Android holds a Wi-Fi-only
  download without saying so. *Offline maps* now says it is waiting for Wi-Fi and offers *Use mobile data now*.
- **Downloads Android never starts or stops halfway** (Data Saver, battery managers): *Download in Cyclone instead*
  downloads the map inside Cyclone, resumes after drops and checks the file. If the phone's downloader is switched
  off, Cyclone downloads by itself.

**New**
- **City maps** for Indonesia, 8–155 MB instead of a whole island (Java is 918 MB): Bandung, Jakarta (Jabodetabek),
  Surabaya, Semarang, Yogyakarta, Solo, Malang, Bali, Palembang. *Find maps for my location* puts your city first.
  © OpenStreetMap contributors (ODbL), hosted at [cyclone-maps](https://github.com/zakusworo/cyclone-maps).

## 0.19.0 · 2026-11-22 · Khyber Pass

**New**
- **Segments.** Summary → *Make a segment from this ride* (or the 5 / 10 / 20 km buttons under Best efforts): pick a
  climb, your fastest stretch or any part, check its figures, name it. Every ride that passes it in the same direction,
  past rides too, is timed and ranked (record, 2nd, 3rd as of that day). *History → Segments* lists them with the
  record, time per pass and the fastest passes.
- **Live segments.** On the ride screen: *SEGMENT AHEAD* near a start, a beep and buzz at the start, then your time and
  the gap to your record (green ahead, yellow behind), and the result at the finish (*RECORD!*).
- **Estimated power.** Without a power meter, power is worked out from speed, gradient, your weight and the wind:
  live in the power field (*POWER W EST*) and in the summary (average, zones, best efforts, FTP estimate), always
  marked as estimated. It is never written to the .fit or uploaded.
- **Watches that hide their heart rate:** *Sensors → Pair → Show all Bluetooth devices* lists every device, labelled
  (watch, heart-rate sensor…); tap one to check it has heart rate before pairing. New note on where heart rate can come from.
- **Delete a ride:** in *History*, long-press a ride twice.
- **Share card:** up to 9 numbers; new: elapsed, descent, max heart rate, normalized and max power, temperature,
  wind, personal bests.
- **Ride insights** use new wordings ride after ride, and compare the calories with 11 foods.
- **Home:** clear glass cards, so the wallpaper or the routeprint shows through.
- **Summary track** is dashed where the GPS signal was lost, with tips to keep it.

**Fixed**
- Offline map downloads failed at once on IPv6-only networks (download.mapsforge.org has no IPv6): Cyclone now uses a
  mirror when needed, retries once on the other server, and keeps a failed download listed with *Try again*. With no
  map yet, *Offline maps* finds yours straight away and marks the recommended one.
- Location switched off showed *NEEDS OPEN SKY*: it now says *LOCATION OFF · TURN ON IN SETTINGS*.
- Sync could hold up the app for half a minute; the forecast log said "0 points" when it had skipped.
- Sharing a problem report on Android 17.

## 0.18.0 · 2026-11-21 · Vulcan

**New**
- Cyclone-Wearable support: rides from a Wear OS watch come in over Bluetooth when History opens (then Strava (web) /
  Intervals.icu as usual); choosing a route sends course, profile, climbs, turns and stops to the watch.
  Watch app and guide: https://github.com/zakusworo/cyclone-wearable
- Map page fields: Ride options → Map page fields, up to 4 numbers above the map.
- Bright screen while riding (Ride options, on by default).

**Fixed**
- Ride screen dim or near black: battery saver forced 12 % brightness; it now only lets the screen time out.
- Home needed scrolling on small phones or with large text: it now scales down to fit.
- Watch heart rate stuck at `--`: Cyclone follows a sensor whose Bluetooth address changes.

## 0.17.0 · 2026-11-19 · Nuffield

Everything new in [Cyclone 0.17.0](https://github.com/zakusworo/cyclone-beta/releases/tag/v0.17.0), on Android 6 and newer.

**New**
- **Share card.** After a ride: Summary → *Share card (picture)*. The route, the distance, up to six numbers and
  the elevation profile on your own photo, contour lines, day, night or a clear sticker; Story, Post or Square;
  share to WhatsApp or save it. Pick the line colour, write your own title, and drag or pinch the route to move
  and resize it. The first and last 500 m stay hidden.
- **Import FIT routes.** Routes → *Import file* (or *Open with* / *Share*) takes FIT courses from Garmin Connect,
  Komoot, RideWithGPS or Strava, and recorded rides.
- **Accent colours** (Options → Colours) and a **home wallpaper**: patterns, 12 built-in photos or your own photo,
  framed to your screen.

**Fixed**
- Home: the dock shortcuts no longer show black squares over a wallpaper.

## 0.16.0 · 2026-11-17 · Quay

Everything new in [Cyclone 0.16.0](https://github.com/zakusworo/cyclone-beta/releases/tag/v0.16.0), on Android 6 and newer.

**New**
- **Choose your data fields.** Options → *Data page fields*: tick the numbers the data page shows under the speed
  dial and put them in order with ▲ ▼, two per row. 19 to choose from; new are speed, total time, descent,
  gradient, VAM, climbing left on the route, lap and clock. Fewer fields means bigger numbers (up to 14).
  **↺ Default fields**, at the top and the bottom of that screen, brings back the original 11.

**Fixed**
- **Altitude spikes and too much climbing on phones without a barometer.** GPS height drifts 10–20 m while you
  stand still, and the elevation chart (over distance) drew each stop as a spike; the drift also counted as climbing.
  Cyclone now holds the height while you are stopped and limits how fast GPS height may change. After the ride,
  when online, GPS height is replaced by terrain heights averaged over about 200 m of road, as Strava does for
  phones without a barometer. Rides already recorded are fixed the next time you open them online, and rides that
  already had terrain heights are redone smoothed: their climbing changes, usually down (a 34 km loop: 226 → 168 m).
- Small tuning of the ride detection thresholds (GPS filtering, crash detection, auto-pause, climbs).

## 0.15.4 · 2026-11-15 · Waterloo

Everything new in [Cyclone 0.15.4](https://github.com/zakusworo/cyclone-beta/releases/tag/v0.15.4), on Android 6 and newer.

**Fixed**
- **Sharing from older Google Maps works.** A route shared from an older Maps version (like the one on
  Android 6 phones) failed with *Could not import the link: Unknown protocol: intent*. Newer Maps were not
  affected. On older Maps, Share is under **⋮** at the top right, as *Share directions*.
- **Stops along long routes.** On a long course only the first part got its stops: busy servers made each sync
  give up after a piece or two, and an overloaded server that answered "nothing here" was believed. Cyclone Lite now
  downloads the route in pieces, two at a time, asks again when an empty answer looks wrong, and comes back after
  3 minutes instead of half an hour until every piece is in. Bentang Jawa (1,442 km): all 1,084 stops in one go,
  in 4 to 8 minutes.
- **While stops are still downloading**, the Ahead page and the Online screen say *so far, still downloading*,
  and the stops already found show straight away.
- **Long KML and Google Maps routes** no longer close Cyclone Lite while importing. A long route line,
  like the 75,000 GPS points of Bentang Jawa from Google Earth, ran it out of memory.
- **Every stop to the finish:** distances past 1,000 km line up, long names are cut to fit the line instead of
  wrapping onto the next one, and a stop right at the start is counted.

## 0.15.3 · 2026-11-12 · Tamaki

Everything new in [Cyclone 0.15.3](https://github.com/zakusworo/cyclone-beta/releases/tag/v0.15.3), on Android 6 and newer.

**New**
- **Every stop to the finish.** Below *Stops ahead* on the Ahead page, a new list shows every stop left on
  your route in order (distance, kind, name), all the way to the finish: scroll down to see what is at km 30.
- **Type the size on your tyre.** The tyre list in Gear (edit a bike → Tyre size) now starts with *Type the size
  on the tyre*: enter it as printed on the side, like `26 x 1.50`, `700x25C`, `650b x 47`, `26 x 1-3/8` or the two
  numbers `40-559`, and Cyclone Lite shows the wheel size as you type. Sizes in Garmin's wheel-size table use Garmin's
  measured value; others are worked out from the size. The wheel field on the Sensors screen takes a size too.
- **Your own brand and model.** Not in the list? The brand and model lists now start with *Not listed? Type your
  own brand…*, and what you type shows at the top as *Use "…"*.
- **More tyre sizes** from Garmin's table, including 26 × 1.50, 26 × 1.75, 26 × 1-3/8, 27 × 1-1/4 and the 650 sizes.

**Fixed**
- **Stops ahead on Android 8 and 9.** On these versions Cyclone Lite could reach only some of the backup stops servers;
  one of them was refused because of a missing security certificate. Cyclone Lite now includes it. (The servers
  themselves were overloaded on 11–12 November, so a download may still need another try.)
- **700 × 30C** was set to 2170 mm; Garmin's table says 2146 mm. Road, gravel, city and touring bikes on
  700 × 30C move to 2146 mm by themselves.
- An unreadable stops file no longer closes the ride screen.
- **Stops download faster when the servers are busy.** Cyclone Lite first asks each stops server whether it has
  room and starts with the quickest; a server that does not answer is given up on sooner.
- **Stops come right after you pick or import a route**, not at the next half-hourly sync.
- **No more double stops**: a shop or clinic mapped twice in OpenStreetMap shows once.
- **Ahead page:** the forecast shows before the first GPS fix (it said "No forecast yet"), and "no BMKG
  warnings" is no longer shown in red.
- **Routes** shows your route straight after an update or restart, and starts its offline routing data.
- **Offline routing data downloads by itself on Wi-Fi on Android 6** (it never did).
- The Online screen no longer opens the keyboard.

## 0.15.2 · 2026-11-11 · Jervois

Everything fixed in [Cyclone 0.15.2](https://github.com/zakusworo/cyclone-beta/releases/tag/v0.15.2), on Android 6 and newer.

**Fixed**
- **Stops ahead missing on some routes.** When the OpenStreetMap server answered a route's stops search with
  an empty list (it sometimes does when it is busy, without saying so), Cyclone Lite kept that empty list for good and
  never searched again, so the Ahead page kept saying *Stops not downloaded yet* however often you synced. Now
  an empty answer is checked with a second server, kept for 6 hours at most, and **Sync now** always searches
  again. Routes that showed no stops get them at the next sync.
- **An empty GPX no longer replaces your route.** A downloaded GPX can hold only the route's name and
  no points (it happened with a RideWithGPS download). Importing one used to overwrite your route of the same
  name; now Cyclone Lite says the file has no points and keeps your route.

**Better**
- **Faster sync for a new route.** Stops now download before the BMKG weather warnings, and **Sync now** skips
  warnings fetched in the last 10 minutes. A busy stops server is left after 75 seconds instead of being waited
  on for minutes and then asked again, and the Online screen shows which server Cyclone Lite is waiting on.
- **Sync now** no longer starts a second sync while one is running; it tells you what the running one is doing.
- When a search really found no stops along a route, the Ahead and Online screens now say so, instead of
  *not downloaded yet*.

## 0.15.1 · 2026-11-10 · Britomart

Everything new in [Cyclone 0.15.1](https://github.com/zakusworo/cyclone-beta/releases/tag/v0.15.1), on Android 6 and newer.
Checked on a Galaxy J2 Prime (Android 6.0.1): first fix 94 s after GPS started indoors, walk outside included, ±11 m.

**New**
- **Faster GPS start.** When the phone's last GPS fix is more than an hour old, Cyclone Lite now asks Android for
  fresh GPS time and satellite orbit data as GPS starts (at most every 30 minutes, and again while it
  searches if the phone comes online later). With it, a first fix under open sky takes seconds instead of
  minutes on most phones. Phones with a MediaTek chip fetch their own orbit data and take only the time.
- **Why GPS is slow, on screen.** With no fix 90 seconds after GPS starts, the ride screen says either
  *No satellites yet · needs open sky* (the phone hears nothing: indoors, under a roof, or a covered pocket)
  or *GPS searching · N satellites heard* (it hears them and is still working out the position).
- **GPS log in problem reports.** Cyclone Lite keeps a short log of what GPS did: when it started, satellites heard
  while searching, how long the first fix took and how accurate it was. Problem reports (Options → Beta &
  updates → Send problem report) now include it, since some phones hide this from Android's own log.

## 0.15.0 · 2026-11-09 · O'Connell

Everything new in [Cyclone 0.15.0](https://github.com/zakusworo/cyclone-beta/releases/tag/v0.15.0), on Android 6 and newer.

**New**
- **Ride insights.** The summary of every ride now opens with an **Insights** card: a label for the kind of
  ride, a few sentences on how it went, and up to seven short notes, each with a line on what it means:
  personal bests, how the ride compares with your earlier rides of a similar distance, pacing and why one
  half was slower, wind and temperature at the time (Open-Meteo), effort and recovery with a heart-rate
  sensor or power meter, the biggest climb, stops, calories and goals. Everything is worked out on the
  phone; only an approximate location (about 1 km) and the date go to Open-Meteo for the weather.
  Checked on a Galaxy J2 Prime (Android 6.0.1, 540 × 960 screen).

**Fixed**
- **Thousands of metres of climbing on rides without altitude.** One GPS fix far away made the terrain
  lookup follow a straight line to it: a test ride showed 15,000 m on 1.8 km. It now follows the ride's own
  distance. Rides filled in by earlier versions are filled in again once, by themselves.
- **Climbing speed (VAM) in the summary's Climbs list** was too high on phones that write records less
  often than once a second; it now uses the real riding time.

## 0.14.6 · 2026-11-09

**Fixed**
- **Weather forecast not updating after rides without altitude.** Before a ride goes online, Cyclone Lite fills
  in missing heights from terrain data. Several such rides in one sync used up the weather service's per-minute
  limit within seconds, and everything after them failed, the forecast included. The forecast now updates
  first, and Cyclone Lite waits out the per-minute limit (about a minute) instead of giving up. Checked on
  Android 6.0.1 with five rides waiting.
- **Bluetooth sensors not found while Location is off.** Android 6 to 11 show no Bluetooth sensors to apps
  while the Location switch is off. The pairing window now says so and asks you to turn Location on, instead
  of searching in vain.

## 0.14.5 · 2026-11-08

**Fixed**
- **Stops along the route never appeared** on Android 6 to 9 (water, minimarkets, toilets, bike shops on the
  Ahead page). Their map server, overpass-api.de, now only accepts TLS 1.3 connections, which Android has from
  version 10. Cyclone Lite now asks public mirrors that still accept older phones, one after another until one
  answers (a busy one is asked once more first).
- **"Finish" at the start of out-and-back routes.** On a route that comes back along the same road, the
  position could be matched to the way home: the turn card said "Finish" and the distance to go read 0.2 km a
  few hundred metres into a 2 km route. You now stay on the way out until you have turned around, also when
  the ride was started away from the route.

## 0.14.4 · 2026-11-08

The first Cyclone Lite: everything in Cyclone 0.14.4, made to run on Android 6.0 and 7.

**New**
- **Runs on Android 6.0 and newer** (Cyclone needs 8.0). Tested on a Samsung Galaxy J2 Prime (Android 6.0.1,
  1.5 GB): GPS and satellites, recording and saving rides, offline maps, turn-by-turn with street names and
  spoken calls, and the map page.
- **Online services on old Android.** Android before 7.1.1 doesn't trust Let's Encrypt, which most of
  Cyclone's services use (weather, bike routing, map search, crash alerts, update checks); Cyclone Lite brings
  the certificates itself.
- **Fits small screens.** On narrow phones (like 5" 540×960 screens) the whole app is drawn a little smaller,
  so the home and ride screens fit without cut-off buttons.
- **CYCLONE LITE** on the home screen, and an Organic Maps shortcut in place of Komoot and Strava, which need
  Android 8.

**Known limits**
- Stops along the route (water, minimarkets, toilets) don't load on Android 6 to 9 yet (fixed in 0.14.5).
- On Android 6 and 7 offline maps download over a plain connection; each map is checked against its known size
  and header before it is used.
