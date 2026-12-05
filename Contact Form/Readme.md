# Accessible HTML Contact Form

A clean, semantic HTML-only contact form built with proper `<label>` pairings, `<fieldset>` grouping, and native browser validation without any CSS or JavaScript.

## What's Included

- **Backend-Ready Form Setup:** Uses `<form action="/submit-contact" method="post">` with clear `name` and `value` attributes so form submissions generate proper key-value payloads.
- **Accessible Labels:** Every input field (`text`, `email`, `select`, `textarea`, `radio`, and `checkbox`) is explicitly paired with a `<label>` using `for` and `id`.
- **Native Browser Validation:** Uses `required`, `type="email"`, and `minlength="20"` on the message box.
- **Grouped Controls:** Uses `<fieldset>` and `<legend>` to group the "How did you hear about us?" radio buttons.

## Project Structure

```text
├── contact-form.html
└── README.md