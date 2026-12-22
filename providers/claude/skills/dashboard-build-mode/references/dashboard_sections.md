# Dashboard sections, with shapes

Shapes here come from a working dashboard. `dashboard_reference` gives the full schema for a topic.
Everything is checked on write; a wrong key is refused ("Extra inputs are not permitted").

## Build order

identity, access.people, connectors, events, dataStructures, agents, actions, panels, metrics, screens, seed.
An element names only elements from earlier sections. An agent never names an action: the action's `access` names the agent.

## identity (`dashboard_set_foundations identity=`)

`{"title": "Support desk", "branding": {...}, "delivery": {...}}`. Read `dashboard_reference topic=branding` and `topic=delivery`.

## access_people

Who may open it. Needs `name` (short_text), `email` (email) and `level` (required single_select with only `global` and `assigned`):

```json
{"label": "Leads and agents", "idField": "email", "draft": true, "initialRows": 3, "validation": {"minItems": 1, "maxItems": 100},
 "fields": [
  {"key": "name", "type": "short_text", "label": "Name", "validation": {"required": true}},
  {"key": "email", "type": "email", "label": "Email", "widget": "email_input", "validation": {"required": true}},
  {"key": "level", "type": "single_select", "label": "Role", "widget": "dropdown", "validation": {"required": true},
   "config": {"options": {"kind": "static", "options": [{"value": "global", "label": "Lead"}, {"value": "assigned", "label": "Agent"}]}}}]}
```

`global` sees every record; `assigned` sees the records that name them.

## connectors and events

`[{"id": "inbox", "kind": "gmail", "label": "Support mailbox"}]` and `[{"id": "ticket_assigned"}, {"id": "reply_requested", "label": "Reply requested"}]`.
The account is connected by the person running the dashboard, on a screen with a `connection` component.

## dataStructures

A list of records (default) or an object (`"shape": "object"`).

List:
```json
{"id": "tickets", "label": "Tickets", "idField": "ticket_no", "nameField": "subject",
 "fields": [{"key": "ticket_no", "type": "integer", "label": "Ticket number", "config": {}},
            {"key": "subject", "type": "short_text", "label": "Subject", "config": {}},
            {"key": "closed_at", "type": "datetime", "label": "Closed", "config": {}},
            {"key": "owner", "type": "single_select", "label": "Owner", "widget": "dropdown",
             "config": {"options": {"kind": "people", "valueField": "email", "labelField": "name"}}}],
 "groups": [{"key": "open", "label": "Open", "when": {"expr": "record.closed_at == null"}}],
 "store": {"kind": "records", "access": {"fields": ["owner"]}, "searchFields": ["subject"]}}
```
`idField` names the field that identifies each record (`id` when left out). `groups` say which records belong together (a figure or a table can use one). `store.kind: "records"` keeps records one at a time; `access.fields` names the fields that say who may see a record (needs `access_people`, and those fields must be people pickers: `options.kind: "people"` with `valueField` and `labelField`).

Object (what a settings screen fills in, key by key; refuses idField, groups, store, initialRows, validation):
```json
{"id": "time_saved", "shape": "object", "fields": [
  {"key": "assign_minutes", "type": "integer", "label": "Minutes saved per assignment", "config": {}},
  {"key": "rates", "type": "group", "label": "Rates", "config": {"fields": [{"key": "triage", "type": "decimal", "label": "Triage", "config": {}}]}}]}
```
Field types: `dashboard_reference topic=field_types`, then `topic=field_type name=<type>`.
Types that draw other things (`record_table`, `action_button`, `metric`, `event_log`...) are not record fields.
A field that is a classifier's criteria text: a list may declare a read-only `long_text` named `distilled_category_criteria`; the platform fills it.

## agents

```json
{"id": "triage", "label": "Email triage", "agent": "Support email triage",
 "listensTo": [{"event": "email_received", "from": "inbox"}],
 "agentPermissions": [{"of": {"dataStructure": "tickets"}}],
 "sendsFrom": "inbox", "canSend": false, "onFailure": "draft_failed",
 "settings": [{"key": "paused", "type": "yes_no", "label": "Paused", "config": {"yes": "Yes", "no": "No"}}]}
```
A setting can be a choice, a yes or no, or a number. `shared: true` lets an expression read it as `settings.<agent>.<key>.value`. A `paused` setting must be yes_no.
`onFailure` names an action whose `access` includes `agent:<id>`. It is checked when actions are written.

## actions

```json
{"id": "assign", "label": "Assign", "of": {"dataStructure": "tickets"},
 "access": ["global", "member", "agent:triage"],
 "inputs": [{"key": "note", "type": "long_text", "label": "Note for the owner", "widget": "textarea"}],
 "enabledWhen": {"expr": "draft.owner != null"},
 "validate": [{"require": {"expr": "len(trim(action.note)) < 500"}, "message": "Keep the note under 500 characters."}],
 "effects": [{"kind": "set", "values": {"owner": {"expr": "draft.owner"}, "owner_note": {"expr": "action.note"}}}],
 "acknowledgement": "Assigned to {{draft.owner}}.",
 "ui": {"closePanel": true},
 "emits": {"name": "ticket_assigned", "payload": {"ticket_no": {"expr": "record.ticket_no"}}}}
```
Effects: `set` (values of the record in view; with `on: {dataStructure}` of an object or of every record that matches `where`), `append` (a new record), `remove`.
`include: [other actions]` runs them too (same `of`, and the inputs they read). `access` values: `global`, `assigned`, `member`, `agent:<id>`.

## panels

What opens when a row is clicked. `base` holds components by key; each variant (chosen by an expression on the record, first match wins, so put the most specific first) lists its components and its footer buttons. `{"fromBase": "<key>"}` reuses a base component; `{"key": "owner"}` with only a key is the record field of that name.

```json
{"id": "ticket", "of": {"dataStructure": "tickets"}, "titleFrom": {"field": "subject"},
 "base": {"details": {"key": "details", "type": "summary", "label": "Details", "widget": "description_list",
          "config": {"items": [{"label": "Owner", "field": "owner"}, {"label": "Note", "field": "owner_note", "emptyText": "None"}]}}},
 "variants": [
  {"when": {"expr": "record.closed_at != null"}, "components": [{"fromBase": "details"}], "footer": []},
  {"when": {"expr": "record.owner == null"}, "components": [{"fromBase": "details"}, {"key": "owner"}],
   "footer": [{"key": "assign", "type": "action_button", "config": {"action": "assign"}}]},
  {"when": {"expr": "record.owner != null"}, "components": [{"fromBase": "details"}],
   "footer": [{"key": "close", "type": "action_button", "config": {"action": "close"}}]}]}
```
`variants` is required. A table opens the panel with `display.rowAction: "<panel id>"`.

## metrics

Each kind has its own shape:
```json
{"id": "open", "label": "Open", "type": "count", "of": {"dataStructure": "tickets", "group": "open"}, "sliceBy": ["owner"]}
{"id": "reply_time", "label": "Reply time", "type": "median", "of": {"dataStructure": "tickets"}, "value": {"start": "received_at", "end": "first_sent_at"}, "format": "duration"}
{"id": "emails_in", "label": "Emails in, 7 days", "type": "series", "of": {"event": "email_received"}, "bucket": "day", "since": "7d"}
{"id": "routed", "label": "Assignments by the agent", "type": "changes", "of": {"action": "assign"}, "by": "agent:triage", "on": {"dataStructure": "tickets", "field": "owner"}}
{"id": "hours_saved", "label": "Hours saved", "type": "formula", "formula": "metric.assigned * records.time_saved.assign_minutes / 60"}
```
Kinds: `count` (records, or events/actions), `median`, `oldest`, `series`, `last_event`, `active_people`, `access_list`, `changes`, `unrevised`, `revised`, `formula`.
Filters: `eq, ne, empty, notempty, lt, lte, gt, gte` (events: the first four); `anyOf` keeps what matches any of its filters. `since` is like `"7d"` or `"all"`; over records it comes with `sinceField`.
A formula reads other metrics (`metric.x`) and numeric values of objects (`records.structure.field`), cannot read itself, and is empty when anything it reads is empty or it divides by 0.

## screens

`stages: ["initialization"]` is setup, `["configuration"]` is live. `placement: "tab"` puts it in the team's tabs.
Components by `type`: `record_table`, `metric` (tiles and status), `event_log`, `connection`, `repeating_group` (editing `access.people` or a list), `list_import`, `agent_settings`, `access_table`, `dashboard_preview`, `heading`, and object keys.

An object key fills one key of an object structure and is written as only what it changes:
```json
{"key": "minutes", "of": {"dataStructure": "time_saved", "field": "assign_minutes"}, "label": "Minutes per assignment"}
```
A nested key is written with a dot (`rates.triage`). Objects are not read by tables, row counts or panels yet.

A connection component: `{"key": "mailbox", "type": "connection", "label": "Support mailbox", "config": {"connectorId": "inbox", "labels": {...}}}`. Every connector an agent uses needs one.
Only one `access_table` per dashboard; only one table per screen shows its count in the navigation.

## seed

`dashboard_set_seed data_structure=<id> records=[...]` (list) or `values={...}` (object). Checked against the field types. For tests and demos.

## `draft` data structures

`draft: true` on a data structure means its edits wait for Apply and the list is not sent to people who open the dashboard.
Use it only for large lists that an agent or an expression reads (an investor list, approved payees). A list that a choice
offers (an action input's `kind: dataStructure` options, or another record's field) must not be a draft: the choice is empty for
everyone but the person setting it up. A table people fill in on a setup screen is saved at once without `draft`.

## Settings after go live: one tab screen per kind

The owner's page draws the settings of a live dashboard as tabs, and only for these kinds, one kind per screen (the first kind a screen holds wins, so a screen that mixes kinds shows only that one):

- `people`: a screen with one `repeating_group` whose `config.dataSource` is `access.people`.
- `agents`: a screen with the `agent_settings` components (one per agent), and an object key such as minutes saved.
- `connections`: a screen with `connection` components.

Each is `stages: ["configuration"]`, `placement: "tab"` and `access: ["member"]` (the owner is a member, not on the people list; `global` would hide the tab from the owner). Do not put them all in one screen. A table of clients or funds typed on a setup screen cannot be edited from a tab afterwards; give officers `add` and `remove` actions for it if it must change.

Figures and the data log are tab screens too (`placement: "tab"`), or side screens with `access` of `["global", "member"]`, so that the owner sees them as well as the team.

A yes/no `paused` setting needs `defaultValue: "no"`, otherwise a new instance starts with its agent paused and nothing wakes it.
