# SB Watch Card

Timeout rules on a dashboard: **an entity, in a state, for too long → notify, then run
any actions.** Built on [SB Watch](https://github.com/snadboy/sb-watch).

Each row is one SB Watch rule watching one entity for one state: a live *state for /
action in* countdown, **Edit** (entity, state, timeout, actions), **Duplicate** (the same dialog on a copy; nothing is created until you save it, and a copy of a timeout rule must watch another entity or state), **Pause** (keep
tracking, take no action) and delete. **Add** opens a dialog: pick the entity first,
then the state to watch — offered from that entity's own vocabulary (Open/Closed for a
cover, Locked/Unlocked for a lock, On/Off for a light) — then the timeout, whether to notify the phone first (per rule), the
actions, and optionally **when the rule is in effect**: a daily time window (may
cross midnight, 18:00 → 06:00) and/or a set of weekdays, ANDed — outside them the
rule sees nothing, in Home Assistant's own action editor, exactly like an automation or an SB
Scheduler step. Any domain works.

```yaml
type: custom:sb-watch-card
title: Timeouts
notify_service: notify.mobile_app_pixel   # empty = run the actions at the timeout with no notice
warn_ahead: 5m                            # notify this long before the actions run (capped at half the timeout)
notify_url: /dashboard-monitor/0          # where a tap on the push goes; empty = the entity's more-info
domains: []                               # what the picker offers; empty = every entity
```

The card stores nothing: creating, editing and deleting go through SB Watch's config and
options flows (admin login required). A rule made here has the usual device page with
Active, Count and Paused entities, and every action it runs is written to the Logbook.

**A rule with a problem** (an action that needs a code it does not have, a last action that
failed, an unreadable condition, a missing entity) says so in red on its row and is listed first;
the rest follow by name. The header counts them.

**Codes** (SB Watch ≥ 0.14): an action on a lock or alarm panel that asks for a code gets its
own **Code** box under the actions. It says when the code is missing or the wrong length, or
that the entity's default code will be used. The code is kept as text, so a leading 0 survives.


## Every rule, with the full editor — `rules: all`

```yaml
type: custom:sb-watch-card
title: SB Watch rules
rules: all                 # default: timeouts (the quick entity + timeout dialog)
```

Lists **every** SB Watch rule — timeout rules keep their countdown row, the others
show `N active · <triggers>` — and Add / Edit open the rule editor:

- **Which entities** — *A filter* (a named SB Filter, with **New filter…** and
  **Edit filter…** opening SB Filter's own dialog) or *These entities*.
- **When do they trigger** — one list of rows, each `State | Range | Rate`, a
  value and its own duration (`off` for `2 hours`, `15-50` for `10 minutes`,
  `>0.5` per `hour` over `5 minutes`). Any one row triggers the rule. A state
  row offers the values the selection is in right now.
- Live pills: how many entities the selection holds, how many match a trigger now.
- **Actions**, **When the rule is in effect** and **Advanced** are collapsed
  sections with the same controls as before; a rule's action block is left
  exactly as it is unless you change it there.

Needs sb_watch ≥ 0.13.0 and sb_filter ≥ 0.7.0 (named filters).
