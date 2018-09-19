Attest for iOS comes along with Deque's state of the art rules engine. As with all of Deque's Accessibility Analysis products, the focus is on:

* Low False Positives
* WCAG Accessibility Compliance
* Straight Forward Remediation Advice

Below is an outline and short description of each of our rules and what it is each rules is looking for.

## Active Control Name - Critical - [WCAG 4.1.2](https://www.w3.org/TR/WCAG21/#name-role-value)
Ensures that Active Controls have an Accessible Name.
### Failing Cases
* A Button with no text and no Accessibility Label.
### Passing Cases
* A Button has text.
* A Button with an image has an Accessibility Label.

## Colliding Controls - Critical - Platform Guideline
Bounds of Active Controls should not intersect.
### Failing Cases
* Two Actionable Controls overlap one another.
### Passing Cases
* Elements do not overlap.
* Exceptions for various special controls.