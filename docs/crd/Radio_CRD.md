---
id: radio
name: Radio
version: 0.3.1
format: 2
lifecycle: active
tier: core
composition: basic
category: forms
status:
  requirements: complete
  design_specs: complete
  implementation: not_started
  docs_guidance: complete
figma: https://www.figma.com/design/xxYlQ4moLMNX3iKhvzQlX8/CRD-DS-workflow-starter?node-id=2012-512
docs_site:
related_crds:
  dependency: []
  precedent: []
last_updated: 2026-12-29
---

# CRD: Radio

---

# 1 · Requirements

## Purpose

Lets the user choose exactly one option from a short, visible list. Each radio is one of those
options.

## Scope

**In scope:** a single radio and its label, on Android.

**Out of scope:**

* Keeping one choice among several, group label, layout and error message: Radio group (no CRD
  yet)
* Choosing several options: Checkbox
* Turning something on or off: Switch (not built)
* Choosing from a long list: a dropdown (not built)

## Anatomy

* **Container**: the whole tappable row
* **Circle**: the outline that marks the control
* **Dot**: the mark inside the circle when selected
* **Label**: the option's text

## Functional requirements

* F1: A radio is either selected or unselected.
* F2: A radio always shows its label.

## States

* S1: An unselected radio shows the circle without the dot.
* S2: A selected radio shows the dot inside the circle.
* S3: Selected and unselected radios each have a default state.
* S4: Selected and unselected radios each have a pressed state, shown while the container is held.
* S5: Selected and unselected radios each have a focus state.
* S6: Selected and unselected radios each have a disabled state.

## Behaviour

* B1: Tapping anywhere on the container of an enabled radio, selected or unselected, reports that it
  was chosen.
* B2: A radio never changes its own selected value; it shows the value its parent gives it.
* B3: Tapping a selected radio leaves it selected.
* B4: A disabled radio reports nothing when tapped.
* B5: A long label wraps onto more lines and is never truncated.
* B6: When the label wraps, the circle stays aligned with its first line.
* B7: When a radio becomes selected, the dot scales in.
* B8: When a radio becomes unselected, the dot scales out.
* B9: With system animations removed, the dot appears and disappears instantly.
* B10: A radio that is already selected when it first appears shows the dot without animating.

## Content

## Accessibility

* A1: The container is one focus stop and one item for TalkBack, Android's screen reader.
* A2: The container has the radio button role.
* A3: The container exposes whether the radio is selected.
* A4: The label is the container's accessible name.
* A5: The circle and dot are hidden from screen readers.

## Integration

**Composition rules:**

* I1: [review] A radio is only used inside a group.

**Children:** none.

**Used in:** Radio group (no CRD yet).

## Ruled out

* Hidden label: no use case yet.
* Error state on the radio: no use case yet.
* Hover state: the system is Android only and fingers can't hover.
* Tapping a selected radio to clear it: it would act like a checkbox. If "none" is a valid
  answer, the group offers it as an option.
* The radio selecting itself: two radios could end up selected.
* Truncated label: people could choose without reading the whole option.
* Circle and label as separate focus stops: the control would lose its name.
* Green selected colour, for radio or all controls: nothing calls for a second control colour.

## Open questions

| Question | Owner | By | Status |
|---|---|---|---|

## Notes

---

# 2 · Design specifications

## Properties in Figma

| Property | Type | Default | Options | Description |
|---|---|---|---|---|
| Label | Text | Radio label | | |
| value | Variant | unselected | unselected, selected | |
| state | Variant | default | default, pressed, focus, disabled | |

## Design decisions

* 2026-12-29: The CRD covers one radio, not the group: atom versus consumer.
* 2026-12-29: Radio shares its colours with Checkbox: the two should look alike, and the token
  rules already give them one set.
* 2026-12-29: The dot animates (B7, B8), as Android's own radio does.
* 2026-12-29: B6 departs from the rule that icon and label rows centre, so the circle stays with
  the start of the option.
* 2026-12-29: States are named selected and unselected, not Checkbox's checked and unchecked, to
  match Android and TalkBack. The shared colour names keep checked and unchecked.
* 2026-12-29: A selected radio still reports a tap (B1), as Android's own radio does; the parent can
  ignore it.
* 2026-12-29: The dot size has its own token in the shared control set, over a new raw size: the
  sketch and Android's own radio need a size the scale lacks.
* 2026-12-29: The label is styled like Checkbox's, so the two line up in forms.
* 2026-12-29: A disabled selected radio uses the darker disabled mark colour, not the pale fill, so
  the selection stays visible.
* 2026-12-29: Pressed changes colour only, with no ripple halo: the shared colours already show it.

---

# 3 · Implementation

## Implementation decisions

## Dev notes & deviations

---

# 4 · Documentation guidance

## Usage

**When to use:** people should compare all the options at once, without opening a dropdown.

**When not to use:**

* A filter where people pick any number: use Checkbox.
* A single setting that is on or off: use Switch.
* A list too long to scan, such as countries: use a dropdown.

**Patterns:**

* Put the most common option first.
* Preselect the most common or safest option.
* Stack radios vertically, one full-width row each.
* When choosing nothing is valid, offer a "None" option.
* In dialogs and sheets, apply the choice when the person confirms, not on tap.

**Content:**

* Keep labels short and parallel in wording.
* No end punctuation.
* Start each label with the word that sets it apart.

## Gotchas

* Selecting one radio doesn't unselect the others; the parent does that (B2).
* Say nearby why an option is disabled, or people think the app is broken.
* Give the group its own label, or TalkBack reads the options without the question.
* Choosing a radio shouldn't move the person to another screen by itself.
