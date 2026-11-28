# VenueRelay

At a busy festival, a visitor can tell someone the step-free entrance is blocked and still have no way to know who is clearing it. VenueRelay gives the visitor a private tracking link, gives one crew member the job, and asks the organiser to check the result.

**[Open VenueRelay](https://venuerelay.onrender.com)** and create an account to set up your event. Each organiser works in their own event and invites their staff with role-specific links.

![VenueRelay organiser workspace, including work awaiting assignment or review](docs/screenshots/desktop.png)

[Phone workspace](docs/screenshots/mobile.png) · [Attendee request form](docs/screenshots/attendee-form.png) · [Task on a phone](docs/screenshots/mobile-task.png) · [Event history](docs/screenshots/event-history.png) · [Tutorial](docs/screenshots/tutorial.png)

### When the venue loses connectivity

Open the event online once. On **More → Event tools → Connection help**, pause task updates, add a task and reconnect. Watch the waiting action become one saved task. The browser keeps a pending action in IndexedDB, and the server uses its original request ID to recognise a retry. If two people edit the same task version, the second edit goes back for review.

### Run locally

Use Node.js 24 and Git.

```sh
git clone https://github.com/thehusnain/VenueRelay.git
cd VenueRelay
npm ci
npm run dev
```

When the terminal prints **VenueRelay is ready**, open **http://127.0.0.1:3001**, create an account and set up your event. Press Ctrl+C to stop. To type-check and build the production frontend, run `npm run build`.

### How it runs

React and TypeScript power the installable web app. The Node.js API checks event membership and role on every operational command. Hosted events use MongoDB transactions so a task change, its history and its notifications commit together. WebSocket messages tell connected devices when to refresh their role-specific view.

The deployment runs one application instance. Moving to multiple instances would require sharing live-update notifications across servers. The organiser’s attendee-request counts come from saved event records and can be used during a pilot to see how much visitor work remains open at closing time.

[Architecture](docs/ARCHITECTURE.md) · [Deployment](docs/DEPLOYMENT.md) · [API](docs/API.md) · [Mobile installation](docs/PWA.md)
