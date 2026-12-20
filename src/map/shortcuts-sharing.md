# Keyboard shortcuts, sharing and embedding

## Keyboard shortcuts

| Key | Does |
|---|---|
| **/** | Pilot list and search |
| **B** | Leaderboards |
| **M** | Find me (Me mode) |
| **F** | Follow the selected aircraft on or off |
| **A** | Show all aircraft |
| **L** | Aircraft labels on or off |
| **R** | Weather radar on or off |
| **W** | Wind on or off |
| **3** | The selected flight in 3D (or back to the flat map) |
| **T** | Light or dark |
| **P** | Preferences |
| **+ / −** | Zoom in or out |
| **Esc** | Close the open window or panel |
| **?** | The list of shortcuts |

Windows keep **Tab** inside them while they're open, and if your system is set to reduce motion, the map jumps rather
than flies and nothing slides or blinks.

## Sharing and embedding

- The map's address keeps your view (position, zoom, filters and hub), so a copied link opens the same view.
- It keeps what you had open too, so a reload goes back to it: a pilot's window (on the same tab), an airport, an
  airline, the airlines window, events, badges, the leaderboards (on the same board), a hub's page, your account or
  Preferences.
- Pilots, flights, airports, aircraft types, routes and events all have their own links, which show a picture preview
  in Discord.
- **Embedding:** add `?embed=1` to the map's address for a clean map with no buttons or panels, for a website, Discord
  activity or OBS. Options:

| Option | Does |
|---|---|
| `pilot=Name` | Follows that pilot, with a small info card |
| `zoom=8` | Starting zoom (1 to 16) |
| `labels=0`, `labels=1` or `labels=callsign` | Labels off, on, or just the callsign |
| `airports=0` | No airport dots or tags |
| `trail=0` | No trail behind the followed pilot |
| `night=0` | No day/night shading |
| `theme=light`, `dark` or `satellite` | The map look |

For example: `https://unifly.gg/map/?embed=1&pilot=YourName&zoom=8`
