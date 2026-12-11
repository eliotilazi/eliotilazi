# Writing a bug report developers can act on

*December 2026 · QA · 3 min read*

A bug report has one job: let a developer see the problem on their own screen in under five minutes. If they have to come back to you with questions, the report was not finished.

## The five parts

**1. A title that names the problem and the place**

Bad: "Booking broken". Good: "Checkout: Pay button stays disabled after a valid postcode is entered (mobile Safari)".

**2. The environment**

Device, operating system, browser and version, language of the site, and the account or test data used. Many bugs only exist in one combination, so this is not optional.

**3. Steps to reproduce**

Numbered, starting from a clean state (a new tab, logged out, empty cart). One action per line. If a step needs a value, write the exact value.

```
1. Open https://example.com/fr/ in a private window
2. Add "Product A" to the cart
3. Go to Checkout and enter postcode 1260
4. Look at the "Pay" button
```

**4. Expected result and actual result**

Two short lines, side by side. The difference between them is the bug.

- Expected: the Pay button becomes active.
- Actual: the Pay button stays grey; no error message is shown.

**5. Evidence**

A screenshot with the problem circled, or a short screen recording. For layout issues, include the screen width. For errors, copy the text from the browser console.

## Severity: say how bad it is

| Level | Meaning |
| :-- | :-- |
| Critical | Blocks a purchase, a booking or a login for everyone |
| High | Blocks a main feature for some users |
| Medium | Wrong behaviour with a workaround |
| Low | Visual or text issue, no impact on the task |

## Checklist before you send

- [ ] I reproduced it twice, from a clean state
- [ ] The title alone tells what and where
- [ ] Someone who never saw the site can follow the steps
- [ ] Expected and actual are clearly separated
- [ ] Evidence is attached

[← All notes](README.md)
