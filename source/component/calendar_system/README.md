# calendar_system

Setup: add `game_time.gd` as an autoload named `GameTime`. That's it.

## The one settings file
`time_settings.tres` (class `GameTimeSettings`) customizes everything:
hours per day, month names/lengths, leap years, weekday names, seasons, sun (latitude,
longitude, tilt, twilight), start date/time and clock speed. Edit it in the Inspector.
`GameTime` loads it at startup (`GameTime.settings`, default path `DEFAULT_SETTINGS_PATH`)
and applies it. Swap at runtime with `GameTime.apply_settings(other_resource)`.

## Asking for time data
`GameTime.get_time_data()` returns everything at once (date, names, weeks, clock, season,
sun, timestamp). Single getters exist too: `get_hour()`, `get_season_name()`, ...

## Files
| File | What is inside |
|---|---|
| `game_time.gd` | The API / middle-man. The only file the game talks to. |
| `game_time_settings.gd` | The settings resource class. |
| `time_settings.tres` | The one resource file you edit. |
| `calendar/calendar_config.gd` | Calendar values (months, weeks, leap, seasons). |
| `calendar/season_definition.gd` | One season's date range. |
| `calendar/calendar_math.gd` | Leap years, month lengths, day numbers. |
| `calendar/season_lookup.gd` | Which season is a date in. |
| `calendar/calendar_validator.gd` | Finds mistakes in the calendar values. |
| `clock/date_time.gd` | Current date/time state and time signals. |
| `clock/time_skipper.gd` | Real-time tick and time skips. |
| `clock/sleep_controller.gd` | Sleeping until a wake-up time. |
| `clock/pause_controller.gd` | Pausing by named reasons. |
| `clock/time_speed.gd` | Game seconds per real second, speed presets. |
| `clock/timestamps.gd` | Moments/durations as whole seconds. |
| `clock/date_time_format.gd` | Date/time as text. |
| `clock/date_time_save.gd` | Save/load of the date and time. |
| `clock/json_file.gd` | Reads/writes a Dictionary as a JSON file (was `save_file.gd`). |
| `sun/sun_settings.gd` | Sun values (latitude, tilt, twilight). |
| `sun/sun_math.gd` | Sunrise, sunset, day length, daylight. |
| `sun/sun_phase.gd` | Dawn/morning/noon/... phases. |
| `sun/clock_follower.gd` | Shared base of the two trackers below. |
| `sun/phase_tracker.gd` | Announces phase changes. |
| `sun/season_tracker.gd` | Announces season changes (hemisphere aware). |
