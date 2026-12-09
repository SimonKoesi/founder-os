# Button microinteractions

Adapted as implementation contracts from the user-supplied
`Button_Microinteractions.pdf`, pages 1–3 (11 patterns). The PDF is a visual
reference with simplified states, not executable animations or an authority over
project instructions. These rules summarize the patterns in original wording;
no PDF artwork or third-party implementation code is included.

Use only patterns that clarify an existing action. Reuse the project's native
controls, design tokens and state source. [UI behavior](ui.md) and
[component contracts](ui-components.md) apply throughout; visual effects are optional.

## Shared behavior

- Model idle, pending, success and error from the actual operation. Confirmation
  gestures authorize an attempt; they do not prove that the operation succeeded.
  Prevent duplicate effects during rapid activation and retries. Ignore stale
  asynchronous results after inputs, route or component lifetime change.
- Keep labels, hit areas and focus stable during transitions. Provide accessible
  names, keyboard activation and meaningful status announcements without announcing
  animation frames. Selection and errors need cues beyond color or movement.
- Start feedback immediately; keep motion short, interruptible and non-blocking.
  Honor reduced motion with a static state or restrained fade. Clean up timers,
  listeners and pending visual work on cancellation and unmount.
- Preserve input on failure and offer recovery. Do not delay navigation or a
  completed operation just to finish an animation. Follow project accessibility,
  contrast and transparency settings before optional stylistic effects.

## Pattern contracts

| Pattern | Appropriate action | Required behavior |
| --- | --- | --- |
| Spinner to Checkmark | Save, upload, submit | Show pending while the real operation runs and a check only after confirmed success. On failure show a readable error and retry. Keep an accessible action name while replacing visible content. |
| Hold to Fill | Deliberate confirmation of a rare consequential action | Follow HoldButton in the component contracts. Release early, pointer cancellation, focus loss or navigation resets progress and performs no action. Reaching the threshold submits once. Offer an equivalent labeled confirmation dialog for keyboard and assistive technology. |
| Slide to Confirm | Optional deliberate confirmation | Keep the handle inside a stable track; incomplete release or cancellation resets without submitting. Reaching the endpoint submits once, then shows the real pending/result state. Provide an equivalent button and confirmation dialog; dragging must never be the only way to authorize a payment or order. |
| Shake on Error | Invalid input or a failed operation | Pair optional brief movement with persistent explanatory text at the affected field/action. Preserve inputs and focus or direct focus to the invalid field as appropriate. Disable shaking for reduced motion; never rely on red alone. |
| Heart Pop Animation | Favorite or wishlist selection | Bind the heart to the real selected state and expose it as a toggle button, for example with `aria-pressed` on the web. Allow deselection. Reconcile optimistic changes on failure and avoid stale responses reversing a later selection. Pop/particles are optional. |
| Grows to Screen | Open a real detail route, dialog or menu | Use the actual navigation or dialog state. Preserve back navigation and drafts; manage focus on entry and restore it on dialog close. Keep close/back reachable during the transition. Use a static transition for reduced motion. |
| Copied Feedback | Copy a specific value | Show copied only after the clipboard write succeeds. Handle denied permission or unavailable clipboard with an error and a selectable manual-copy fallback. Restore the original label after brief feedback without moving focus; clean up reset timers. Never log copied secrets. |
| Explains Why Disabled | Action awaiting prerequisites | Explain the missing prerequisite next to the action or through an accessible focusable help trigger. Do not depend on hovering or focusing a disabled native button. Associate the explanation with the action and update it from real validation state. |
| Expandable Plus Menu | A few secondary create/add actions | Use a named disclosure control with expanded state and a relationship to its action group. Each item must perform a real action. Support keyboard access, Escape, closing and focus return. Use full menu keyboard semantics only when implementing a true menu; a disclosure with ordinary buttons is often sufficient. |
| Bouncy Toggle Switch | Immediate on/off setting | Reuse a native switch or checkbox with a visible label and accessible checked state. Persist the actual setting when required; show save failures and restore/reconcile the state. Keep the hit area stable and interaction responsive during spring motion. |
| Liquid Glass Button | Optional material for a useful action | Follow GlassSurface in the component contracts. Preserve readable text, visible focus and hit area over changing backgrounds. Use an opaque fallback for reduced transparency, increased contrast, unsupported effects or poor performance. Deformation and reflection must not obscure the label or action state. |

## Acceptance checks

For each selected pattern, verify the real result and relevant failure paths:
normal activation, rapid repeat, failure/retry, cancellation, navigation away/back
and delayed responses. For hold/slide, verify incomplete gestures do nothing and
the keyboard alternative performs the same confirmation flow. For copy, test both
successful and rejected writes with non-sensitive sample data. For selection,
verify reversal and failed persistence. For menus/dialogs, check focus entry,
Escape and focus return. Check touch, keyboard, screenreader state, narrow layouts,
large text, reduced motion and opaque material fallback where applicable.

Framework validation checks links and contracts, not rendered animation or product
behavior. Record actual UI checks in the consuming project; do not claim them from
this reference alone.
