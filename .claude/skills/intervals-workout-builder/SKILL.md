---
name: intervals-workout-builder
description: Build structured Intervals.icu workouts — the step/repeat text syntax the API parses server-side, and how to create, edit, and schedule them via this MCP server's tools. Use when creating, editing, or planning structured workouts (interval sets, threshold blocks, zone-based sessions) for Intervals.icu.
---

# Intervals.icu Workout Builder

Intervals.icu parses a workout's **description text** server-side into a structured
`workout_doc` (steps with power/HR/pace targets). You write the text; the API builds
the structure. This skill is the validated reference for that syntax plus the tool flow.

Official guide: https://forum.intervals.icu/t/workout-builder-syntax-quick-guide/123701

## Step syntax

Each step is a line: `- <label> <duration> <target> [cadence]`

- **Label** — optional cue text; any text before the first duration (e.g. `Warm up`, `Hard`).
- **Duration** — `m`=minutes, `s`=seconds, `h`=hours (`1h2m30s`, `30s`, `5'`, `30"`).
  ⚠️ Distance uses `mtr` / `km` / `mi`. **`m` is MINUTES, not meters.**
- **Target**:
  - HR: `65-83% LTHR` (% of threshold HR), `70% HR` (% of max), or `Z2 HR` (HR zone).
  - Power: `60-80%` (% FTP), `220w` / `200-240w`, `Z2` / `Z3-Z4`, `CZ1` (custom zones).
  - Pace: `78-82% Pace`, `Z2 Pace`, `5:00/km Pace`.
  - `ramp 50-75%` for a gradual change; `freeride` to disable ERG.
- **Cadence** (optional, after target): `90rpm`, `90-100rpm`.

> A bare `Z2` means **power** when an FTP is set. For HR-zone targets use `Z2 HR`
> (or an explicit `% LTHR` range).

## Repeats (intervals)

Put `Nx` (e.g. `5x`) on its own line, with the repeated `- ` steps under it.
**A blank line before AND after the repeat block is required** — without the leading
blank line the `Nx` is ignored and the steps do not multiply. (A header form also
works: `Main Set 4x` followed by steps.)

### Worked example (HR-based threshold session, ~45 min)

```
- Warm up 12m 65-83% LTHR

5x
- Hard 3m 95-100% LTHR
- Easy 2m 65-70% LTHR

- Cool Down 8m 65-70% LTHR
```

Parses to: warmup + a `reps:5` block of [3 min hard, 2 min easy] + cooldown.

## Creating and scheduling via the MCP tools

Before choosing targets, call `get_sport_settings` and use the settings for
the workout's sport. For runs, select the entry whose sport types include
`Run`; do not reuse cycling FTP or zone boundaries. For Sean's hilly runs,
prefer running power when Run power zones are configured. If the needed zones
or threshold are missing, confirm whether to use pace or HR instead. Match the
intended 80/20 intensity to the configured zone names or ranges; do not assume
that a zone number means the same thing in both systems.

1. Find a target folder/plan: `get_workout_library` (folders), `get_workouts_in_folder`.
2. Create it: `create_workout(folder_id, name, workout_type, description=<step text>, ...)`.
   The `description` carries the step syntax above.
3. Inspect/verify: use `get_workout(workout_id)` to read back the parsed
   `workout_doc` when present.
4. Edit: `update_workout(workout_id, ...)` (only provided fields change).
5. Remove: `delete_workout(workout_id)`.

To put a session on the calendar as a planned workout, use `create_event` with
`category="WORKOUT"`, the activity `event_type`, and the same step syntax in the
description. A calendar event and a library workout are separate records; only
create both if both are needed.

## Verify after creating

- **Library workout:** Check `workout_doc` for the expected `reps: N`, nested
  steps, and target units. For `% LTHR` steps, expect `units: "%lthr"`, not
  power. If repeats did not expand, first check the blank lines around the
  repeat block and the `Nx` header. If `workout_doc` is missing, report that
  parsing could not be verified.
- **Calendar workout:** Read back the event with `get_event(event_id)` and
  confirm its date, category, sport, and description. Neither `create_event`
  nor `get_event` exposes `workout_doc` in this MCP. To verify parsed steps,
  inspect the workout in the Intervals.icu calendar. Check the destination app
  or device separately before claiming it synced.
