# Debug Clinic Worksheet

| Original line | Bug | Fix | How I found it |
|---:|---|---|---|
| 21 | Missing semicolon after the `font-family` declaration made the following background declaration invalid. | Added a semicolon after `Arial, sans-serif`. | Checked the CSS declaration boundary; the next property was not separated from `font-family`. |
| 26 | `colour` is not a valid CSS property. | Changed it to `color`. | Compared the property name with the standard CSS property used for text color. |
| 30 | `upper-case` is not a valid `text-transform` value. | Changed it to `uppercase`. | Checked the CSS keyword against the requested uppercase headings. |
| 33 | The marker rule targets `ol.books`, but the book list is a `ul`. | Changed the selector to `ul.books li::marker`. | Compared the selector with the list element and its class in the HTML. |
| 82 | The heading's `card-tittle` class does not match the `.card-title` CSS selector. | Changed the heading class to `card-title`. | Compared the class selector with the heading's class attribute. |
| 46 | The whitespace in `12 px` makes the `gap` value invalid. | Changed it to `12px`. | Checked the CSS length syntax; the number and unit must be adjacent. |
| 60 | `:hoover` is not a valid pseudo-class. | Changed it to `:hover`. | Checked the pseudo-class spelling against the requested hover behavior. |
| 64 | The selector `#Contact` does not match the form's case-sensitive `id="contact"`. | Changed it to `#contact`. | Compared the ID selector with the form's `id` attribute. |
| 68 | The style element has an opening `<style>` tag instead of a closing tag. | Changed it to `</style>`. | Checked the opening and closing HTML tags for the style block. |
| 91 | The Email label's `for="mail"` does not match the email input's `id="email"`. | Changed it to `for="email"`. | Compared the label's `for` value with the input's `id`. |
| 3–5 (head) | The document has no viewport declaration, which is a mobile-display best-practice issue. | Added `<meta name="viewport" content="width=device-width, initial-scale=1.0">`. | Checked the head for the standard responsive viewport declaration. |
