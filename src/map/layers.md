# Map layers

The 🗺️ button holds the layers you can lay over the map:

- **🌧️ Weather radar:** rain and snow from the weather radars (press **R**).
- **☁️ Clouds:** cloud from the weather satellites, a new picture every 15 minutes. The whiter, the higher and thicker.
- **🌬️ Wind:** the wind at the surface (weather stations' arrows) or at height, as moving streaks across the whole
  map (press **W**). See [Wind at height](#wind-at-height) below.
- **🔥 Traffic heatmap:** where UniFly pilots have flown over the last 7 or 30 days. The brighter, the more time flown.
- **🛫 Popular routes:** the most-flown routes on UniFly. Tap one for its route page.
- **🌊 Ocean tracks:** today's North Atlantic Tracks, east in blue and west in orange, each with its letter. Tap one for
  its waypoints and flight levels. They're published one way at a time (westbound for the daytime, eastbound
  overnight), and the map says which way the current set runs and until when: flights the other way fly their own
  routes meanwhile. Between one set and the next, the old ones stay on, faded and marked expired. Track data from
  natTrak (VATSIM).
- **🕰️ Time machine:** see [below](#the-time-machine).

**Day/night shading** and the **globe** are in Preferences → Map.

## The time machine

🕰️ winds the map back. Pick a day in the last 90, drag through the hours or press play (1, 5 or 20 minutes a
second), and everyone's flights move as they did, each with a short tail and its callsign. Tap a plane for who it was
and where it was going. 🔗 copies a link to that exact minute, to share. Before positions were recorded every minute
(14 November 2026), days are filled in from pilots' logbooks. **Back to live** puts the live map back. Pilots who've
opted out aren't shown.

## Wind at height

With 🌬️ on, a bar at the bottom of the map picks the level:

| Level | About | Good for |
|---|---|---|
| Surface | the ground | take-off and landing: the weather stations' arrows, with gusts |
| FL050 | 5,000 ft (850 hPa) | light aircraft, low-level flying |
| FL100 | 10,000 ft (700 hPa) | turboprops, climbs and descents |
| FL180 | 18,000 ft (500 hPa) | the middle of a jet's climb |
| FL340 | 34,000 ft (250 hPa) | airliners at cruise: the jet streams |
| FL390 | 39,000 ft (200 hPa) | the highest cruising levels |

Above the surface the wind blows across the whole map as moving streaks, coloured by speed: blue for light winds, then
green, yellow and orange, to red and purple in a jet stream (often 150 kt or more at FL340). Move the pointer over the
map and the bar shows the wind and temperature there, e.g. *270° 85 kt · −52 °C*.

It's from the **GFS** forecast model (NOAA), through [Open-Meteo](https://open-meteo.com/), updated every 6 hours: the
bar shows which hour it's for. It's a forecast for planning and fun, not your sim's own weather, which may differ.

## The globe

**Preferences → Map → Globe** shows the world as a globe when you're zoomed out, with a thin atmosphere round it. It
flattens to the usual map as you zoom in. Everything else (aircraft, layers, airports) works the same.
