# Wedding Website

A personalised, responsive digital wedding invitation designed and developed for a private client.

## Project overview

The project was a client commission. The website combines a digital invitation with practical information for guests, a live countdown and an RSVP form.

## Visual demonstration

These screenshots and the recording show the original interface running in a separate, anonymised local demonstration. Names, dates and locations are fictional; the photographs are AI-generated placeholders. RSVP submissions are disabled in the demonstration. The client website and its original assets were not changed.

Desktop and mobile invitation opening:

<img src="docs/visuals/opening.webp" alt="Fictional wedding invitation with a closed envelope on desktop" width="640"> <img src="docs/visuals/opening-mobile.webp" alt="Fictional invitation opening on a mobile screen" width="190">

[Watch the envelope opening](docs/visuals/envelope-opening.webm) (short WebM recording).

Main invitation and venue sections:

![Fictional wedding invitation main screen](docs/visuals/hero-desktop.webp)
![Fictional invitation text and rings](docs/visuals/invitation-desktop.webp)
![Fictional ceremony and celebration venues](docs/visuals/venue-desktop.webp)

RSVP interface on desktop and mobile, shown with an empty form:

<img src="docs/visuals/rsvp-desktop.webp" alt="Empty fictional RSVP form on desktop" width="640"> <img src="docs/visuals/rsvp-mobile.webp" alt="Empty fictional RSVP form on a mobile screen" width="190">

## My role

I was responsible for the design and development of the website, working with the client's requirements and refining the result through feedback and revisions.

## Design and features

- Animated envelope opening
- Responsive invitation layout with photography and typography based on the Figma design
- Live wedding countdown
- Ceremony and reception information
- Expandable additional information
- RSVP integration with a private Google Sheet through Google Apps Script
- Keyboard support and reduced-motion preferences

## AI-assisted development

I used AI extensively to support implementation and revisions. My role was to communicate requirements, evaluate the generated results and refine the website to match the intended design.

## Learnings

I learned to communicate design and functional requirements to AI more precisely, evaluate generated results and refine my instructions when necessary. I also gained practical experience in translating a visual design into a functional website.

## Technologies

React, TypeScript, Vite, CSS, Figma, Google Apps Script, Google Sheets and Vercel.

## Typography and assets

The Figma design specifies Estonia for calligraphic headings, Gowun Batang for body text and expandable sections, BatangChe for the countdown and dates, and Antic Didone for the hero names. Photography is included in original PNG format.

## Local setup

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

Wedding configuration, including the countdown date and time zone, is stored in `src/config/wedding.ts`.

## RSVP setup

Follow the instructions in `google-apps-script/SETUP.md` and use `google-apps-script/Code.gs` for the Apps Script implementation. After deploying the script, configure the web app URL in `.env`:

```env
VITE_GOOGLE_APPS_SCRIPT_URL=https://script.google.com/macros/s/.../exec
```

## Vercel deployment

1. Import the repository into Vercel.
2. Select the Vite framework preset.
3. Set the build command to `npm run build` and the output directory to `dist`.
4. Configure `VITE_GOOGLE_APPS_SCRIPT_URL` in the environment variables.
5. Deploy.

## Project status

Client project. Obtain permission before sharing client photographs or personal event information in additional portfolio materials.
