# Getting a website ready for French and Albanian

*December 2026 · Translation · Web · 4 min read*

Translating the words is only half of localization. The other half is making sure the page still works once the words change. These are the points I check when a site goes into French and Albanian.

## 1. Leave room for longer text

French and Albanian sentences are often longer than the English ones. A button that fits "Book now" may not fit "Réserver maintenant". Avoid fixed widths on buttons, tabs and menus, and test every page with the longest language.

## 2. Use the special letters correctly

Albanian uses **ë** and **ç** all the time. Writing "e" instead of "ë" changes how the word reads and looks careless to a native reader. Check that the chosen font contains these letters, in every weight you use (regular, bold, italic). French needs **é è ê à ç œ** and the same check.

## 3. Plurals are not the same in every language

English has two forms: "1 item", "2 items". The browser's own rules show the difference:

```js
new Intl.PluralRules('sq').resolvedOptions().pluralCategories // ['one', 'other']
new Intl.PluralRules('fr').resolvedOptions().pluralCategories // ['many', 'one', 'other']
```

In French, 0 also takes the singular ("0 article"). Never build a plural by adding "s" in the code: let a library such as i18next pick the right form.

## 4. Numbers, prices and dates

Let the browser format them instead of writing them by hand:

```js
new Intl.NumberFormat('fr-CH', { style: 'currency', currency: 'CHF' }).format(1234.5)
// "1'234.50 CHF"
new Intl.DateTimeFormat('sq', { dateStyle: 'long' }).format(new Date(2026, 11, 11))
// "11 dhjetor 2026"
```

French in France and French in Switzerland do not group thousands the same way, so choose the locale for the real audience.

## 5. Keep placeholders intact

Strings like `Hello {name}, you have {count} messages` must keep `{name}` and `{count}` exactly as they are. A translated or deleted placeholder breaks the page. I check every string with a placeholder before delivery.

## 6. Test with a native reader, on the real page

A sentence can be correct in a spreadsheet and wrong on screen: cut in the middle, split across two buttons, or out of context. The final check is always on the live page.

## Checklist

- [ ] Longest language tested on every page, desktop and phone
- [ ] Font shows ë, ç and accented letters in all weights
- [ ] Plurals handled by the library, not by hand
- [ ] Numbers, prices and dates formatted by locale
- [ ] All placeholders present and unchanged

[← All notes](README.md)
