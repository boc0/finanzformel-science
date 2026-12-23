# finanzformel.science

The site is static. Serve the directory with a local web server, for example:

```sh
python3 -m http.server 4173
```

The four calculators run in the browser. The portrait is intentionally empty,
and the reviews section is hidden.

The contact questionnaire is not connected to a backend or calendar. Its submit
handler in `index.html` validates the fields and tells visitors that their
information was not sent. Connect your own lead and calendar services before
launching; do not treat the current form as receiving enquiries. WhatsApp
buttons are disabled until your own contact details are available.

Add your own legal notice and privacy policy before publishing. The reference
site's copy and business claims, including the 300+ figure, should also be
checked for accuracy for your business before launch.
