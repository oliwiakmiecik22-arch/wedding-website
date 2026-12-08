# Wedding Website

A responsive wedding invitation built in React and TypeScript from a supplied Figma design and assets.

## Overview

The implementation includes an animated envelope opening, countdown, event information, expandable details and an RSVP form. The RSVP can submit to a private Google Sheet through Google Apps Script. Keyboard interaction and reduced-motion handling are included in the implementation.

The design and assets were supplied for the project. This repository contains client-specific text and imagery; obtain the clients' permission and review all content before sharing screenshots or featuring the live site. A separate anonymized version may be more appropriate for a public portfolio.

## Development

```bash
npm install
npm run dev
npm run build
npm run preview
```

Event settings are in `src/config/wedding.ts`. For the RSVP integration, see [Google Apps Script setup](google-apps-script/SETUP.md) and [the script](google-apps-script/Code.gs). Configure `VITE_GOOGLE_APPS_SCRIPT_URL` locally or in the deployment environment; do not commit private credentials or guest data. The Vite build outputs to `dist`.
