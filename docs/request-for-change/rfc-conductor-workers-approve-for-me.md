---
title: A conductor's workers follow its Approve for me
status: draft
author: bryce-carey
created: 2026-12-29
last-audited: 2026-12-29
audited-at: c6c4725b7b
doc-pr:
implementation-prs: []
tracking-issues: [62431]
supersedes: []
superseded-by: []
---

# RFC: A conductor's workers follow its Approve for me

- Status: `draft`. Nothing built; it changes no code. Answers
  [#62431](https://github.com/kirodotdev/KiroCrew/issues/62431). Acceptance and a
  security review are requested from a maintainer. Measured at `c6c4725b7b`.
- Moves a trust boundary: today only a turn the owner sent may use Approve for
  me. This adds one more sender, the chat's verified creator, so it goes RFC-first
  as CONTRIBUTING.md asks.

## Summary

A worker that a conductor creates while the conductor holds Approve for me starts
with Approve for me on. It follows later changes to the conductor's mode, as
inherited Trust and Reads already do. A turn the conductor sends to that worker
with `session_send` keeps Approve for me on, when the conductor's own turn
passed `turn_is_owners`. That is a new pass path in `owner_allows` (D3), and it
widens who can keep the mode on: today only the owner's own turn in that chat
can. Every check `owner_allows` makes today still runs.

## Motivation

### Current state

- `inherit_posture` (`src/kiro_crew/dashboard/approval_inheritance.py`) copies the
  creator's `_trust` and `_trust_reads` to a new worker. Approve for me is not a
  slot flag. It is a session key in `approve_for_me_keys`
  (`src/kiro_crew/dashboard/approve_for_me.py`), and nothing adds a worker's key
  there.
- `_apply_inherited_postures` (`src/kiro_crew/dashboard/chat_api/slot_approval.py`)
  walks `plan_descendant_postures` when a person changes a chat's mode. The plan
  only knows the postures `trust`, `trust_reads` and `normal`.
- `owner_allows` (`approve_for_me.py`) turns Approve for me off while a slot on
  the session runs a turn that `deny_override.turn_is_owners` rejects. A turn the
  conductor sends is not the owner's (`_turn_owner_sent` is False), so it fails.
- Trust is judged by a wider test, `deny_override.turn_follows_chat_mode`. It
  passes a turn whose opener follows the chat's mode (`_turn_mode_opener`), which
  covers a conductor's `session_send`.

### Problems

1. A user who works through a conductor must pick Trust or Reads to avoid a card
   on every worker call. Approve for me on the conductor alone does little,
   because the conductor hands most work to workers.
2. Turning Approve for me on in a worker's own picker does not help either. The
   first turn the conductor sends fails `turn_is_owners`, and the mode goes off
   for that turn.
3. So the user who wants the narrower mode is pushed to the wider one.

## Goals

- A conductor's Approve for me reaches the workers it creates, and their turns
  that it sends.
- The worker never holds more than the conductor holds.
- Every check `owner_allows` makes today still applies to the worker.

## Non-goals

- Any change to how the engine judges a call, or to the deny floor, the
  `approval_modes` policy, governance profiles, card turns or channel chats.
- Cron deliveries, loop wakes, sub-agent completions or app messages keeping
  Approve for me on, in the conductor or through it. Only a conductor turn that
  passes `turn_is_owners` may hand it on: the owner's, or in a session an
  admitted Shared Crew teammate's
  (`docs/decisions/2026-12-22-shared-crew-teammates-get-the-owners-permission-settings.md`).
- Bot workers (`kirocrew-mate-worker`). Their mode comes from the Bot's Profile
  (`crewmate_approval`), as today.

## Design

### D1. Inherit at birth

In `inherit_posture`, add the child's session key to `approve_for_me_keys` when
all of these hold:

- the creator's session key is in `approve_for_me_keys`;
- the creator passes the static checks of `owner_allows` (D3, item 4);
- the creator's turn that called `session_create` passes `turn_is_owners`, as
  D3 item 5 asks of a send;
- the child gets no Trust or Reads from the creator. Record it as inherited, beside
`_posture_inherited`, so D2 can tell it from a person's own pick.

The worker's process then opens with the engine check on (`checksAutoApprovals`
at `initialize`), as a session a person turned it on for does.

### D2. Follow later changes

Teach `plan_descendant_postures` a fourth carried posture, `approve_for_me`,
ranked between `trust_reads` and `trust`: `normal < trust_reads < approve_for_me
< trust`. This matches `chat_trust_restart._WIDTH`. Approve for me lets the
engine approve writes, which Reads never does, so a move from Reads to Approve
for me is a raise. It then takes the walk's raise checks (a verified edge, a
worker alone on its session), not the looser lowering path.

Approve for me is a session key, not a slot flag, so the walk needs the key set.
`plan_descendant_postures` stays pure and takes it as an argument:

- `carried_posture` and `held_posture` return `approve_for_me` when the slot
  holds no Trust or Reads and its session key is in the set;
- `_apply_inherited_postures` writes a change by adding or removing the child's
  session key, and clears `_trust` and `_trust_reads` for it, as it writes Trust
  today.

Inheriting workers then follow the conductor's picks with the walk's existing
rules:

- a worker whose own mode a person set keeps it;
- a raise needs a gateway-authored creation edge (`_verified_child`) on every
  step, and a worker alone on its session;
- a lowering follows any recorded edge.

`api_chat_slot_approve_for_me` (`chat_api/slot_effort.py`) calls the walk when the
conductor's pick changes.

The engine reads the switch only when its process starts (`checksAutoApprovals`
at `initialize`), and `_restart_for_approve_for_me` refuses a busy session. So:

- **A raise to a busy worker waits.** The walk does not add the worker's key
  yet. It records a pending raise, in memory. When the worker's turn ends, the
  pending raise runs the walk's checks again against the conductor's mode and
  lineage at that moment; if they still pass, it adds the key and restarts the
  idle session. The worker never shows Approve for me before that restart.
- **A lowering is at once.** The key leaves the set, so `owner_allows` is false
  for the next call, as when a person turns the mode off today. A pending raise
  for that worker is dropped.

### D3. Keep it on for the creator's turns

In `owner_allows`, a running turn passes when `turn_is_owners(slot)` holds, as
today, or when all of these hold:

1. the turn runs a `session_send` whose live sender key
   (`slot_queue_repository.LIVE_SENDER_KEY`) names the slot's creator, and a
   gateway-authored record says that slot created it
   (`approval_inheritance._verified_child`);
2. the creator is live, the owner's (`deny_override.slot_is_owners`), not a
   Bot's (`background_tasks.is_bot_slot`), and holds no remote-dispatch Trust;
3. no channel text and no foreign steer entered the turn
   (`_turn_channel_origin`, `_turn_channel_narrowed`, `_turn_foreign_steered`);
4. the creator's own session still has Approve for me on and still passes the
   static checks of `owner_allows` (policy, governance profile, no Trust, Reads
   or YOLO, no card turn);
5. the creator's turn that made the send passed `turn_is_owners`, and every
   teammate whose words that turn ran is still admitted
   (`deny_override.contributors_admitted`), asked again at each call.

Item 5 is what keeps cron deliveries, loop wakes and sub-agent completions out:
a conductor turn they opened fails `turn_is_owners`, and `note_turn_opener` does
not mark the wake for a background turn, so a wake-mark check would let it
through. It also lets an admitted teammate's send through, as the 2026-12-22
decision gives teammates the owner's turn rights in a session. So D3 does not
reuse `background_tasks.creator_vouches` as a whole: its clean-wake-mark test
refuses a conductor a teammate wrote in.

The send would record whether its turn passed `turn_is_owners`, and the
teammates it ran, next to the live sender key, in memory only. The worker's turn
copies that onto the slot as `_turn_creator_sent`, set and cleared beside
`_turn_owner_sent`, so `owner_allows` can read it.

### D4. Keep it over a restart

An exit the user did not choose keeps Approve for me
(`dashboard/chat_trust_restart.py`). The restore puts the conductor's key back,
but `_hand_to_workers` skips `approve_for_me` (it is in `_QUIET_MODES`), so an
inheriting worker would not follow it.

- `_hand_to_workers` hands a kept `approve_for_me` to the conductor's inheriting
  workers through D2's walk, as it does for Trust.
- A worker's own kept entry stays marked inherited, so it does not become the
  worker's own pick and still follows the conductor.

### Docs

Update the "KAS approve-for-me" paragraph of
`docs/system-specs/modules/security.md` in the same PR as the code.

## Migration plan

One code PR, after this document is accepted. It is blocked on open questions
1 and 2, which decide what D3 passes.

- Exit criteria:
  - A worker created by a conductor with Approve for me on reports
    `approve_for_me: true` in its selection capabilities.
  - A call the engine approves, in a turn the conductor sent, runs with no card
    and writes an SEL row with `reason=approve_for_me`.
  - Each of these still shows a card in the worker: a cron delivery, a channel
    steer, a card turn, a governance profile bound to the worker's agent, and a
    worker whose own mode a person set to Normal.
  - Turning the conductor to Normal turns its inheriting workers off at once.
  - Picking Approve for me on a conductor while a worker is mid-turn leaves the
    worker off until that turn ends, then turns it on after an idle restart.
  - A conductor moving from Reads to Approve for me does not raise a worker
    whose creation edge is not gateway-authored.
  - A send from an admitted teammate's conductor turn, in a session, keeps the
    mode on in the worker; the same send after the teammate loses access does
    not.
  - After an exit the user did not choose, the conductor and its inheriting
    worker both come back on Approve for me, and the worker still follows the
    conductor's next pick.

## Backward compatibility

No change for a user who does not use Approve for me on a conductor. A worker
made today keeps its mode.

D4 may need the kept-mode record (`kept_grants.CHATS_RECORD`) to carry the
inherited mark. If so, the code PR adds an optional field. A record written
before it has no mark and reads as the worker's own pick, which is what it is
today.

## Security considerations

- **New sender.** D3 lets an agent's turn, the conductor's, keep the mode on.
  Today only a person's turn can. The conductor's words come from a model, so a
  prompt injection the conductor reads can now reach a worker's tool calls through
  Approve for me. That is the same reach Trust gives a conductor's worker today,
  with more checks in front of it: the engine still judges each call, and the
  deny floor and `hooks.confirm_tools` still run first.
- **No new grant.** A worker gets Approve for me only from a conductor a person
  set to it, and only while that conductor keeps it. Lowering always follows.
- **Forged lineage.** Raises use `_verified_child`, so a `created_by` line edited
  in a transcript cannot raise a worker.
- **Who is behind the send.** D3 rejects a Bot's slot and a creator holding
  remote-dispatch Trust. It passes only a send from a conductor turn that passed
  `turn_is_owners`: the owner's, or an admitted teammate's in a session, whose
  admission is asked again at each worker call. A cron delivery, a loop wake, a
  sub-agent completion or an app message that opened the conductor's turn never
  hands the mode on.
- **Audit.** Each approval keeps its SEL row. The inherited walk logs
  `mode_change:inherited` as it does for Trust.

## Alternatives considered

- **Use `turn_follows_chat_mode`, as Trust does.** Simpler, but it also passes
  cron deliveries, loop wakes and sub-agent completions while the Shared Crew
  preview is off. That is wider than the issue asks.
- **Inherit at birth only (D1 without D3).** It does nothing: the conductor's first
  `session_send` fails `turn_is_owners` and the mode goes off.
- **Keep the workaround.** Trust or Reads on the conductor. It works, but it is the
  wider mode the user wants to leave.

## Open questions

1. Should D3 also pass a worker's own background turns (a job's wake, a sub-agent
   completion) when the turn that started them passed D3? This draft says no.
2. D3.5 drops sends from a conductor turn that a cron delivery or loop wake
   opened. Should a later rule let some of those through, for a conductor that
   runs on a schedule? This draft says no, as the Non-goals do.
3. Should the worker's picker say that its Approve for me came from the
   conductor?
