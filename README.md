# Valen — Crystal Hotel Guest Experience

A self-contained Valentine guest experience page for **Crystal Hotel**: a warm welcome, an in-room TV channel guide, and transportation requests from one phone-friendly page.

**Live:** <https://forsha7class.github.io/Valen/>

## What it does

- **Valentine welcome** — opening screen with a canvas petal/dust animation and a heart progress interaction.
- **In-room TV guide** — channels grouped into *Entertainment & General* and *News & Information*.
- **Transportation** — six service cards: airport transfer, private Bali tour, Harley-Davidson experience, Porsche & premium cars, private car & chauffeur, and scooter/motorbike rental.
- **Booking request** — a form for guest name, room number, service, date and time, guest count, pick-up point, destination and extra details. Past dates are blocked.
- **Send or copy** — the page builds a structured request message. When the front-desk WhatsApp number is configured it opens `wa.me` with the message; otherwise it offers a copy button (with a fallback for browsers that block the async clipboard API).

There is no backend, no database and no account system — a request is not confirmed until the hotel replies.

## Stack

One `index.html` with inline CSS and JavaScript. No framework, no bundler, no build step, no npm dependencies, no third-party requests. Served directly by GitHub Pages.

## Run locally

```bash
python3 -m http.server 8000
# http://127.0.0.1:8000
```

## Configuration

Set `FRONT_DESK_WHATSAPP` in the inline script at the bottom of `index.html` to the front desk number in international format without `+` or spaces (8–15 digits). Leave it unconfigured and the booking flow falls back to a copyable request.

The TV channel list and transportation service details are static content in `index.html`.

## Notes

- No automated test suite; checks are manual.
- No analytics or tracking.

## License

MIT — see [LICENSE](LICENSE).
