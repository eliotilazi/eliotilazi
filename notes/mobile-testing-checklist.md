# Testing a website on a phone in 15 minutes

*December 2026 · QA · 3 min read*

Most visitors arrive on a phone, and many problems never show on a desktop screen. This is the quick pass I run before a site goes live. It does not replace a full test plan, but it catches the issues people notice first.

## Minutes 1 to 3: first look

- Open the home page on a real phone, not only in the browser's mobile view.
- Does anything stick out to the side and make the page scroll horizontally?
- Is the text readable without zooming? Are images sharp and not stretched?

## Minutes 4 to 7: navigation

- Open and close the menu. Can you reach every main page?
- Tap every button and link on the main path. Are they large enough to hit with a thumb?
- Does the back button bring you where you expect?

## Minutes 8 to 11: forms

- Fill in the main form (contact, booking, checkout).
- Does the right keyboard appear (numbers for phone, @ for email)?
- Does the keyboard hide the field you are typing in?
- Submit it empty, then with a wrong email. Are the error messages clear and in the right language?

## Minutes 12 to 13: rotation and sizes

- Turn the phone sideways and back. Does the layout recover?
- Check one small phone and one large phone if you can.

## Minutes 14 to 15: languages and speed

- Switch the language. Does the page stay on the same content?
- Look for text that is cut, overlapping or still in the wrong language.
- On mobile data, does the first screen appear in a few seconds?

## What to write down

Every problem gets a short report with the device, the browser, the steps and a screenshot. See [Writing a bug report developers can act on](bug-report-template.md).

[← All notes](README.md)
