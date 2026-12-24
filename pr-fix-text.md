## Summary

Hi! We moved to 4.3 yesterday, so I put it through a lot of simulations to see where it breaks. Short answer: it is solid. No crash, and no command touched a field it should not. Five small things came up, and they are fixed here, **one commit each**, so you can take only the ones you like.

### 1. A command undid what was changed on the controller

Every write sends the whole block, built on the copy we have on file. That copy is read at connect, after our own writes and every ten minutes.

> Turn the exhaust up from 50 to 80 % on the controller's own screen. Then switch it off and on from Home Assistant: it is back at 50 %.

The same happened with the mode and its schedule, and with a change made in the SF app less than a second before.

- When a live frame shows a new on/off, level or mode that is not what we have on file, the next command reads that block again before it builds on it. If the controller does not answer within 2 s, the command goes out as before.
- What the SF app writes through the cloud leg is taken over at once.
- While nothing changes there are no extra reads.

*Still open:* a change of **only the schedule** on the controller's screen is not in the live frames, so it can still be undone until the next 10-minute poll.

### 2. A light could stay dark while a plan runs

Brightness 50 % takes a light out of the plan. Switch it off, ask for 50 % again: "unchanged", and nothing was sent. That one is from my own PR #40, sorry! Picking *Manual* had the same gap.

### 3. PPFD: a maximum below the minimum gave full power

At most 30 % with a minimum of 40 % was sent as 100 %. When you set one of the two limits, the maximum now rises to the minimum only (40 %).

### 4. Smart Control's Low and High never reached the dehumidifier

The loop runs the device in Manual, where the gear is `mLevel`, but it wrote Low and High to `level`, the gear of the Humidity mode. So the dehumidifier always ran at the gear last set by hand.

**Could you try this one on a real dehumidifier?** I do not have one; it is tested against the simulated device only.

### 5. A dehumidifier on Low turned to High

Low is `0`, and that was taken for "not set" when the gear of the Humidity mode was changed.

*The last commit is the one-line habluetooth pin from #46, so that the Python 3.14 checks can run here too. The two pull requests merge without conflicts, in any order.*

## Type of change

- [x] Bug fix
- [x] CI / build

## Component

- [x] Integration (`custom_components/sf/`)

## How was this tested?

- **Commands:** about 3 million random commands on random configurations of every device type, checking that only the commanded fields change.
- **A virtual controller** that lives a random life: commands from Home Assistant, changes on its own screen and in the app, polls, reconnects. After every command its configuration is compared with what it should be. This is what found number 1.
- **Real Home Assistant 2026.12** with every entity of a panel, an AC5, an AC10 and an SE light, set to random values.
- **Broken frames:** 34,000 frames with missing, wrong or absurd values. A bad frame is logged and skipped, and everything is right again with the next good one.
- **Time zones:** all 599, including the days the clock changes. Only Cuba is an hour off this winter: a one-time exception that a POSIX rule cannot express, so there is nothing to fix.
- **Python suite: 1360 passed** (20 new) on Python 3.14 with HA 2026.12.3. On `main`, 15 of the new ones fail; the other five guard what has to stay as it is.
- **Not tested:** a real controller. All of this ran against simulated devices.

## Checklist

- [x] `pytest tests/` passes locally, `ruff` is clean
- [ ] Version bumped **and** `CHANGELOG.md` updated: left to you, so that it cannot clash with #46. A text to paste:

```markdown
### Fixed
- A command from Home Assistant no longer undoes what was changed on the controller's own screen or in
  the SF app shortly before (level, on/off, mode and the schedule that came with it).
- A light that was taken out of a running plan and switched off comes on again at the same brightness.
- A PPFD dimming maximum below the minimum no longer means 100 %.
- Smart Control's Low and High now set the gear the dehumidifier really runs at.
- A dehumidifier on Low stays on Low when the gear of its Humidity mode is changed.
```

- [x] No device/account identifiers (MACs, IPs, hostnames, UIDs, tokens, emails) in code, logs, or screenshots
- [x] Follows the style of the surrounding code
