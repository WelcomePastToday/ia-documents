# Internet Archive - Documents Tracker

This is an automated reporting pipeline application ("spoke") within the `govtools` monorepo. It tracks and reports document status to the Internet Archive ecosystem.

## Overview

- **Framework**: Next.js
- **Port**: 3003 (Internal Docker proxy mapping)

## Development

```bash
cd govtools/ia-documents
npm install
npm run dev
```

For environment secrets, please use the master `.env.local` located at the root of the monorepo (`govtools/`).
