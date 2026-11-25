# AI Draft Review - Movie Filter

## Review 1: REQ-10

**Original:**  
The filter operation shall reject invalid ratings with an error.

**Problem:**  
The customer did not request manual rating input or error validation.

**Decision:** REMOVE

**Reason:**  
This requirement was added by AI and was not specified in the customer intent.

---

## Review 2: REQ-9

**Original:**  
If the selected rating matches no movie, the filter operation shall return an empty list.

**Problem:**  
The customer has not decided what should happen when no movies match the selected rating.

**Decision:** EDIT

**Correction:**  
Keep this as an open question and ask the customer proxy before making a final decision.

---

## Review 3: AC-1.5

**Original:**  
The selection takes one call and needs no login.

**Problem:**  
"One call" is an implementation detail that the user cannot observe.

**Decision:** REMOVE

**Reason:**  
The requirement should focus on user-visible behavior.

---

## Review 4: Story 3

**Original:**  
Story 3: Clear empty result.

**Problem:**  
This scenario is a sad path of Story 1, not a separate user story.

**Decision:** EDIT

**Correction:**  
Move the empty result scenario to the sad path acceptance criteria of Story 1.

---

## Review 5: Areas of Concern

**Original:**  
Suitability is not the same as rating.

**Problem:**  
A movie's rating does not always guarantee that its content is suitable for every child.

**Decision:** KEEP

**Reason:**  
This is a valid concern that should be kept for the team to consider.

---

## Summary

- KEEP: 1 item
- EDIT: 2 items
- REMOVE: 2 items

The AI draft was reviewed against the original customer intent. Unsupported assumptions were identified and should be confirmed with the customer proxy.