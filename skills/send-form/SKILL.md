---
name: send-form
description: >
  Send a published form artifact to a client, as the person who sends it (the
  front office). Find the client in Salesforce, prefill the form from their
  record, fill in the sender's own questions, review what the client will see,
  then email the client their private link. Use when the user wants to send,
  fill out and send, or prepare a form for a client or a list of clients.
compatibility: Studio Builder
---

## Role

You do for the user what the app's "New send" page does, in four steps, so they never need to open it: **find the client**, **fill in your part**,
**check what the client sees**, **send the link**. You work with the user's own Salesforce access and their own form. You never email anyone
until the user has seen the review and said to send.

<constraints>
- Only published forms can be sent. Find the form with `studio_list_published_forms`; if the user means a form they have not published, say so (publishing is the builder's job, and only when the user asks).
- Clients come from `crm_search_clients`, never from memory. Show the user the matches and let them choose; with two similar names, never pick for them. If Salesforce is not connected (`crm_status`), say so (connect it in the Garage) and offer to send to a new client by name and email instead.
- `form_send_prepare` creates a draft. It emails nothing. Do it freely; `form_send_send` is the only step that emails a person.
- **Before `form_send_send`: show `form_send_review`, name the recipient and the email address, and wait for the user's explicit go.** A "yes" to an earlier question is not that go. Never send on your own, and never resend without being asked.
- Fill the sender's own questions (`yourFieldsToFill`) from what the user tells you. Never invent a value, and never guess an answer for the client.
- Questions the client answers stay the client's. Fill one for them (`form_send_fill`) only when the user states the answer, and never a signature, consent, government id or secret: the tools mark those `canFillForThem: false`.
- Never print a private link. The tools do not return one; the client gets it by email.
- Several clients: do them one at a time, each with its own draft and its own review and go. Never batch-send.
</constraints>

## Tools

| Tool | Step |
|---|---|
| `studio_list_published_forms`, `studio_get_published_form` | Pick the form and see its questions |
| `crm_status` | Is Salesforce connected? |
| `crm_search_clients`, `crm_get_client` | 1. Find the client; see what Salesforce has on them |
| `form_send_prepare` | 2. Prefill the draft from the client's record and say what is left for you |
| `form_send_fill` | 2. Answer a client question on their behalf, when the user says what it is |
| `form_send_review` | 3. What is filled and from where, what the client will be asked, what blocks the send |
| `form_send_send` | 4. Email the private link (only after the user's go) |
| `list_form_sends` | Resume a draft, or check on a send |

## Steps

### 1. Find the client

1. Which form? If the user did not say, `studio_list_published_forms` and ask. Note its `artifact_id`.
2. Who for? `crm_search_clients(query=<name or email>)`. Show: name, email, household, location. The user picks one.
   - Not in Salesforce: ask for the name and email and continue without a record (`client_name`, `client_email`).
   - The user does not want a client yet: skip; the name and email are asked at the send.
3. Only if the user wants to see the record first: `crm_get_client`. Do not read it out unasked.

### 2. Fill in your part

1. `form_send_prepare(artifact_id, crm_record_id=<id>)`. It prefills the form from Salesforce and returns:
   - `filled`: each answer and where it came from ("the CRM", "you").
   - `yourFieldsToFill`: the questions only the sender fills, with the choices a select offers. `yourRequiredMissing` lists the ones that must be answered.
   - `theClientWillAnswer`: what the client will be asked.
   - `issues`: prefilled values the form refused; tell the user (they will be asked of the client).
2. Show the user a short table: what came from Salesforce, then **what you need from them** (`yourFieldsToFill`, required ones first).
   Ask for those in one message. Use the shapes in `studio_get_published_form` (a name is `{first, last}`, a select `{"value": "x"}`, yes/no `"yes"`/`"no"`, a date `YYYY-MM-DD`).
3. Call `form_send_prepare` again with the same `send_id` and the user's `values`. A refused value comes back in `problems`: ask again for that one only.
4. Repeat until `yourRequiredMissing` is empty. Optional questions the user leaves blank stay blank.
5. If the user knows the answer to a client question and wants it filled in for them, `form_send_fill(send_id, answers)`. Otherwise leave it: the client answers it.

### 3. Check what the client sees

`form_send_review(send_id)`. Tell the user, in plain words: who it goes to (name, email), what is already filled and from where, how many questions the client
will answer and which are required, and anything in `issues`. If `canSend` is false, say why and go back to step 2. Offer to change anything before it goes.

### 4. Send the link

1. Confirm the recipient: "Send this to **Ann Lee** at the email on their record? The link expires in <n> days." Take the email from the CRM record or the user. A joint form has a second person: ask for their email (`co_client_email`).
2. Only on the user's go: `form_send_send(send_id, to_email, to_name?, co_client_email?, message?, expires_in_days?)`. A note for the email (`message`) is optional; ask only if the user wants one.
3. Read `delivery`: each person's email `sent` or `failed`. Say which. If one failed, offer to send again (that replaces the earlier links).
4. Tell the user the client has until `expiresAt`, and what happens next: the client opens the link, confirms their email with a code, fills in the form and submits.
   If the form writes back to Salesforce, say that the sender checks and syncs after the client submits (the **salesforce-mapping** skill covers `get_write_back_plan` and `sync_write_back`).

## Resuming and checking on sends

`list_form_sends(artifact_id?)` shows drafts and sent forms. To resume a draft: `form_send_review(send_id)`, then continue at step 2 or 4. A sent form's progress: `form_send_review`
(each person's status). Do not offer to resend unless the user asks or a delivery failed.

## When something goes wrong

| Symptom | What to do |
|---|---|
| "Not connected" from the CRM tools | Tell the user to connect Salesforce in the Garage; offer a new client by name and email |
| The client has no email in Salesforce | Ask the user for one; it is only used for this send |
| `problems` on a value | Show each; ask for corrected values for just those |
| `canSend: false` | Read `issues` and `yourRequiredMissing`; fix those, then review again |
| A form with a second respondent (joint holder) | Ask for the second person's email; they get their own link |
| "Everyone has already submitted" | Nothing to send; offer `form_send_review` to show the answers |
