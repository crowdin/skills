# Server-side apps

A server-side app is a Crowdin app with server-side code: a small program on `@crowdin/app-project-module` that Crowdin hosts for the user, with its own address, its own database and its own Crowdin token. Nobody operates a server and there is no cloud account to set up.

The run is the one in [SKILL.md](../SKILL.md): the same questions, the same brief and go-ahead, the same [build sequence](../SKILL.md#the-build-sequence) and commands. This page has only what differs.

## What it costs the user

Say this in the brief, in plain words, before the go-ahead:

- **They apply an update in the app's settings in Crowdin** when a publish after the first changes its modules or scopes.
- **They add a scope outside `project` to the app's OAuth app in Crowdin** before the app declares it. Crowdin Storage's `application.storage` is one.
- **On Crowdin Enterprise it takes an organization admin** to create, publish and install the app and to read its logs. If the user is not one, the admin runs the session, or you deliver [the part that works](../SKILL.md#when-the-platform-says-no) without a server.
- **Whatever the app calls has to answer from the internet.** It runs at Crowdin, not in their network. When it calls a system of theirs, ask whether that system is reachable from the internet before the brief.
- **Some apps have no page to open at the end.** An MT engine, a file format or a webhook has none: the handover is where to look and one action to try.

The app's settings are under the profile picture, **Settings**, **Apps** on crowdin.com and under **Organization Settings**, **Apps** on Enterprise.

## The build sequence

| Step | In a server-side app |
|---|---|
| 1. Scaffold | `--template server-side-base`, with a timeout of ten minutes: `create` also deploys the sample app, and installs nothing in Crowdin. Then read the `CLAUDE.md` in the folder: it is the authority on the folder's commands and files. |
| 2. Placement, 3. UI, 4. Logo | [Write the app](#write-the-app) in `src/index.ts`. The logo is `public/logo.png` |
| 5. Green gate | `pnpm typecheck` and `manifest validate`, which here checks `scopes` in `src/index.ts` against the Crowdin API calls |
| 6. Publish | The same command. The first publish installs the app in Crowdin, and a refusal there is Crowdin's verdict on the modules you wrote: fix what it names and publish again. Then fetch `/manifest.json` at the `APP_BASE_URL` of `.env`: it has to list the modules and scopes you wrote, and can take a minute to change. When a later publish changed them, the user applies the update |
| 7. Visibility | `list --json` reports no permissions for a server-side app: for a wider audience, walk the user to the app's settings |
| 8. Open it, and look | `preview` for a module with a page. For a module Crowdin calls, tell the user where it now appears, ask for the one action that exercises it, and read `logs`. Until the logs show that request succeeding, say that it is unverified |

A command that stops says why and what to do next: follow that message. After `create` has registered the app the folder stays, and the way on is `publish` in it; `create` again would register a second app.

## Write the app

`src/index.ts` is the whole app: one configuration object, and modules are properties of it. For what exists, read the page of the module in the [SDK docs](https://crowdin.github.io/app-project-module/modules/), and take the exact fields from the types in `node_modules/@crowdin/app-project-module/out/modules/`. The docs as one text file are too long for one fetch. They also teach people to host an app themselves; take the code and skip the hosting, because the database, the file storage, the schedule and the deploy are Crowdin's here.

What the docs do not tell you:

- **The scaffold is a sample machine translation engine**, whatever the brief is. Replace its modules with the modules of the brief, and keep them only when an engine is what they asked for.
- **Give `name` and `description` the human label.** They are what people see in Crowdin. `create` wrote the folder's name into `name`, and `description` still describes the sample engine.
- **Narrow `scopes` to what the code calls.** An app that only answers Crowdin's calls ends with `scopes: []`.
- **A page of your own passes the token on.** Crowdin opens the page with `?jwtToken=<token>`. The page reads that parameter and sends it on every request to the app's routes, as `?jwtToken=` or as `Authorization: Bearer`. The route calls `crowdinApp.establishCrowdinConnection({ authRequest: req, moduleKey })`, which finds the token in either place.
- **A Crowdin Storage key holds only `a-z`, `A-Z`, `0-9`, `:`, `.`, `_` and `-`.** A date goes in as `toISOString()`, never with a `+`.
- **A third-party key never goes into chat or into the source.** Do not accept it when offered. Give the app a settings form the SDK renders, with the password widget on that field, and tell the user where they will type the key. The scaffold's settings page is in the Resources of their profile on crowdin.com and in the organization menu on Enterprise.
- **An email goes through a mail service of theirs.** The app has none of its own. Before the brief promises one, settle which service sends it and whose key that takes; the key goes in the settings form.
- **Read saved form data under the right key**: `form-data-<organization id>`, with `-<project id>` appended for a module that lives in a project, both numeric. `crowdinApp.getMetadata` reads it, and the `setup` option of `createCloudflareWorker` hands a callback `crowdinApp`.
- **Declare events in `webhooks` and let Crowdin subscribe.** Each `webhooks` entry is a module of the app, so a new event is an update the user applies. A webhook made through the API or in a project's settings is refused by the app. Events come from every project the app can reach, so "only in our mobile project" is a filter in the callback. Crowdin sends an event once and waits 30 seconds for the answer, so for long work the callback saves what the event needs and a scheduled job does the rest. Log each event's name and project as the callback's first statement: `logs` shows a request only as one line with its status.
- **It is still a server with limits.** A request or a scheduled run gets 30 seconds of CPU time, and a scheduled job runs once a minute at most, on UTC time.

## Afterwards

| They say | Do |
|---|---|
| "Change how it works" | Edit, then steps 5, 6 and 8 again: a green publish is not the change working |
| "Reinstall it", "I uninstalled it" | `publish` in the app's folder: it installs the app again. Never `install <file>` without `--into`, and never `create`: each registers a second app |
| "It does nothing", "it shows an error" | `logs --minutes <n> --search <text>` first. No line for their action means Crowdin sent nothing: most often the update was not applied in the app's settings |
