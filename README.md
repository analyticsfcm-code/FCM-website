# FCM Analytics website

The FCM Analytics marketing site: a single static page with no build step.

## Structure

- `index.html`: the whole site (HTML, CSS and JavaScript inline)
- `logos/`: client logos shown in the "Brands I've worked with" section
- `brand/`: FCM Analytics logo files (full colour, reversed, square icon)

## Before going live

- **Contact email:** replace the placeholder `hello@fcm-analytics.co.uk` in `index.html`.
- **Enquiry form:** set `ENDPOINT` in the script at the bottom of `index.html` to a form service URL, such as Formspree. While it's empty, the form opens the visitor's email app instead.
- **Tag Manager:** paste the GTM container snippet where the `ANALYTICS` comment sits in `<head>`. A successful enquiry pushes `{event: 'generate_lead', form_location, service}` to the dataLayer.
- **Client logos:** get each client's permission before launch. Cambridge Advance Online still needs its logo file.

## Adding a client logo

Put the file in `logos/`, then set `logo:'file-name.png'` on that brand in the `brands` array near the bottom of `index.html`.
