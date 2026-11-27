# Melissa's Moonstead · Astrology and reflection

One-page website for astrology readings and journal prompts structured by neuroscience and psychology.

- `index.html` is the whole site: styles, illustrations, the booking form, the profection finder, and sample prompts are all in this one file.
- `preview.png` is the image that shows up when the link is shared on Instagram, iMessage, and other apps.

## Turning on bookings and payments

Near the top of the script in `index.html` there is a `CONFIG` block:

```js
var CONFIG = {
  live: false,
  formAddress: '',   // your business email (or the form address FormSubmit gives you)
  cashtag: '',       // Cash App $cashtag, without the $
  paypal: '',        // PayPal.Me name
  instagram: '',     // e.g. @melissasmoonstead
  email: ''          // business email shown in the footer
};
```

Fill it in and set `live: true`. Then:

1. Open the live site and send one test booking to yourself.
2. FormSubmit emails your business address a confirmation link. Click it. Bookings are not delivered until you do.
3. Send a second test booking. You should get the booking details, and the test email address should get the invoice.

Until `live` is true, the booking form only shows a preview of the invoice and sends nothing.

## How a booking works

1. The customer fills in the form and clicks Send. FormSubmit shows a quick "I'm not a robot" check.
2. You get an email with their order number, reading, question, and birth details. Reply to it to reach them.
3. They get an automatic email with their invoice and Cash App / PayPal links, and the site shows the same invoice.
4. When their payment arrives (with the order number in the note), write the reading and email the PDF within 3–5 business days.

## Closing same-day readings for the day

When you've hit your daily limit, the same-day band greys out, its button changes to "Full today", and the option is disabled in the booking form. Two ways to flip it:

1. **Edit the site:** in `CONFIG`, change `urgentFull: false` to `urgentFull: true` and commit. The site updates in a minute or two. Change it back to reopen.
2. **Phone switch (Google Sheet):** put the sheet's published CSV link in `urgentSwitchUrl`. Type `Full` in cell A1 to close same-day readings, and `Open` to reopen. If the sheet can't be reached, same-day readings stay open.

## Client testimonials

The "Kind words" section is in `index.html` but hidden. When you have real client quotes (with their permission), replace the bracketed placeholder text and remove `hidden` from `<section id="kind-words" ... hidden>`.

## Updating the site

Edit `index.html` and commit the change. GitHub Pages republishes the site automatically, usually within a minute or two.
