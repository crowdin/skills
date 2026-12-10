# Server-side apps

A server-side app is a Crowdin app with server-side code: a small program on `@crowdin/app-project-module` that Crowdin hosts for the user, with its own address, its own database and its own Crowdin token. Nobody operates a server and there is no cloud account to set up.

The run is the one in [SKILL.md](../SKILL.md): the same questions, the same brief and go-ahead, the same [build sequence](../SKILL.md#the-build-sequence) and commands. This page has only what differs.

## What it costs the user

Say this in the brief, in plain words, before the go-ahead:

- **They add a scope outside `project` to the app's OAuth app in Crowdin** before the app declares it. Crowdin Storage's `application.storage` is one.
- **On Crowdin Enterprise it takes an organization admin** to create, publish and install the app and to read its logs. If the user is not one, the admin runs the session, or you deliver [the part that works](../SKILL.md#when-the-platform-says-no) without a server.
- **Whatever the app calls has to answer from the internet.** It runs at Crowdin, not in their network. When it calls a system of theirs, ask whether that system is reachable from the internet before the brief.
- **Some apps have no page to open at the end.** An MT engine, a file format or a webhook has none: the handover is where to look and one action to try.

The app's settings are under the profile picture, **Settings**, **Apps** on crowdin.com and under **Organization Settings**, **Apps** on Enterprise.

## The build sequence

| Step | In a server-side app |
|---|---|
| 1. Scaffold | `--template server-side-base`, with a timeout of ten minutes: `create` also deploys the sample app, and installs nothing in Crowdin. Then read the `CLAUDE.md` in the folder: it is the authority on the folder's commands and files. |
| 2. Placement, 3. UI, 4. Logo | [Write the app](#write-the-app) in `src/index.ts`, and the page of a module as [a page in `ui`](#a-page-in-ui). The logo is `public/logo.png`. Then rewrite `README.md` and "What this app is" in the folder's `CLAUDE.md`, which the next session in the folder reads first: done when both name every module of `src/index.ts` and neither names the sample engine |
| 5. Green gate | `pnpm typecheck` and `manifest validate`, which here checks `scopes` in `src/index.ts` against the Crowdin API calls |
| 6. Publish | The same command. The first publish installs the app in Crowdin. Then fetch `/manifest.json` at the `APP_BASE_URL` of `.env`: it has to list the modules and scopes you wrote. When a later change touches the modules or scopes, run `uninstall` before that publish, which then installs the app again: without it Crowdin keeps the old ones. `uninstall` also removes what the user set up for the app in Crowdin, such as who can use it, so tell them first and do step 7 again |
| 7. Visibility | The same commands, once `publish` has installed the app: `permissions set`, then `permissions get`. Before the first publish they answer that the app is not installed yet |
| 8. Open it, and look | `preview` for a module with a page. For a module Crowdin calls, tell the user where it now appears, ask for the one action that exercises it, and read `logs`. Until the logs show that request succeeding, say that it is unverified |

A command that stops says why and what to do next: follow that message. After `create` has registered the app the folder stays, and the way on is `publish` in it; `create` again would register a second app.

## Write the app

`src/index.ts` is the whole app: one configuration object, and modules are properties of it. For what exists, find the module and its configuration key in the [module reference](https://crowdin.github.io/app-project-module/modules/), read the page it links to, and take the exact fields from the type of its key in `ClientConfig`, in `node_modules/@crowdin/app-project-module/out/types.d.ts`. They also teach people to host an app themselves; take the code and skip the hosting, because the database, the file storage, the schedule and the deploy are Crowdin's here.

What the docs do not tell you:

- **The scaffold is a sample machine translation engine**, whatever the brief is. Replace its modules with the modules of the brief, and keep them only when an engine is what they asked for.
- **Give `name` and `description` the human label.** They are what people see in Crowdin. `create` wrote the folder's name into `name`, and `description` still describes the sample engine.
- **Narrow `scopes` to what the code calls.** An app that only answers Crowdin's calls ends with `scopes: []`.
- **Call Crowdin through the methods of the API client**, such as `client.tasksApi.addTask(...)`. `manifest validate` checks `scopes` against those calls and does not see a request sent by its path. When a response has a field that its type lacks, cast the response and keep the call.
- **A Crowdin Storage key holds only `a-z`, `A-Z`, `0-9`, `:`, `.`, `_` and `-`.**
- **A third-party key never goes into chat or into the source.** Do not accept it when offered. Give the app a settings form the SDK renders, with the password widget on that field, and tell the user where they will type the key. The scaffold's settings page is in the Resources of their profile on crowdin.com and in the organization menu on Enterprise.
- **An email goes through a mail service of theirs.** The app has none of its own. Before the brief promises one, settle which service sends it and whose key that takes; the key goes in the settings form.
- **Keep what the app remembers with `metadataStore`, before any table of your own.** Import it from `@crowdin/app-project-module`: it works in a module's callback and in `setup` alike. `metadataStore.saveMetadata({ id, metadata, crowdinId })` saves a JSON value under `id`, `getMetadata(id)` reads it and `deleteMetadata(id)` removes it, with nothing to create first. That holds the settings of a page of your own, the state of a scheduled job, a cached list. Every organization that has the app shares the ids, so put the organization in each one, as in `` `settings-${crowdinId}` ``: `crowdinId` is `crowdinContext.crowdinId` in a route, `credentials.id` in `crowdinApp.forEachCrowdinConnection`, and `String(webhookContext.domain || webhookContext.organizationId)` in a webhook callback.
- **Saved form data is in the same store**, under `form-data-<organization id>`, with `-<project id>` appended for a module that lives in a project, both numeric: `metadataStore.getMetadata` reads it.
- **A table of your own is for data that one value under an id does not fit**: many rows that the app looks up by a field, sorts, pages through or counts, or a row that two requests may change at the same moment. A queue, a log and a history are examples. Declare it in the configuration as `customTables: { schema: {}, d1Migrations: [{ name: "create_log", run: async (db) => { await db.$client.prepare("CREATE TABLE ...").run(); } }] }`, which creates it once, and query it through `env.DB`, with the `env` that `setup` receives.
- **Declare events in `webhooks` and let Crowdin subscribe.** Each `webhooks` entry is a module of the app. A webhook made through the API or in a project's settings is refused by the app. Events come from every project the app can reach, so "only in our mobile project" is a filter in the callback. Crowdin sends an event once and waits 30 seconds for the answer, so for long work the callback saves what the event needs and a scheduled job does the rest. Log each event's name and project as the callback's first statement: `logs` shows a request only as one line with its status.
- **For string-based projects, set `stringBasedAvailable: true` in the configuration**, next to `scopes`, not in a module. Without it the app is missing from those projects, with no error anywhere.
- **It is still a server with limits.** A request or a scheduled run gets 30 seconds of CPU time, and a scheduled job runs once a minute at most, on UTC time.

## A page in `ui`

A module with a page, such as a project tool, a menu page or an editor panel, gets a React page written as [step 3](../SKILL.md#3-write-the-ui) says, with the components of [the UI kit](sdk.md#the-ui-kit). These are the differences:

- **The page is the default export of `ui/<name>.tsx`**, the name in lowercase letters, digits and hyphens. Shared components go in a folder of `ui`. The module takes the page as `uiPath: "ui/<name>"`, and `build` and `publish` build it: there is no `src/index.tsx` and no `prepare*` call.
- **`useCrowdinContext`, `useTheme`, `useCrowdinEvent` and `appFetch` come from `@crowdin/app-project-module/ui`.** There is no `AppUiProvider` and no `resize()`, and of `@crowdin/serverless-apps-sdk` only the `ui` components work here.
- **Data comes from routes of the app**, in the `setup` option. The page calls one with `appFetch("/api/<route>")`. One middleware checks the caller for every route under `/api`, and one handler after the routes answers for a route that throws:

  ```ts
  // in setup: ({ app, crowdinApp }) => { ... }
  // import type { CrowdinClientRequest } from "@crowdin/app-project-module";
  // import type { NextFunction, Request, Response } from "express";
  app.use("/api", crowdinApp.jwtMiddleware({ moduleKey: crowdinApp.getModuleKeys("projectTools") }));

  // a cast written inside a route does not compile when the path has a parameter
  const caller = (req: Request) => req as CrowdinClientRequest;

  app.get("/api/progress", async (req, res) => {
    const { crowdinContext, getClient } = caller(req);
    const client = await getClient();
    // crowdinContext.crowdinId is the organization;
    // crowdinContext.jwtPayload.context has project_id and user_id
    res.json(/* ... */);
  });

  app.use("/api", (error: unknown, _req: Request, res: Response, _next: NextFunction) => {
    console.error(error);
    res.status(500).json({ error: "Something went wrong" });
  });
  ```

  `moduleKey` names the modules whose pages may call the routes: `crowdinApp.getModuleKeys("<option>")` gives the keys of the modules under that option of the configuration, such as `"editorRightPanel"`, and a list of several options' keys lets the pages of all of them in. The middleware answers `403` itself when the JWT is missing, expired or from another module, so a route has no check and no `try` of its own: it catches only an error that the page explains to the user. The page makes no Crowdin API call of its own and has no Crowdin Storage.
- **An editor panel learns the string from `useCrowdinEvent("string.change", handler)`.** The event comes when the user moves to a string, not when the panel opens: until then the panel shows a line that asks them to pick one.
- **The text has no translation catalogs.** Write it without Lingui macros.
- **A settings form, and any field that takes a key, stays a form the SDK draws**, as the rule for a third-party key above says.

## Afterwards

| They say | Do |
|---|---|
| "Change how it works" | Edit, then steps 5, 6 and 8 again: a green publish is not the change working |
| "Reinstall it", "I uninstalled it" | `publish` in the app's folder installs an app that is not in Crowdin; for a reinstall, `uninstall` first. `install <file>` and `create` register a second app |
| "Let me try changes without publishing each one" | `pnpm dev`, in a terminal that stays open: it never ends by itself. Tell them first that Crowdin then has a second app with the same name, the local one, whose identifier ends with `-dev`, and that stopping `dev` removes it with what they set up for it. A change of `src` restarts it, a change of modules or scopes installs it again with no `uninstall`, a change in `ui` needs a reload of the page. Scheduled work does not run locally. The first run creates an OAuth app `<name> (dev)` and writes its two credentials to `.dev.vars`: never print them. The change is finished with steps 5, 6 and 8 all the same |
| "It does nothing", "it shows an error" | `logs --minutes <n> --search <text>` first. No line for their action means Crowdin sent nothing. When a change of modules or scopes was published without `uninstall`, Crowdin still has the old ones: step 6 |
