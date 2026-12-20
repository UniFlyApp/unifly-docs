# The flight panel

Tap an aircraft to open its flight panel. The header has the callsign, aircraft and route. Underneath:

- **Flight details:** altitude, vertical speed, ground speed and heading (with the aircraft in a compass ring), the
  flight's stage, time to go and ETA, and the **squawk** (with what the well-known codes mean: 7000 VFR, 7700
  emergency…) for pilots on newer UniFly clients. On the ground it says exactly where the aircraft is: on stand 501, pushing back,
  taxiing out, holding short of 27L, lined up, on the take-off or landing roll, crossing or backtracking a runway, or
  taxiing in.
- **Arrival:** distance and time to go, the **top of descent** ("TOD in 42 nm · about 7 min"), and whether it'll land
  in daylight, at dusk or dawn, or after dark. Flights planned in SimBrief also show whether they're on time against
  the plan ("Arriving 12m late · due 14:35"). Within 15 minutes is on time.
- **Altitude profile:** the flight so far and the rest of its route, with the ground drawn underneath, the highest
  ground on the way, and a warning if high ground ahead is above (or close to) the aircraft. Top of climb and top of
  descent are marked, here and on the route on the map.
- **Flight timeline:** everything that's happened so far: pushback, taxi, take-off, step climbs, cruise level,
  holds, go-arounds, the landing and taxi in.
- **Filed route:** the SimBrief route, drawn on the map. With a route filed, distance and time to go follow the route
  (arrival and all), so they match your sim's GPS closely. The **SID** (green) and **STAR** (amber) are picked out and
  named on the map, and listed at the top of the card. Off the end of the STAR a dashed *Vectors* line leads to a 10 nm
  final onto the planned runway. They're drawn waypoint to waypoint, so turns aren't exact.
- **Pilot strip:** the pilot's average landing, flights, hours and badges, and **View profile** for their pilot page.

Each section folds to one line with a short summary, and the map remembers which ones you keep open. Other buttons:

- **Route page ›** for everything about the route (see below).
- **Fly this** opens SimBrief with the airports, aircraft and route filled in.
- **★ Follow / Watch** for alerts when the pilot takes off and lands.
- **🚩 Report this flight** if something looks wrong. It goes to the UniFly Team.
- **🏔️** for the [3D view](aircraft.md#the-3d-view-of-a-flight).

Flights with a virtual airline's callsign show the airline's name, with a link to its page. Flights in a group flight,
flight party or event have a chip listing who's flying with them. Tapping it zooms the map to all of them.

### What the map works out for you

UniFly records each flight automatically. As well as take-offs and landings, the map spots:

- **Go-arounds and missed approaches.** A go-around needs a real approach, lined up with a runway. Going round from a
  straight-in approach near decision height is a *missed approach*. Low passes and touch-and-goes aren't counted.
- **Holding patterns, step climbs and cruise level.**
- **Rejected take-offs.** A take-off run stopped after passing 60 kts is noted, and isn't counted as a take-off.
- **Circuits and special missions.** A flight that lands back where it took off without going more than 25 nm away is
  *circuits* (circuits flown and time in the circuit instead of a time to go). One that goes further out first is a
  *special mission*, and it shows *RTB* on the way home. If a special mission has a filed route, its waypoints become
  objectives, ticked off as you pass within 2 nm.
- **Sim rate (time acceleration).** Shown as "×4" on the label. Hours always count real time, and sped-up flights don't
  count towards the long-flight badges or landing leaderboards.
- **Pauses.** Paused time doesn't count as flying time.
- **Teleports and slewing.** UniFly's teleport, or moving the aircraft in slew mode, is drawn as a dotted line. The jump
  isn't counted as distance flown, and no take-off or landing is logged from it.
- **Joining in the air, reconnecting and server switches.** Connect mid-flight and the flight is logged from there.
  Drop off and come back (even under a different callsign, or on the other UniFly server) and it's the same flight.
- **Back to the menus.** If you return to the sim's menus and aren't flying again within 5 minutes, the flight ends
  there as incomplete.
- **Departure from somewhere else.** Take off from an airport that isn't your plan's departure and the flight shows
  where you really left from.
- **Made-up aircraft types.** Types typed in by hand are matched where it's clear (*737-800* → B738, *H135* → EC35).
  If yours isn't recognised, your account lists it and you can say what you were really flying.

## Landings

Every landing gets a rate and a grade, shown on the aircraft's label for a minute after touchdown. With newer UniFly
clients the rate is the one your sim measured at touchdown, so it matches other landing-rate apps; otherwise the map
works it out from its readings.

| Grade | Touchdown rate |
|---|---|
| Butter | 0 to -120 fpm |
| Smooth | -121 to -300 fpm |
| Firm | -301 to -500 fpm |
| Hard | -501 to -800 fpm |
| Very hard | Harder than -800 fpm |

Some badges ask for more than a Butter grade: the *Butter* badges need -60 fpm or gentler, and *Kiss landing* -10 fpm
or gentler.

The logbook keeps:

- **Landing scorecard:** where the wheels touched the runway (distance down it, touchdown zone, distance from the
  centreline).
- **Landing replay:** the last 1,000 ft of the approach as a chart.
- **Wind:** the runway, the wind and the crosswind at the time.
- **Stable approach:** when the map saw the whole final, whether the approach was stable (a steady descent and a
  steady speed from 1,000 ft, and lined up with the runway from 500 ft) and, if not, why. Pilot stats show your
  **Stable approaches %**.
- **Weather:** where you took off and where you landed: the flight category (VFR, MVFR, IFR, LIFR), the temperature,
  any weather (light rain, mist...) and the wind.
- **Notes** for bounces, overruns, going off the side, hard landings and the like.
- **🖼️ Landing card:** a picture of the landing to save or post in Discord.
