# Local API reference

HourLog serves a REST API at `http://localhost:5280/api`. The web UI, the timer widget, and your
own scripts all use it. This page lists every endpoint.

## Conventions

- The service listens on the loopback address only. Other PCs can't reach it.
- The API has no sign-in.
- The service refuses browser calls from other websites. A request with an `Origin` header that is
  not `localhost` gets `403`. Scripts such as `curl` and PowerShell send no `Origin` header, so they
  pass.
- Bodies and responses are JSON in camelCase. Enums are strings, for example `"Add"`.
- Times are ISO 8601 with an offset, for example `2026-11-06T09:30:00+02:00`. Dates are
  `yyyy-MM-dd` local dates.
- Durations in responses are whole seconds. Entries start and end on whole minutes, so their
  durations are multiples of 60. HourLog drops the seconds of a start or an end that you send, and
  rounds a duration to the nearest minute.
- Validation errors return `400` with a problem detail and an `errors` map of field names to
  messages.
- A missing item returns `404`.
- A change to an entry on a booked day returns `409`. See [Booking](#timesheet-and-booking).

The C# records behind these shapes are in `src/HourLog.Application/Contracts`. The TypeScript
copies are in `src/HourLog.Web/src/lib/types.ts`.

## OpenAPI description

The service publishes an OpenAPI description of every endpoint at
`http://localhost:5280/openapi/v1.json`. A script or an assistant can read it to find the paths
and their parameters. The description is generated from the code, so a new endpoint shows up
without a change to this page.

The timesheet and booking endpoints carry a summary and their response shape. A summary that
starts with `Read-only.` means that the call changes nothing. The other endpoints list their path,
tag, and parameters only.

## Example

Start a timer from PowerShell:

```powershell
Invoke-RestMethod -Method Post http://localhost:5280/api/timer/start `
  -ContentType 'application/json' -Body '{"description":"JIRA-7596 Release .NET 10"}'
```

Read last week's booking rows as CSV:

```bash
curl "http://localhost:5280/api/booking/export?from=2026-11-02&to=2026-11-08"
```

## Timer

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/timer` | | The running `EntryDto`, or `204` when no timer runs |
| POST | `/timer/start` | `{ description, projectId?, taskId?, tagIds?, type?, seriesName?, timeboxMinutes? }` | `SaveResult`. Stops any running timer first |
| POST | `/timer/stop` | | `SaveResult`, or `204` when no timer runs |
| POST | `/entries/{id}/continue` | | `SaveResult` with a new running entry that copies the details |
| GET | `/timer/sleep` | | `SleepGapDto` when the PC slept while the timer ran, or `204` |
| POST | `/timer/sleep` | `{ action }` | `204`. See the actions below |

The sleep actions are:

- `Keep`: count the time the PC slept.
- `Discard`: stop the timer at the moment the PC went to sleep.
- `DiscardAndContinue`: stop the timer at that moment and start it again when the PC woke up.

`type` is `Work`, `Meeting`, `Review`, or `Other`, and defaults to `Work`. `seriesName` names a
recurring meeting series, up to 100 characters, and only a `Meeting` keeps it. `timeboxMinutes`
takes 1 to 480. The service sends a `timebox-soon` notification at 80% and a `timebox` notification
at 100%, once each per entry.

## Entries

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/entries?from&to&q` | | `EntryDto[]` that start in `[from, to)` |
| GET | `/entries/week?date` | | `WeekDto`: days, grouped entries, and totals |
| GET | `/entries/{id}` | | `EntryDto` |
| POST | `/entries` | `EntryInput` | `SaveResult` |
| PUT | `/entries/{id}` | `EntryInput` | `SaveResult` |
| DELETE | `/entries/{id}` | | `{ changeBatchId }` |
| POST | `/entries/{id}/duplicate` | | `SaveResult` |
| POST | `/entries/{id}/split` | `{ at }` | Both halves |
| POST | `/entries/copy` | `{ ids, date }` | `{ entries, overlaps, changeBatchId }`. Copies stopped entries to `date` with the same local start time and duration. One undo |
| POST | `/entries/{id}/round-up` | `{ minutes? }` | `SaveResult`. Moves the end so the duration rounds up to the next step |
| POST | `/entries/bulk` | `{ ids, projectId?, taskId?, tagIds?, setType?, type?, seriesName?, delete? }` | `{ changeBatchId, count }` |
| POST | `/undo/{changeBatchId}` | | `204` |
| GET | `/suggestions?q&limit` | | Earlier descriptions with their project, task, and tags |

`EntryInput` is `{ description, date?, start, end?, duration?, projectId?, taskId?, tagIds?,
customFields?, type?, seriesName?, timeboxMinutes? }`:

- `start` and `end` take `HH:mm` together with `date`, or a full ISO time.
- If `end` is earlier than `start`, the entry ends the next day.
- `duration` takes `1.5`, `1:30`, `90m`, `1h30`, or `1h 30m`. A bare number means hours.
- `customFields` maps a custom field id to its value. Leave it out on an update to keep the stored
  values.
- `type`, `seriesName`, and `timeboxMinutes` work as on `/timer/start`. Leave one out to keep the
  stored value. An empty `seriesName` or a `timeboxMinutes` of `0` clears it. A changed timebox on
  a running entry marks the thresholds it has already passed as sent.
- In `/entries/bulk`, `setType: true` sets `type` and `seriesName` on every entry.

`EntryDto` has `type`, `seriesName`, and `timeboxMinutes` too.

`SaveResult` is `{ entry, overlaps, changeBatchId }`. `overlaps` lists other entries that share
time with the saved one. Overlaps are allowed. Pass `changeBatchId` to `/undo` to revert the
whole change.

## Projects, clients, tags, and settings

| Method | Path | Body |
| --- | --- | --- |
| GET | `/projects?includeArchived` | |
| POST | `/projects` | `{ name, clientId?, color?, customFields?, hourlyRate?, excludedFromTargets?, excludedFromBooking? }`. With `excludedFromTargets` on, the time of the project doesn't count in `/progress`. With `excludedFromBooking` on, the booking check, export, and preview leave the project out |
| PUT | `/projects/{id}` | The POST body plus `archived`. A missing `hourlyRate` removes the project rate |
| PUT | `/projects/{id}/archived` | `{ archived }`. Changes only the archived flag and skips the custom field checks |
| DELETE | `/projects/{id}` | Deletes a project with no entries. Returns `{ changeBatchId, entries }`. A project with entries gives 400 |
| POST | `/projects/{id}/merge` | `{ targetId }`. Moves the entries, planner items, rules, and tasks to the target, then deletes the project. Returns `{ changeBatchId, entries }`. Entries on booked days give 400 |
| POST | `/projects/{id}/tasks` | `{ name, customFields? }` |
| PUT | `/tasks/{id}` | `{ name, archived, customFields? }` |
| GET | `/clients` | |
| POST | `/clients` | `{ name, logoUrl?, hourlyRate?, currency?, customFields?, excludedFromBooking? }`. A missing `customFields` skips the required field check. With `excludedFromBooking` on, the booking check, export, and preview leave out all projects of the client |
| PUT | `/clients/{id}` | `{ name, archived, logoUrl?, hourlyRate?, currency?, customFields?, excludedFromBooking? }`. A missing `logoUrl` removes the logo, a missing `hourlyRate` removes the rate, a missing `currency` means `EUR`, a missing `customFields` keeps the stored values, and a missing `excludedFromBooking` makes the client bookable again |
| GET | `/tags?includeArchived` | |
| POST | `/tags` | `{ name }` |
| PUT | `/tags/{id}` | `{ name, archived }` |
| GET | `/settings` | |
| PUT | `/settings` | The full `SettingsDto` |

`tagsEnabled` in `SettingsDto` is `true` by default. When it is `false`, the UI hides tags. The tag
endpoints, the `tagIds` fields, and the exports still work, and stored tags stay on their entries.

`moneyInExports` in `SettingsDto` is `false` by default. It lets the `summary-csv` and `xlsx` report
exports carry rates and earnings when `hourlyRatesEnabled` is on too. The full export ignores it.

`language` in `SettingsDto` is `system`, `en`, `ro`, or `ru`. It sets the language of error messages
(`title`, `detail`, and the field errors), reminders, and the PDF and Excel reports. `system` follows
the Windows display language. CSV and JSON exports stay English.

### Hourly rates

A client has an optional `hourlyRate` and a `currency`. A project has an optional `hourlyRate` that
overrides the client rate. The currency belongs to the client only, so a project is always billed in
the currency of its client. A project without a client uses `EUR`. The `ClientDto` and `ProjectDto`
return these fields.

- `hourlyRate` is `null` (no rate) or a number from 0 to 100000 with at most two decimals. A rate of
  0 is a rate: it wins over the client rate and earns nothing.
- `currency` is a three letter code such as `EUR` or `USD`. HourLog stores it in upper case and checks
  the shape only, not a list of codes. An empty or missing value means `EUR`.
- A bad value returns `400` with the field name `hourlyRate` or `currency`.

## Custom fields

| Method | Path | Body |
| --- | --- | --- |
| GET | `/custom-fields?includeArchived` | |
| POST | `/custom-fields` | `{ name, type, level, options?, required }` |
| PUT | `/custom-fields/{id}` | The POST body plus `archived`. You can't change `type` or `level` |

- `type` is `Text`, `Number`, `List`, or `Checkbox`.
- `level` is `Entry`, `Client`, `Project`, or `Task`.
- Validation errors use keys such as `customFields.Location`.

## Routing rules

Routing rules fill in the project and task of an entry from its description.

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/routing-rules` | | Rules in the order they apply |
| POST | `/routing-rules` | `{ matchType, pattern, projectId, taskId?, enabled }` | The new rule |
| PUT | `/routing-rules/{id}` | The POST body | The rule |
| DELETE | `/routing-rules/{id}` | | `204` |
| POST | `/routing-rules/reorder` | `{ ids }` with every id once | The rules in the new order |
| GET | `/routing/resolve?description` | | `{ ruleId, projectId, taskId }`, or `204` when no rule matches |

`matchType` is `JiraKey`, `Prefix`, `Contains`, or `Regex`. The first enabled rule that matches
wins.

## Reports, export, and import

Every report takes these query parameters:

- `from` and `to`: local dates, both included, at most five years apart.
- `clients`, `projects`, `tasks`, and `tags`: optional comma-separated ids. In `clients`, the empty
  GUID means "no client." In `projects`, it means "no project."
- `booked`: optional. `true` keeps entries on booked days only. `false` keeps entries on days that
  aren't booked.
- `q`: optional text or Jira key.
- `rounding`: optional step in minutes, from 0 to 60. `0` turns rounding off.
- `withinTargets`: optional. `true` leaves out the entries of projects that don't count toward the
  targets, such as on-call standby. Entries without a project stay. The **Analytics** page sends it
  unless you pick a project.

| Method | Path | Extra query | Returns |
| --- | --- | --- | --- |
| GET | `/reports/analytics` | | `AnalyticsDto`: key figures, days, projects, tags, weekdays, hours, top activities, and one row per date, project, and task |
| GET | `/reports/detailed` | | `DetailedReportDto`: the entries that start in the period |
| GET | `/reports/export` | `format`, `filterText` | A file. `format` is `csv`, `summary-csv`, `xlsx`, `pdf`, or `pdf-entries` |
| POST | `/import` | `fileName` with a raw body | `ImportResultDto`: counts, issues per row, and a `changeBatchId` for undo |
| GET | `/import/history` | | The last 50 imports |

Notes:

- Reports split entries that cross midnight and count only the days in the period.
- `/reports/analytics` has `workPattern`, in time only:
  - `afterHours`: time before work, after work, and on non-working days, from the working hours and
    days in the settings, with its `share` of all time and the five days with the most.
  - `suspicious`: entries that start in the period and last 10 hours or more or cross midnight. An
    end at midnight doesn't count as crossing. `count` is all of them, `entries` the 20 longest.
  - `longDays`: days over the daily target (8 hours without one) by more than one and two hours,
    `secondsAboveTarget` on the first kind, `longestRun` of such calendar days in a row, and the five
    longest days with their main project.
  - `focus`: per worked day, activities and switches on average, `averageBlockSeconds`, and
    `deepWorkShare`: the time in blocks of 90 minutes or more. A block is a run of entries on one
    activity (first Jira key, else the description) with gaps of 5 minutes or less.
- Rounding applies to each date, project, and task row.
- `hourlyRatesEnabled` echoes the setting of the same name, which is `false` by default. When it is
  `false`, every rate and earnings value is `null`, `earningsTotals` is empty, and the `summary-csv`
  and `xlsx` exports leave out the rate and earnings columns. The client and project endpoints still
  accept and return rates, and the full export keeps them.
- `moneyInExports` is `true` only when both `hourlyRatesEnabled` and the `moneyInExports` setting
  are on. The setting is `false` by default. When `moneyInExports` is `false`, the `summary-csv` and
  `xlsx` exports leave out the rate, currency, and earnings columns and the per-currency totals, even
  though the analytics response still carries earnings. The PDF reports never show money.
- Each row, and each project in `projects`, has `earnings` and `currency`, plus `hourlyRate` on a row.
  They are `null` when the project and its client have no rate. Earnings are the rate times the
  rounded hours of the row (the exact hours when rounding is off), rounded to two decimals, halves away
  from zero. A project's earnings are the sum of its rounded rows.
- `earningsTotals` has one `{ currency, amount }` per currency, sorted by currency. HourLog never adds
  amounts of different currencies. Rows without a rate count in no total.
- Earnings are computed from the current rates each time. They are not stored per entry, so changing a
  rate also changes the earnings of past and booked days.
- With `moneyInExports` on, the `summary-csv` file adds the columns `Rate`, `Currency`, and `Earnings` after `Difference (h)`
  and before the custom field columns. Rows without a rate leave the three cells empty. A tool that
  reads the file by column position after the first nine columns must account for the shift. The
  `csv` (entries) and booking files are unchanged.
- The `xlsx` workbook has two sheets. **Summary** has one row per date, project, and task, with
  totals. **Entries** has one row per entry. Dates, times, durations, and hours are Excel values,
  not text. The Summary sheet ends with the columns **Earnings** (a number, empty without a rate) and
  **Currency**. The Total row leaves them empty. Under it, one **Total** row per currency sums the
  earnings with `SUMIF`.
- `POST /import` takes a CSV file as the multipart field `file` or as the raw body, up to 20 MB.
- The import skips a row when the same row was imported before, or when an entry with the same
  start, end, and description exists. It also skips rows on booked days.

## Timesheet and booking

| Method | Path | Body or query | Returns |
| --- | --- | --- | --- |
| GET | `/timesheet?date` | Any day of the week. Defaults to today | `TimesheetDto` |
| PUT | `/timesheet/cell` | `{ date, projectId, taskId, seconds, mode }` | `{ timesheet, changeBatchId }` |
| POST | `/timesheet/carryovers` | `{ items: [{ date, projectId, taskId, seconds }] }` | `{ timesheet, changeBatchId }` |
| DELETE | `/timesheet/carryovers/{id}` | | `{ timesheet, changeBatchId }` |
| GET | `/booking` | | `{ periods, openWeeks }` |
| POST | `/booking` | `{ from, to }`, at most 31 days | `201` with the booked period |
| DELETE | `/booking/{id}` | | `204` |
| GET | `/booking/check?from&to` | | `{ from, to, issues, shortfalls, overTarget }` |
| GET | `/booking/export?from&to&rounding&skipIncomplete&layout&format&weekStart` | | The booking export, as CSV or as an Excel workbook |
| GET | `/booking/preview?week&weekStart&skipIncomplete&external` | | The week grid of one week as JSON, with booked minutes per day |

### Timesheet cells

`TimesheetDto` has a row per project and task. Each row has seven cells with `seconds`,
`entryCount`, and `running`. `entryCount` counts the entries that start on that day.

When you set a cell, the service does the following:

- If the cell is empty, it adds one manual entry. The entry copies the description, tags, and entry
  fields from the latest entry of the row. It starts where the tracked time of that day ends, or at
  the start of the working day.
- If the cell has entries, `mode` decides:
  - `Add` adds the difference as a new entry. The new value must be higher.
  - `AdjustLast` moves the end of the latest entry of the cell.
  - `Replace` deletes the entries of the cell and adds one entry with the new value. `0` deletes
    them.

The whole edit is one change batch, so `/undo/{changeBatchId}` reverts it.

### Booked hours and carry-overs

Entries hold the time you worked. Booked time is what you book: the worked time of a cell, minus
the time moved out of it, plus the time moved into it. Carry-overs never change entries.

`TimesheetDto` has these booked fields:

- Each cell: `bookedSeconds`, `movedOutSeconds`, `movedInSeconds`, and `shortfallSeconds`, the time
  moved out that the cell no longer holds. `bookedSeconds` is never below `0`.
- Each row: `counted`, which is `true` when the row counts toward booking and targets, `bookable`,
  which is `false` when the project or its client is excluded from booking, and `bookedSeconds`. Time
  without a project counts but can't move.
- Each day: `bookedSeconds`.
- The week: `bookedSeconds`, `targetSeconds` (the weekly target, `0` for none), `surplusSeconds`, and
  `carryOvers`, the moves out of the week and into it.

Booking uses exact minutes: the timesheet, the check, and the export by default. The booking
rounding setting only rounds the **Analytics** reports. The preview returns exact minutes and booked
minutes, which follow the booking granularity setting. See [Booked minutes](#booked-minutes).

`POST /timesheet/carryovers` moves whole minutes out of cells of one week to the first day of the
next week, on the same project and task. It returns `400` when the items come from more than one
week, an amount isn't a whole number of minutes, the row doesn't count or has no project, the cell
has a running timer, or an amount is more than the cell's booked time. It returns `409` when the
source day or the target day is booked.

`DELETE /timesheet/carryovers/{id}` puts the time back on its source day. It returns `400` when time
from the target cell has moved on to a later week. Remove that later move first.

Both calls are one change batch, so `/undo/{changeBatchId}` reverts them.

### Booked periods

- `POST /booking` fails with `400` when the days overlap a booked period, or when the running timer
  started on one of them.
- While a period is booked, any write that adds, changes, or deletes an entry on one of its days
  returns `409`. Delete the period to unlock it.
- `openWeeks` lists the finished weeks of the last eight that have tracked time and are not booked.
- A full import, which restores a backup, can bring back entries on booked days.

### Booking check and export

`/booking/check` lists entries that have no project, or that miss a required entry, project, or
task field. `shortfalls` lists cells that moved out more time than they hold. `overTarget` lists the
weeks of the period whose booked time is above the weekly target.

The export and the preview use booked hours: carry-overs are taken off their source day and added
on their target day, with the activities of their source.

`/booking/preview` also returns:

- `overTarget`: the week, when its booked time is above the weekly target.
- `shortfalls`: cells that moved out more time than they hold.
- `carryOvers`: the moves of the week. Each has `direction` (`in` for time from the week before, `out`
  for time moved to the next week), `sourceDate`, `targetDate`, `project`, `task`, and exact
  `minutes`. Moved-in time is already in `rows`, on its target day, so that day can hold more than was
  worked on it.

The check, the export, and the preview leave out the entries of a project with
`excludedFromBooking`, and of every project of a client with `excludedFromBooking`. Entries without
a project stay in, and the check flags them.

`/booking/export` takes these optional parameters:

- `layout`: `days` (default) gives one row per date, project, and task. `week` gives one row per
  week, project, and task, with a column per day.
- `format`: `csv` (default) or `xlsx`. A CSV has no cell types, so a spreadsheet can read a text
  value such as `02217` as the number 2217. The workbook stores text fields as text and hours as
  numbers.
- `weekStart`: the first day of a week in the `week` layout, such as `Monday`. The default is
  `Sunday`.

With `layout=week`, each row has these columns:

- `Week`: the date of the first day of the week. A period that covers parts of two weeks gives two
  rows per project and task.
- `Client`, `Project`, `Task`, and one column per project field and per task field.
- `Description`: one text for the whole week, for example
  `LOCK-7 Fix the label printer; LOCK-12 Locker firmware; meetings`. Each Jira key shows once with
  its whole title, the activity with the most time first. An activity without a
  Jira key that has one of the `bookingMeetingWords` of `SettingsDto` becomes the tag `meetings`.
  The text stays under `bookingDescriptionMaxLength` characters: first the smallest activities lose
  their title, then the tag goes, then the smallest activities become a count such as `+2`.
- Seven day columns, such as `Sun` to `Sat`, with the hours. A day without time is empty.
- `Total`.

`/booking/preview` returns the `week` layout of one week as JSON. It reads only and changes
nothing, so a script or an assistant can get the whole week in one call:

```bash
curl "http://localhost:5280/api/booking/preview?week=2026-11-09"
```

- `week`: any day of the week. The default is today.
- `weekStart`: the first day of the week, such as `Monday`. The default is `Sunday`. `from`, `to`,
  and the seven days of each row all start on this day.
- `skipIncomplete` works as in `/booking/export`.
- `external`: hours that the booking system already has, as `code:yyyy-MM-dd:minutes`, such as
  `external=40135:2026-11-25:30`. Repeat the parameter or split items with commas. The day must
  fall in the week. A wrong item returns `400`.

The response has `contractVersion`, now `1`. It goes up when a field is removed or renamed or
changes its meaning. New fields keep it. A tool that reads the preview should check it and stop
on a version it doesn't know. `docs/booking-preview-contract.txt` lists every field, and a test
fails when the response and the list differ.

The response is `{ from, to, firstDay, roundingMinutes, rows, totalHours, issues }`. The
`roundingMinutes` of the reports is always `0` here:

- Each row is `{ weekStart, client, project, task, projectFields, taskFields, fields, description,
  activities, days, totalHours }`. `projectFields` and `taskFields` map a custom field name to its
  value. `fields` holds both, and a task field wins over a project field with the same name. Use
  it for a value that a task can override, such as the booking task of a project that books to
  more than one task.
- The preview never cuts text. `description` ignores `bookingDescriptionMaxLength`. Only the file
  exports apply that limit. The description still lists each Jira key once and replaces meetings
  with the tag `meetings`.
- `activities` has one `{ description, minutes }` per activity, with the description exactly as you
  entered it, meetings included, and its exact tracked minutes.
- `days` has seven items of `{ date, day, hours, minutes, duration, minutesExact, minutesBooked,
  durationBooked, external }`. `minutes`, `minutesExact`, `duration`, and `hours` are exact.
  `minutesBooked` and `durationBooked`, such as `0:20`, are the time to enter in the booking
  system. `external` is `true` on a day that the booking system already has: it books `0`.
- Each row and the response itself also have `totalMinutes` and `totalDuration` next to
  `totalHours`. Each row also has `totalMinutesExact`, `totalMinutesBooked`, and
  `totalDurationBooked`. External days are left out of them. A row whose days are all external is
  left out.
- `issues` is the list that `/booking/check` returns for the week. The time of those entries is in
  the rows unless you pass `skipIncomplete=true`.
- `overTarget` holds the target week that has the middle day of the preview week.

### Booked minutes

Many booking systems take time in steps and round each cell up, so 0:15 becomes 0:20. Rounding
each cell on its own changes the week total. The preview rounds with the largest-remainder method
instead, so the week keeps its exact total:

1. Each cell rounds down to the `bookingGranularityMinutes` setting, 10 by default.
2. The week target is the exact total of the week rounded to the nearest step, external hours
   included. External hours count toward it, and their cells book nothing.
3. Cells get one more step, largest remainder first, until the week reaches the target. A cell
   with no time never gets time. When external hours are above the HourLog time, cells give a
   step back instead.
4. Each row stays within one step of its exact total when it can. On ties, the step goes to the
   cell whose day total ends closest to the daily target, 8:00 by default.

Every booked cell is a multiple of the step. The response has these totals:

- `granularityMinutes`: the step. `0` books the exact minutes.
- `targetMinutes`: the week total to book, external hours included.
- `totalMinutesBooked`: the booked minutes of the rows.
- `weekMinutesBooked`: `totalMinutesBooked` plus the external hours. It equals `targetMinutes`.
- `external`: one `{ code, date, minutes, hourLogMinutes, matchedRows }` per external item.
  `hourLogMinutes` is the exact HourLog time that the item replaced.

An external code matches a row when it equals the value of one of the row's custom fields, the
project or task name, or the first word of the project or task name. For example, `40135` matches
the project `40135 Service Request Management`.

With `layout=days`, `/booking/export` returns one row per date, project, and task with these columns:

- `Date`, `Client`, `Project`, and `Task`.
- One column per project field and per task field, such as `Project field: Booking code`.
- `Hours`: exact. Pass `rounding`, in minutes, to round each row to that step instead.
- `Exact hours`.
- `Memo`: the activities of the row with their share of the hours, for example
  `LOCK-12 Locker firmware (1.25), Code review (0.75)`. An activity is the first Jira key of an
  entry, or its description. The shares add up to the hours of the row.

Rows without time are left out. With `skipIncomplete=true`, the export leaves out the entries
that the check lists.

## Planner

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/plan?from&to` | | Days in the range (at most 62) with items and totals, the backlog, and the overdue count |
| POST | `/plan` | `PlanItemInput` | The new item |
| PUT | `/plan/{id}` | `PlanItemInput` | The item |
| POST | `/plan/{id}/move` | `{ date, position? }`. A null `date` moves the item to the backlog | The item |
| POST | `/plan/{id}/copy` | `{ date, position? }`. Without `position`, a copy on the same day goes right below the original | `201` and the new item. The copy starts not done |
| DELETE | `/plan/{id}` | | `204`. A soft delete |
| POST | `/plan/{id}/restore` | | The restored item |
| POST | `/plan/calendar/preview?from&to` | A multipart `.ics` file | The meetings in the range. Saves nothing |
| POST | `/plan/import` | `{ items }` | `{ created }`. Saves all items or none |
| POST | `/plan/roll-over` | | `{ moved, to }`. Moves unfinished items of past days to today |

The planner API stays on when you turn the planner off in **Settings**.

## Journal

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/journal?from&to&q` | | Notes, newest first, each with `mood`, `userMood`, `score`, `doneCount`, and `notDoneCount`. Bounds are optional. `q` ignores case and diacritics |
| PUT | `/journal/{date}` | `{ text, mood }`. A null `mood` lets the analysis decide | The note. Creates it or updates the day's note |
| DELETE | `/journal/{id}` | | `204`. A soft delete |
| POST | `/journal/{id}/restore` | | The note. `400` when the day has a newer note |
| POST | `/journal/analyze` | `{ text }` | `{ mood, score, positiveWords, negativeWords, done, notDone }`. Saves nothing |
| GET | `/journal/summary?from&to` | | One point per note day and the totals per mood |

`mood` is `Positive`, `Neutral`, or `Negative`. The analysis runs offline and is never stored, so
better word lists update old notes too. The journal API stays on when you turn the module off.

## Writing assistant

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/assistant` | | `{ provider, claudeModel, hasApiKey, ollamaUrl, ollamaModel }`. The key never comes back |
| PUT | `/assistant` | `{ provider, claudeModel, apiKey, ollamaUrl, ollamaModel }`. A null `apiKey` keeps the saved key, `""` removes it | The settings |
| POST | `/assistant/rewrite` | `{ mode, text }` | `{ text, provider, model }`. Saves nothing |

`provider` is `Off`, `ClaudeCode`, `Claude`, or `Ollama`. `ClaudeCode` runs the `claude` program
from `claudeCodePath`, or the one HourLog finds when the path is empty (`claudeCodeFound`), with no
tools and no saved session. Until a provider is saved, it is `ClaudeCode` when the program is found
and `Off` when not. `POST /journal/analyze` uses the same provider and adds `by`, the model that
answered. With the assistant off, `by` is null and the offline word lists answer. `mode` is `Improve`, `Grammar`, or `Translate`. A
rewrite with the assistant off returns `400`. A rewrite the model can't answer, for example with a
wrong key or a stopped Ollama, returns `502` with a message that says what to do. The API key is
encrypted with ASP.NET Data Protection and is not in the full export.

## Meetings

| Method | Path | Body | Returns |
| --- | --- | --- | --- |
| GET | `/meetings/status` | | `MeetingStatusDto`: this week's meeting share, the limit, and the review state |
| POST | `/meetings/banner/dismiss` | | `204`. Hides the banner for the current week |
| GET | `/meetings/series?q&limit` | | Earlier series names that contain `q`, most recent first |
| GET | `/meetings/review?month` | | `MeetingReviewDto` for `month`. Defaults to last month |
| PUT | `/meetings/review` | `{ month, answers: [{ seriesName, answer, note? }] }` | `MeetingReviewDto` |
| POST | `/meetings/review/postpone` | | `204`. The review no longer opens by itself this month |
| GET | `/meetings/reviews` | | `MeetingReviewMonthDto[]`, newest month first |

`MeetingStatusDto` has these fields:

- `weekStart`, `weekEnd`, `weekSeconds`, `weekMeetingSeconds`, and `weekSharePct`. A running
  timer counts up to now. `weekSharePct` is `null` when the week has no time.
- `limitPercent`, from the `meetingShareLimitPercent` setting. `overLimit` is `true` when the share
  is above it. `showBanner` is `overLimit` unless the banner is hidden for this week.
- `reviewMonth`, `reviewSeriesCount`, and `reviewAnsweredCount` for last month.
- `reviewPending`: last month has series that aren't answered. `reviewAutoOpen`: the review is
  pending and wasn't saved or postponed this month.

`answer` is `Yes`, `No`, or `Unsure`. A note takes up to 1,000 characters. Each answer stores the
series hours at the time of saving. Answering a series again in the same month replaces the old
answer. `AnalyticsDto` has `meetings`: `{ meetingSeconds, totalSeconds, sharePct, types }`, with
the time per entry type for the period and filters.

## System, progress, backups, and full export

| Method | Path | Returns |
| --- | --- | --- |
| GET | `/system` | Version, commit, runtime, operating system, Windows service flag, start time, and time zone |
| GET | `/progress` | Tracked seconds today and this week, the targets, and whether a timer runs. Projects with `excludedFromTargets` don't count, and a timer on one gives `isRunning: false`. Carry-overs count as on the Timesheet: time moved in counts on its target day, and time moved on no longer counts on its source day. Also the week forecast: `weekLeftSeconds`, `weekLeftPerWorkdaySeconds`, `weekFinishAt` (local time with offset, `null` when reached or out of reach at the working hours), and `weekReached` |
| GET | `/backups` | Database path and size, backup folder, retention, last and next backup, and the backups |
| POST | `/backups` | `201` with the new backup file |
| GET | `/backups/{name}` | The backup file. Only names like `hourlog-20261106-093000.db` are served |
| GET | `/export/full` | Everything as one JSON file |
| POST | `/import/full` | `{ counts, backupName }` |

The full export has `format: "hourlog-full-export"` and `version: 2`. It holds the settings,
custom fields, clients, projects, tasks, tags, routing rules, entries, plan items, booked
periods, journal notes (`dailyNotes`), and meeting reviews (`meetingReviews`). Each entry has
`type`, `seriesName`, `timeboxMinutes`, and `timeboxNotified`. An entry without `type` imports as
`Work`. It leaves out deleted entries and the undo history.

Version 2 added `hourlyRate` and `currency` to each client and `hourlyRate` to each project. The
import still reads version 1 files, where the missing fields mean no rate and `EUR`. It refuses a
file with a newer version, and an older HourLog refuses a version 2 file, so no rates are dropped
silently. It also refuses a file with a rate or currency that the catalog would not accept.

The full import takes the file as a multipart field `file` or as the raw body. It takes a backup
first, then adds only the rows that are missing. It matches rows by id, and clients, projects,
tasks, tags, and custom fields also by name. It never changes or deletes existing rows, so the rates
of a client or project that already exists stay as they are.

## Updates

| Method | Path | Returns |
| --- | --- | --- |
| GET | `/update` | The update status |
| POST | `/update/check` | Checks GitHub now and returns the status |
| POST | `/update/install` | `202` with the status. Backs up the database and starts the installer |

The status has these fields:

- `state`: `Idle`, `Checking`, `UpToDate`, `Downloading`, `Ready`, `Installing`, or `Failed`.
- `currentVersion` and `latestVersion`. `latestVersion` is set only when a newer release exists.
- `releaseNotes`, `releaseUrl`, and `publishedAt` of that release.
- `downloadBytes` and `downloadedBytes` while the installer downloads.
- `lastCheckedAt` and `error`.
- `checkEnabled`: whether the background check runs.
- `canInstall`: `true` when the installer is ready and the service runs as a Windows service.

`/update/install` answers `400` when no update is ready, when the downloaded file no longer matches
its checksum, or when the service doesn't run as a Windows service.

## Live updates

`GET /events` is a server-sent events stream with three events:

- `ready`: sent when you connect.
- `changed`: sent after every write. Bursts of writes collapse into one event.
- `notify`: a reminder as JSON, `{ kind, title, message, at }`.

`kind` is one of `no-timer`, `long-timer`, `end-of-day`, `sleep`, `week-not-booked`,
`update-ready`, `week-limit-soon`, `week-limit`, `timebox-soon`, or `timebox`. The service
checks reminders every 30 seconds and follows the working days, hours, and thresholds in the
settings.
