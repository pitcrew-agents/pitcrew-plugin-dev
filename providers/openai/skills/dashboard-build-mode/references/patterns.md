# Patterns

## A ticket board with an agent (the usual shape)

1. `identity`: title. `access_people`: Leads (`global`) and Juniors (`assigned`).
2. `connectors`: one gmail mailbox. `events`: `email_received`, `ticket_assigned`, `reply_requested`.
3. `dataStructures`: `tickets` (a list stored as records, `store.access.fields: ["owner"]`, groups `unassigned`, `assigned`, `closed`, `open`), plus the small lists it picks from (`funds`, `categories`).
4. `agents`: first create the platform agent that does the triage (see "Create the agents first" in this skill's main instructions) and put its name in `agent`; `triage` listens to `email_received` from the mailbox, may write `tickets`, has a `paused` setting.
5. `actions`: `assign` (access `global`, `member`, `agent:triage`; emits `ticket_assigned`), `close`, `create_draft` (emits `reply_requested`), and an `onFailure` action for the agent (access `agent:triage`).
6. `panels`: `ticket`, with details, the thread, the reply, a reassign group, footer buttons.
7. `metrics`: open (count of the `open` group per owner), reply time (median), oldest unassigned, emails in (series), and how often the agent's assignments held (`changes`, `unrevised`, `revised`).
8. `screens`: setup (people, the mailbox connection, the agent's settings, the access table, a preview) then live (one table per group, funds, status, data log).

Order the questions to the user the same way: people, records, actions, numbers, then agent.

## Settings read by a formula (an object structure)

A dashboard that reports hours saved needs a number only the person running it knows:

1. `dataStructures`: `{"id": "time_saved", "shape": "object", "fields": [{"key": "assign_minutes", "type": "integer", "label": "Minutes saved per assignment", "config": {}}]}`.
2. `metrics`: a count of assignments, then `{"id": "hours_saved", "type": "formula", "formula": "metric.assigned * records.time_saved.assign_minutes / 60"}`.
3. `screens`: a setup screen with the object key `{"key": "minutes", "of": {"dataStructure": "time_saved", "field": "assign_minutes"}, "label": "Minutes per assignment"}`, and a live screen with a `metric` tile for `hours_saved`.
4. `dashboard_set_seed` with `values={"assign_minutes": 5}` for a demo.

Object values wait for Go live when every screen that shows them is only for setup.

## Simple record tables (no agent, no mailbox)

One or two lists with fields, one action per change (`add`, `update`, `remove` effects), a `record_table` per list on a live screen, one count metric each, a setup screen with the people table. Leave out `agents`, `connectors`, panels with variants.

## A complete small dashboard (built and validated with these tools)

A support desk: leads and agents, tickets with an owner, assign and close, a panel, two figures, a setup screen and a live screen, and two sample tickets. Seven calls after the session.

1. `dashboard_set_foundations`: `identity {"title": "Support desk"}`, `access_people` (shape in the `dashboard_sections` reference), `events [{"id": "ticket_assigned"}]`.
2. `dashboard_write_data_structures`: `tickets` as in the `dashboard_sections` reference plus an `owner_note` long_text field.
3. `dashboard_write_actions`: `assign` (inputs: note; `enabledWhen draft.owner != null`; effect `set` owner and owner_note; `emits ticket_assigned`; access `global`, `member`) and `close` (effect `set closed_at` to `{"expr": "now()"}`; access `global`, `assigned`).
4. `dashboard_write_panels`: `ticket`, as in the `dashboard_sections` reference.
5. `dashboard_write_metrics`: `open` (count of group `open`, `sliceBy ["owner"]`) and `assigned` (count of event `ticket_assigned`, `since "30d"`).
6. `dashboard_write_screens`:
   - `setup`, `stages ["initialization"]`: a `repeating_group` over `access.people` (`config.dataSource: "access.people"`, fields name, email, level).
   - `tickets`, `stages ["configuration"]`: a `metric` tile (`config {"metric": "open", "display": "tile"}`) and a `record_table` over group `open` with `display.rowAction: "ticket"`.
7. `dashboard_set_seed`: two tickets (an owner is written as `{"value": "<email>"}`).

Then `dashboard_validate` (valid), `dashboard_outline`, and offer to publish.
