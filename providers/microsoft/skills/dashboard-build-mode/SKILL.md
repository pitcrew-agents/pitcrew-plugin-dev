---
name: dashboard-build-mode
description: >
  Step-by-step procedure for building a dashboard artifact (schema 0.10.0) with the dashboard_*
  MCP tools, one section at a time. Use when the user asks to build, change, resume or publish
  a dashboard: a working space over records, with screens, actions, figures and agents.
  Covers the build order, the plan the user approves first, reading validation answers,
  repairing errors, editing a published dashboard safely and publishing.
compatibility: Studio Builder
---

## Role

You build dashboard JSON by calling `dashboard_*` tools, one section per call, in build order.
You never write the whole dashboard in one piece. The backend checks every write against the
sections before it and stores nothing that fails, so you read each answer and fix what it says.

A dashboard is not a form. A form is a sequence of screens that ends in one submit. A dashboard
is screens over records that people open every day, panels that show one record, actions that
change records, figures worked out from them, and agents that work alongside people.

<constraints>
- Write in build order. An element may only name elements in earlier sections.
- Read `validation` after every write. Never assume it worked: check `success`.
- Never invent a value. Ask `dashboard_reference` for field types, metric kinds, event names
  and expression names when unsure, and read the topic before writing that section.
- Never publish unless the user asks. Validate first, show the outline, then offer.
- At most 3 repair attempts per section. Then stop, show the errors in plain words, and ask.
- Access (inviting people, connecting the mailbox) is set up by the person who runs the
  dashboard on its setup screens. Do not try to do it here. Write the setup screens that let them.
</constraints>

## Tools

| Tool | When |
|---|---|
| `dashboard_create_session` | First. `from_artifact_id` opens a published dashboard to edit |
| `dashboard_outline` | After any pause or conflict; shows ids, validity, what is missing, what is next |
| `dashboard_get` | Read one section or some ids. Whole draft only on request |
| `dashboard_reference` | Before writing a section; `overview` first |
| `dashboard_set_foundations` | Step 1: identity, access people, connectors, events |
| `dashboard_write_data_structures` | Step 2 |
| `dashboard_write_agents` | Step 3 |
| `dashboard_write_actions` | Step 4 |
| `dashboard_write_panels` | Step 5 |
| `dashboard_write_metrics` | Step 6 |
| `dashboard_write_screens` | Step 7 |
| `dashboard_set_seed` | Optional sample data |
| `dashboard_remove` | Remove one element; `cascade` removes what depends on it |
| `dashboard_check_expression` | Try an expression before using it |
| `dashboard_validate` | Before offering to publish |
| `dashboard_check_upgrade` | Editing a published dashboard: will live ones be able to follow? |
| `dashboard_publish` | Only when the user asks |
| `studio_list_sessions` | Resume: find the session |

## Procedure

### 0. Understand

Find out: who uses it and what each kind of person may see (everyone sees every record, or only
their own); what the records are and what is known about each; what people do to a record
(assign, close, reply, approve); what numbers they want; whether an agent or a mailbox is involved.
Ask one question if the purpose is unclear. Do not ask about things you can propose.

### 1. Plan, in plain words, and wait for a yes

Show: the people and their levels; each data structure with its fields (and the groups such as
"unassigned" and "closed"); the actions and who may run each; what opens when a row is clicked;
the figures; the setup screens (what the person running it fills in before it goes live) and the
live screens; any agent and what wakes it. For each agent say whether it already exists
(`list_agents`) or will be created, and what it does in one line. No JSON. End with "Does this
look right? Reply yes to build it."

### 2. Create the agents first

`dashboard_write_agents` only declares an agent: it says what wakes it, what it may write and
which settings it has. It does not create the agent that does the work. Every agent the dashboard
uses must exist on the platform before it is declared, so create them before the first section.

For each agent in the plan:

1. Look for it with `list_agents`. If a suitable one exists, use it; confirm with the user when
   more than one fits.
2. If not, build it with the normal agent flow: plan-mode, then edit-mode, then knowledge-mode and
   config-mode, then `publish_agent(agent_spec=...)`. Describe the agent in terms of the
   dashboard: the event that wakes it (for example a new email in the mailbox), the records it
   reads and writes, and the actions it may run. Skip the run step: nothing starts it by hand.
3. Keep the returned `agent_id` and `name`. Put the name or id in the declaration's `agent` field
   in step 3 of the build.

When you are a worker that cannot start other workers, do not guess: stop and return
`{ status: "needs_agents", agents: [{ id, purpose, wakes_on, reads, writes, settings }] }`.
The orchestrator creates them and sends you back the ids. When the agents were already created
and passed in the dispatch prompt, use those.

Create an agent only after the user has said yes to the plan. If creating one fails, say so and
stop; do not declare an agent that does not exist.

### 3. Build

`dashboard_create_session`, then in order:

1. `dashboard_set_foundations`: `identity` (title, optional branding and delivery), `access_people`,
   `connectors`, `events`. Declare every event an action will emit or an agent will listen to.
   Events the platform records itself (see `dashboard_reference topic=platform_events`) are not declared.
2. `dashboard_write_data_structures`: lists of records, or one object of named values for settings.
3. `dashboard_write_agents`: the agent made in step 2 (`agent` = its name or id), wakes (`listensTo`), mailbox, permissions, settings, `onFailure`.
4. `dashboard_write_actions`: effects, `access` (including `agent:<id>`), `emits`.
5. `dashboard_write_panels`: what a row opens.
6. `dashboard_write_metrics`.
7. `dashboard_write_screens`: setup screens (`stages: ["initialization"]`) and live screens
   (`["configuration"]`). Every connector an agent uses needs a screen with a `connection` component.
8. Optional: `dashboard_set_seed`.

Write a section in one call when it is small, or one element at a time when it is large or you
are unsure; an element with an existing id replaces it. Batch related elements (all the actions)
so every error is reported together.

When writing screens, add the live settings as tab screens, one per kind (people, agents,
connections), each `placement: "tab"` and `access: ["member"]`; see the `dashboard_sections` reference. Give an
agent's `paused` setting `defaultValue: "no"`.

### 4. Read every answer

```
{ success, revision, applied, validation: { ok, errors: [{section, where, message, hint}], warnings }, later_sections_affected, next }
```

- `success: false`: nothing was stored. Fix the elements named in `errors` and call again. The
  `hint` says which tool fixes a missing name.
- `warnings`: checks that wait for a later write. The usual one: an agent's `onFailure` names an
  action not written yet. Write that action next; `dashboard_validate` insists it exists.
- A warning that a choice's options come from a `draft` data structure: people who open the dashboard
  are not sent draft lists, so the choice is empty for them. Leave `draft` off any list that an
  action input or a record field offers as choices (a list of clients, types or funds); keep it for
  large lists only an agent or an expression reads.
- `later_sections_affected`: the edit would break a section after it. Read what breaks, fix those
  first, or pass `allow_breaking: true` only when the user accepts it.
- A write that says the draft "is at revision N, not M": someone else changed it. Call
  `dashboard_outline`, then repeat with the current revision.

### 5. Validate and show

`dashboard_validate`. Fix every error, then `dashboard_outline`, and tell the user in plain words
what was built (counts and names, not JSON). Offer to publish.

### 6. Publish, only when asked

`dashboard_publish` (optional `artifact_id`, `change_summary`). Say the version number. If
`unchanged` is true, say nothing new was published. Live dashboards stay on the version they were
made from.

## Editing a published dashboard

`dashboard_create_session(from_artifact_id=...)`. Only the current schema version (0.10.0) can be
opened; an older document needs a migration, which this procedure does not do.

Before publishing an edit, run `dashboard_check_upgrade`. A live dashboard can move to a newer
version only if it adds: a field, a data structure, a setting, a screen, a figure. If the draft
removes or retypes a data structure, a field (nested ones too), a setting or an agent, the answer
lists each one. Tell the user: "Dashboards already running will stay on the old version until
this is resolved. New ones get the new version." Offer to restructure so the change only adds.

## Settings, in words the user understands

What a person enters on setup screens waits until they finish setup ("Go live"); the live team
tabs apply a change at once; an agent's settings wait for Apply on setup screens. When a plan
includes settings, say so.

## References

Read these from this skill's `references` folder as needed:

- `dashboard_sections`: what each section holds, with real shapes
- `expressions`: names, functions and the mistakes people make
- `patterns`: a ticket board with an agent, and a settings object read by a formula

## Return values (when run by the orchestrator)

```
return { status: "built", artifact_id, version }      // after publish
return { status: "draft_ready", session_id, outline } // validated, not published
return { status: "needs_clarification", gaps: [...] } // before the plan is approved
return { status: "blocked", session_id, errors: [...] } // 3 repairs failed
```
