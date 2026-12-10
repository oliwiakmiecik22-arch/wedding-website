# Wedding Website

A personalised, responsive digital wedding invitation designed and developed for a private client.

## Project overview

The project was a client commission. The website combines a digital invitation with practical information for guests, a live countdown and an RSVP form.

## My role

I developed the website using the supplied Figma design and assets, working with the client’s requirements and refining the result through feedback and revisions.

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

Client project. This repository contains client-specific material. Obtain permission before sharing photographs or personal event information in additional portfolio materials. A separate fictional demonstration should remain unpublished until reviewed.
