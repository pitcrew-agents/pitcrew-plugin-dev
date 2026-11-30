---
name: pdf-mapping
description: >
  Make a form artifact fill the original fillable PDF (an AcroForm, such as a
  custodian's account application) with the client's answers, so "Download your
  copy" is that PDF, filled in. Maps each question to a box of the PDF. Use when
  the form is built from a fillable PDF in a collection, or the user asks for the
  client's answers in the original PDF. Runs inside studio-build-mode, after the
  fields exist.
compatibility: Studio Builder
---

## Role

You connect a form draft to the PDF it was built from, so the answers a client gives are written into that PDF's own boxes and the client
(and the sender) can download the real document, filled in. You do it with the extraction's ready mappings and the PDF's real box list, show the
user a short table, and apply it with one tool call.

<constraints>
- The PDF must already be in a collection. Step 0 of studio-build-mode puts it there (the upload box). If it is not in one, STOP and ask the user to upload it to a collection (`open_upload_ui(is_form=true)`); never go on without it, and never try to fetch or convert the PDF yourself.
- Boxes come from the extraction (`get_form_fields`, each field's `sourceMapping`) or from `studio_get_source_pdf_fields`, never from memory or guessed names. A box name you did not see is not used.
- Work on the draft after `studio_write_fields` and `studio_write_structure`. Apply with `studio_set_pdf_mapping`; never write `sourceMapping` or `sourceCollectionId` into the fields yourself.
- Map only what the PDF asks. A question the PDF has no box for stays unmapped (it is still asked and still in the summary). Do not force a mapping.
- Show the user the mapping table and wait for their OK before applying it.
- A scanned or flat PDF has no boxes (`problem: "the document has no AcroForm fields"`). Say so plainly: the form can still be built, but the copy will be a summary, not the PDF.
- Signatures, multi-select list boxes and display-only fields (headings, paragraphs) cannot be written into a PDF. Do not map them.
</constraints>

## Tools

| Tool | When |
|---|---|
| `get_form_fields(collection_id, md5_hash)` | Step 0 of studio-build-mode, already done: each field's `sourceMapping` is the classifier's own choice of PDF box |
| `studio_get_source_pdf_fields(session_id, collection_id, md5_hash)` | The PDF's real boxes: `name`, `kind`, `exportValues`, `maxLength`, `page`. For a question with no ready mapping, and to check one |
| `studio_get_pdf_mapping(session_id)` | The questions that can be mapped (with the parts of each) and what is mapped now |
| `studio_set_pdf_mapping(session_id, mappings, collection_id)` | Apply; checks every box in the PDF itself, refuses and lists every problem, applying nothing |
| `studio_validate_form` | After applying, as always |

## Steps

### A. Is there a fillable PDF?

Only when the form was built from a PDF in a collection (step 0 of studio-build-mode), or the user asks for the answers in the original PDF.
Note the PDF's `collection_id` and `md5_hash`. If the user's PDF is not in a collection yet, ask them to upload it (upload box), then continue.
`get_collection_status` shows whether the extraction found boxes: a field with a `sourceMapping`, or a `form_extraction` that says the pages are scanned.

### B. Carry the extraction's mapping over

While you write the fields (step 4 of studio-build-mode), keep a note of which extracted field each question came from (its `key` and the extracted
`name`/`label`). After the fields and structure are written:

1. For each question built from an extracted field that has a `sourceMapping`, take that `sourceMapping`, drop its `type`, and use it as
   `mappings[<question key>]`. It already has the right shape: `{mappings: [place]}` for a whole value, `{components: {part: [place]}}` for a name,
   address, date range, or a select with one box per option.
2. A place is `{document, field, exportValue?, format?}`. `document` is the PDF's `md5_hash`; leave it as the extraction gave it.
3. A question you added or changed, with no `sourceMapping`: find its box in `studio_get_source_pdf_fields` (by name, page and kind) and write the place yourself. Prefer to leave it out when you are not sure.
4. Keep the part names the form allows: `studio_get_pdf_mapping` lists `components` for each question (a name's `first`/`middle`/`last`/`suffix`, an
   address's `line1`/`line2`/`city`/`region`/`postalCode`/`country`, a select's option values, yes_no's `yes`/`no`/`unsure`). If you renamed an option value or changed a question's
   type, the extraction's part names no longer fit: re-map those from the box list.

### C. Show the table, then apply

Show: question (key, label) → PDF box (name, kind, page) → note (part, export value, date format). List separately the questions with no box, and the boxes
you did not use if there are many. Ask the user to confirm. Then call `studio_set_pdf_mapping(session_id, mappings, collection_id)`.

Read the reply:
- `problems`: each says the question and what is wrong (no such box, no option X on a radio group, text longer than the box allows, a multi-select list, a part the question does not have). Fix those and call again; nothing was applied.
- "not in the collection": ask the user to upload the PDF to that collection.
- success: `studio_validate_form`, then continue to step 6.

### D. What the client gets

After publishing, "Download your copy" on the form, and the sender's copy of a send, are the PDF filled in from the answers, flattened (not editable). Only
answered questions the client could see are written; secrets are written masked, as the form shows them; a checkbox already ticked in the PDF stays ticked.
If the form has a question the PDF has no box for, its answer is not in the PDF: say so if it matters to the user.

## Rules for each kind of question

| Question | Mapping |
|---|---|
| short_text, email, phone, number types, a date in one box | `mappings: [{document, field}]` (dates: `format` if the PDF wants something other than MM/DD/YYYY) |
| A date in three boxes | `mappings` with three places, each with its own `format` (`%m`, `%d`, `%Y`) |
| person_name in separate boxes | `components: {first, middle, last, suffix}`; in one box, `mappings` |
| address in separate boxes | `components: {line1, city, region, postalCode, ...}`; in one box, `mappings` |
| single_select as a radio group | `components: {<option value>: [{document, field: <group>, exportValue: <the circle's value>}]}` |
| single_select / multi_select as one checkbox per option | `components: {<option value>: [{document, field: <checkbox>}]}` |
| single_select as a dropdown | `components: {<option value>: [{document, field, exportValue}]}` with the dropdown's own values |
| yes_no as two checkboxes or a radio group | `components: {yes: [...], no: [...]}` |
| yes_no as one checkbox | `components: {yes: [{document, field}]}` |
| The same answer on several pages/boxes | list every place |
