# NailCraft Nail Studio

Website **#37 of the 100 Websites Challenge** — a complete, professional
website for a nail studio in Lahore, Pakistan.

Built by **Abdullah Mahmood**.

## What it is

A six-page nail studio website for **NailCraft Nail Studio**:

- **Home** (`index.html`) — hero with open-now badge, why NailCraft,
  popular services preview, booking banner, testimonials
- **Services** (`services.html`) — nine services with fixed Rs. prices
  and a filter by category (All / Manicure / Extensions / Nail Art /
  Pedicure / Bridal):
  Classic Manicure (Rs. 1,500), Gel Nails (Rs. 3,500),
  French Manicure (Rs. 2,200), Acrylic Extensions (Rs. 6,000),
  Gel-X Extensions (Rs. 5,500), Nail Art & Design (Rs. 2,000),
  Chrome & Ombré Nails (Rs. 4,000), Luxury Pedicure (Rs. 2,500),
  Bridal Nails (Rs. 12,000)
- **Artists** (`stylists.html`) — three senior nail artists with
  specialties and a specialty filter: Zara Ahmed (Founder & Senior
  Nail Artist, 9 yrs), Iqra Butt (Gel & Acrylic Specialist, 7 yrs),
  Hina Raza (Nail Art Designer, 6 yrs). "Book with" links pre-select
  the artist on the booking page
- **Booking** (`booking.html`) — three clear steps: pick service &
  artist, see the price live, then submit. The service price,
  extras (Nail Art Rs. 800, Chrome Finish Rs. 1,000, Hand & Foot
  Massage Rs. 700) and total update live; a submitted booking
  gets a reference like `NC-XXXXXX` and a one-tap WhatsApp
  confirmation to the studio
- **About** (`about.html`) — the studio's story (founded 2019),
  three nail care packages: Essential Care (Rs. 5,000/month),
  Signature Glam (Rs. 9,000/month), Bridal Luxe (Rs. 18,000
  one-time); testimonials (4.9★ from 600+ clients) and FAQs
- **Contact** (`contact.html`) — 2nd Floor, Plaza 12, Main Boulevard,
  Gulberg III, Lahore. Mon–Sat 11:00 AM – 9:00 PM, Sun 12:00 PM –
  7:00 PM. Studio reception 0300 987 6543, hello@nailcraft.pk,
  Google Maps directions, and an inquiry form

## How to run locally

No build step and no backend. Any static server works:

```bash
# Option 1 — Python (from this folder)
python3 -m http.server 8000
# then open http://localhost:8000

# Option 2 — just open index.html in a browser
```

Google Fonts (Manrope + Playfair Display) load from
fonts.googleapis.com; the site falls back to system fonts offline.

## Project structure

```text
.
├── index.html            # Home
├── services.html         # Services + prices + category filter
├── stylists.html         # Nail artists + specialty filter
├── booking.html          # Booking steps, live estimate, reference + WhatsApp
├── about.html            # Story, packages, testimonials, FAQs
├── contact.html          # Hours, location, inquiry form
├── assets/
│   ├── css/
│   │   └── style.css     # All styles (responsive, light + dark)
│   ├── js/
│   │   └── script.js     # Menu, filters, booking form + live estimate
│   │                     # + reference + WhatsApp, inquiry form, FAQ,
│   │                     # hours highlight, open/closed badge
│   └── img/
│       ├── img-01.jpg    # Hero — nail studio interior
│       ├── img-02.jpg    # Gel polish application
│       ├── img-03.jpg    # Luxury pedicure chairs
│       ├── img-04.jpg    # Chrome ombré nail extensions
│       ├── img-05.jpg    # Nail polish colour wall
│       └── img-06.jpg    # Bridal nails
├── README.md
└── .gitignore
```

## Notes

- Bookings are front-end only: the form validates the required fields
  and shows an on-page confirmation. There is no server or database.
- Prices, artists, hours and contact details are the studio's own
  content from the finished website — please update them here if the
  studio changes them.
- The hero "Open Now" badge is time-aware: it reads the visitor's
  clock against the opening hours above.

## Challenge

This is website #37 in Abdullah Mahmood's **100 Websites Challenge**
— one professional business website at a time, following the
"Top 100 Business Website Ideas for Pakistan" list.
