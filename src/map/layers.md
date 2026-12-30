# Map layers

The 🗺️ button holds the layers you can lay over the map:

- **🌧️ Weather radar:** rain and snow from the weather radars (press **R**).
- **☁️ Clouds:** cloud and rain everywhere from the GFS forecast model, a new forecast every 3 hours. See
  [Clouds and rain](#clouds-and-rain) below.
- **🌬️ Wind:** the wind everywhere, at the surface or at height, as colours with particles flowing over them (press
  **W**). See [Wind at height](#wind-at-height) below.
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

With 🌬️ on, the levels are picked on the right of the map (on a phone, along the bottom):

| Level | About | Good for |
|---|---|---|
| Surface | the ground (10 m) | take-off and landing: the weather stations' own arrows, with gusts, stay on top |
| FL050 | 5,000 ft (850 hPa) | light aircraft, low-level flying |
| FL100 | 10,000 ft (700 hPa) | turboprops, climbs and descents |
| FL180 | 18,000 ft (500 hPa) | the middle of a jet's climb |
| FL240 | 24,000 ft (400 hPa) | turboprops at cruise, jets climbing |
| FL300 | 30,000 ft (300 hPa) | lower jet cruise |
| FL340 | 34,000 ft (250 hPa) | airliners at cruise: the jet streams |
| FL390 | 39,000 ft (200 hPa) | the highest airliner cruise |
| FL450 | 45,000 ft (150 hPa) | business jets, the very highest flying |

The wind's speed is a colour under the map's place names: calm blue, then greens and ambers, to reds and purples in a
jet stream (often 150 kt or more at FL340). White particles flow over it at a speed true to the wind, and a scale at
the bottom says which forecast it is. Hover anywhere for a card with where the wind's from, its
speed, the temperature and the level, e.g. *270° 85 kt · −52 °C*. Coastlines and borders are drawn over the colours,
and it works on the globe too.

It's from the **GFS** forecast model (NOAA), a reading every 1° (about 110 km), with a new forecast every 3 hours.
It's a forecast for planning and fun, not your sim's own weather, which may differ.

## Clouds and rain

With ☁️ on, the map shows the GFS forecast's cloud and rain everywhere, a point every 28 km, with a new forecast every
3 hours (the scale at the bottom says which).

- **Cloud** is a soft light grey: the cloudier, the lighter and more solid, so thick cloud hides the ground. Clear sky
  shows your map underneath. High, thin cloud (cirrus) is only faint, so a sunny day under cirrus looks clear.
- **Rain** sits on top, from 0.5 mm an hour: teal and green for light rain, then yellow and red as it gets heavier.
- Coastlines and borders are drawn over the cloud, so you can always see where you are. Zoomed in, the clouds are drawn
  smoothly for just what you're looking at.
- With day/night shading on, the clouds stay white over the night side. With the wind on too, the cloud sits over the
  wind's colours.

Like the wind, it's a forecast, so it won't always match your sim's weather. For rain as it's falling right now, use
🌧️ Weather radar.

## The globe

**Preferences → Map → Globe** shows the world as a globe when you're zoomed out, with a thin atmosphere round it. It
flattens to the usual map as you zoom in. Everything else (aircraft, layers, airports) works the same.
