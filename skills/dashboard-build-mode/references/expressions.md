# Expressions

An expression is an object, `{"expr": "..."}`. A plain string is always a literal: `"owner": "rohit"` is the text rohit, `"owner": {"expr": "draft.owner"}` reads a value.
Try one first with `dashboard_check_expression` (syntax and functions). Names are checked when the expression sits inside an element, so a write still reports a wrong name.

## Names

| Name | Reads | Where |
|---|---|---|
| `record.owner` | a field of the record in view, as stored | conditions, values of actions, panels, tables |
| `draft.reply.body` | the record's values while they are being edited | panels |
| `records.funds` | every record of a list | any expression |
| `records.time_saved.rates.triage` | a value of an object (a path through its groups) | expressions and formulas |
| `settings.drafter.reply_mode.value` | a shared agent setting, as applied | conditions |
| `user` with `personId`, `name`, `email`, `role` or `kind` (as in `user.personId`) | the signed-in person | expressions |
| `view`, `action`, `org` | filters and selection; what was typed into an action; the organization | expressions |
| `metric.cleared` | another figure | formulas only |

Placeholders in text (`{{record.owner}}`) use: `record, draft, user, org, screen, action, dataStructure, template, row, item`. Anything else is refused.
Inside `count()`, `filter()`, `find()` and the like, a bare name is a field of the record being tested: `find(records.funds, id == draft.fund.value)`.

## Functions

`today()`, `now()`, `first(list)`, `len(x)`, `lower(x)`, `trim(x)`, `contains(a, b)`, `join(list, sep)`, `slug(x)`, `new_id(prefix)`, `coalesce(a, b, ...)`, `date_label(x)`,
`text_change(before, after)` (how much of a text was changed, 0 to 100, for measuring how much a person edited a draft).
Over a list: `count(list, test)`, `filter`, `find`, `any`, `all`, `distinct`, `sort_by`.

## Mistakes

- A single-select value is an object: compare its `value` (as in `draft.fund.value`), not the field itself, when the field is a select. Check how the existing expressions read the field before guessing.
- `null`, not `None` or `""`, for empty. Test emptiness with `== null`.
- Text literals inside an expression use single quotes: `record.preparing_reply != 'yes'`.
- A formula is arithmetic only: numbers, `+ - * /`, brackets and a sign, with `metric.<id>` and `records.<structure>.<field>`. Nothing else.
- Keep expressions short. A long one is usually a group (on the data structure) or an action's `enabledWhen` waiting to be split.

## Numbers in records are stored as text

A number a person types is kept as text in the record (`"1234"`), and a shared setting reads as text too (`"10000"`).
Comparing two of them with `>` or `<` compares the text, so `"1234" > "10000"` is true. Values an action input holds
(`action.dollars`) are numbers, and so are values an agent passes. When both sides are record fields or settings, compare
the length first:
`len(A) > len(B) or (len(A) == len(B) and A > B)`. Test the expression with a longer and a shorter number before relying on it.
