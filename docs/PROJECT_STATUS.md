# Make My Marriage Project Status

This file tracks implemented milestones, their verification, and known limitations.
Add or update an entry when a major feature is implemented. The product and design
documents define the intended behavior and technical contracts.

## Implemented milestones

### Project scaffold

- Set up Angular 21 and NestJS 12 in a TypeScript npm workspace with one root lockfile.
- Added `GET /api/health` and a browser connectivity check, now available at
  `/health`. The Angular development proxy forwards API requests to NestJS.
- Added scripts and CI checks for formatting, linting, type checking, builds, and
  tests. Verified local startup and health requests directly and through the proxy.
- The health endpoint reports application liveness and requires no service credentials.

### Public homepage

- Built the responsive Angular homepage at `/` from the approved desktop Stitch
  design. It includes section navigation, expandable FAQs, and locally served sample photos.
- Added fictional wedding previews covering schedules, tasks, RSVP, vendors and
  expenses, the public wedding website, and the separate private gallery.
- Verified the production build, desktop and mobile navigation and FAQs, and the
  existing health connection. Implementation commit is `8dcc3a7`.
- Account actions show a coming-soon message. The examples are static, and
  planning workflows and data persistence are still pending.
