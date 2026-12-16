---
title: "When Player Two Becomes Player One: Rebuilding Gamepad Input in a Browser Emulator"
date: 2026-12-16
summary: "A development case study on separating browser device indexes from player assignments, reconciling held inputs and testing controller reconnects in an EmulatorJS integration."
article_studios:
  - playretrohub
articles_tags:
  - web
  - javascript
  - gamepad
  - emulation
image: "/images/articles/playretrohub/keeping-player-slots-stable.svg"
image_alt: "Diagram showing a disconnected first controller regaining player one while the second controller remains assigned to player two"
---

By Chen Mumu

I develop PlayRetroHub, a browser-based retro gaming project that integrates EmulatorJS and its existing emulation cores. This article describes a specific problem in the input layer around that integration, not the development of a new emulator core.

### The bug that changed the meaning of Player One

Getting a button press from a controller into a browser game is fairly straightforward. Keeping the same controller associated with the same player after a disconnect is a different problem.

An early implementation in PlayRetroHub filtered the array returned by the Gamepad API, sorted the connected devices by their browser index, and turned the resulting compact list into player assignments. With one or two connected controllers, this seemed like a sensible default: the first connected device was Player One, the next was Player Two.

But if Player One disconnected while Player Two remained connected, the second controller became the first entry in that compact list. A temporary connection interruption could therefore change who controlled which player. The program had silently confused a list of live devices with the game's persistent player slots.

There was another concern. An emulator does not necessarily infer that a previously pressed control should be released just because its controller disappeared from a browser API result. The integration layer needs to deliver the release itself, otherwise the core may retain an old input.

### Treat device discovery and assignment as separate state

The fix distinguishes three things:

- The currently connected browser devices.
- Four logical player slots, each of which can retain an assigned controller while disconnected.
- The input values that have actually been delivered to the emulator.

Incoming devices are identified within the session using the browser's reported identifier and index. The player assignment is stored separately rather than calculated from the position in the filtered device list. A disconnected slot stays reserved.

When a controller reconnects with a different browser index, the integration can match it by its reported identifier if the match is unambiguous. Two identical controllers are a real limitation: a reported identifier is not necessarily a persistent unique physical-device identity. The code avoids treating an ambiguous match as proof of identity.

Manual player reassignment also needs to survive the next polling cycle. Removing a controller from a player slot is an intentional action, not a reason for the automatic assignment logic to put it straight back.

The following example represents the state transition rather than raw Gamepad API array positions:

| Event | Player One | Player Two |
| --- | --- | --- |
| Two pads connect | Pad A, index 0 | Pad B, index 3 |
| Pad A disconnects | Reserved, no live input | Pad B, index 3 |
| Pad A reconnects at index 5 | Pad A, index 5 | Pad B, index 3 |

The gaps in the browser's device indexes are irrelevant to the game's player numbering.

### One component should own the final input state

During development, PlayRetroHub moved away from forwarding only selected directional inputs and relying on additional input callbacks. The revised integration has one gamepad polling component that owns the final gamepad inputs while retaining the emulator's labels and remapping interface.

On each poll, the integration translates the currently assigned devices through the player's configured bindings. It constructs the desired control values and compares them with the values previously applied to the emulator. The following pseudocode is a simplified design sketch, not a copy of the implementation:

```text
live = discoverConnectedDevices()
assignments = reconcilePlayerSlots(live, userSelections)
desired = mapControls(live, assignments, currentBindings)

if gameplayInputIsBlocked:
    desired = emptyState()

for each oldControl in applied:
    if oldControl is no longer desired:
        release(oldControl)

for each control in desired:
    if its value changed:
        apply(control, desired[control])

applied = desired
```

The release phase matters. If a device vanishes while a button is held, the old control value must become neutral. If it reconnects while a button is still pressed, the desired state should send the current value to the same player slot again. If a settings panel or remapping dialog opens, gameplay input should stop rather than leaking into the game underneath the interface.

The production implementation also handles changes in autofire state and distinguishes binary button values from analog stick magnitudes. These details make the state comparison more useful than treating every input as a simple button-down event.

### Mapping is not just a list of numbered buttons

The integration supports both numeric bindings and named button labels. A controller reported with a standard mapping can expose directional controls through the familiar D-pad buttons. Other devices may expose directions as axes. The revised mapping has a fallback for such devices while preferring the standard button representation when it is actually available.

Analog controls need separate treatment. Reducing a stick movement to a boolean discards the amount of movement. PlayRetroHub's revised gamepad layer preserves the magnitude when the destination is an analog control; it applies thresholds when a directional axis is being used as a digital action.

There is no universal threshold that makes every controller feel identical. Thresholds should be treated as application choices, and a developer should test the actual devices their game targets. The logic also needs to be aware of the remapping mode so that only the selected controller can change the settings for that player.

### Regression tests: verify what reaches the game

The project's regression tests use synthetic controller snapshots and a mock emulator input sink. This allows the test to supply controlled sequences and assert the resulting player assignment and input events without requiring a physical controller for every run.

Four useful regression cases emerged from the implementation:

1. Connect two controllers at nonconsecutive browser indexes. Hold several controls on both, disconnect the first controller, then reconnect it at a new index. Check that the first player's controls are released on disconnect and restored on reconnect, while the second player's assignment stays unchanged.
2. Manually swap controller assignments and deliberately leave a player slot empty. Subsequent polls must respect both decisions.
3. Exercise a nonstandard directional pad, custom numeric button binding and analog stick movement. Check the values delivered to the emulator, including subsequent releases.
4. Open a settings or remapping interface with gameplay buttons held. Verify that gameplay input is released and that an unselected controller cannot modify the active remapping target.

A synthetic test establishes that the state machine behaves as expected for the events it models. It cannot establish that every model of controller, operating system, or browser produces the same input snapshots. Device testing remains a separate job. The browser game developer should also test disconnecting during a held button, backgrounding and resuming the tab, and switching into and out of menus.

### What I would take into the next browser game

This problem is not specific to retro games. Any browser game with local multiplayer, controller reassignment, or analog movement can benefit from keeping device discovery separate from gameplay identity.

A controller list is a snapshot of accessibility to the browser. A player slot is a game decision. An applied input is a value the game has already received. Once those three states are distinct, connection changes stop being special cases sprinkled around unrelated callbacks. They become transitions that can be described, tested, and repeated.

The underlying emulation work belongs to the EmulatorJS and libretro ecosystem. The case study here is about the browser-facing input integration in PlayRetroHub and the regression tests around it.

### References and implementation context

- [MDN: Using the Gamepad API](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad_API/Using_the_Gamepad_API)
- [MDN: Gamepad index](https://developer.mozilla.org/en-US/docs/Web/API/Gamepad/index)
- [EmulatorJS](https://emulatorjs.org/), the upstream browser emulation project used by PlayRetroHub.

Author affiliation: I develop PlayRetroHub. This technical contribution concerns its gamepad integration, and the project name identifies the development context.

---
