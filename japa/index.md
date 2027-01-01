# Japa Log development notes

These notes record the development of the Japa Log application. The project began before this learning repository existed, so the August 2026 work is being documented retrospectively. The entries distinguish early plans from the architecture and changes that were subsequently carried forward.

## August 2026 — Initial design and development

The Japa Log project was first discussed on 3 August 2026. The aim was to create a browser-based application for recording Japa practice, with a structured log and useful statistics.

### Initial requirements and data model

The first design explored Google Apps Script with Google Sheets as the storage layer. The proposed application included:

- A date and time for each Japa entry, defaulting to the current date and time.
- A rounds field and a count-per-round field, with the total count calculated automatically.
- An optional notes field.
- Validation before saving and protection against accidental duplicate submissions.
- A dashboard showing practice totals and summaries.
- Monthly records, with a separate sheet for each month using a `YYYY-MM` naming convention.

The proposed monthly sheet columns were:

| Column | Purpose |
|---|---|
| Entry ID | Unique identifier for the entry |
| Date | Date of the Japa session |
| Time | Time of the session |
| Rounds | Number of rounds |
| Count per Round | Count in each round |
| Total Count | Calculated or recorded total |
| Notes | Optional notes |
| Saved Timestamp | Time at which the entry was saved |

The early feature discussion also covered password-based access, session handling, dashboard statistics, CSV export, settings and a responsive interface. These were design proposals at that stage, not all independently verified as implemented features.

### Change of architecture

The initial direction was reconsidered during the same discussion. The project moved away from the Apps Script and Google Sheets approach towards a Cloudflare Worker with a D1 database for longer-term use.

The application was organised locally under:

`~/Projects/om/`

The subsequent project structure included:

- `public/index.html`
- `public/style.css`
- `public/app.js`
- `src/index.js`
- `schema.sql`
- `package.json`
- Wrangler configuration for the Worker and D1 binding.

The Worker was named `om`, and the D1 database was named `om-db`. The browser interface used the files in the `public` directory, while `src/index.js` handled the Worker-side application logic.

The early discussion included a period of uncertainty about whether the application should remain entirely browser-based and whether Apps Script or Cloudflare was the better fit. The Cloudflare Worker and D1 architecture became the basis of the application that continued to be developed.

### Retrospective note

The August work established the application's purpose, entry model and initial architecture. It is important not to describe every item in the early feature proposal as a completed feature. The project subsequently evolved, and later changes are recorded separately below.

## 1 January 2027 — Authentication adjustment and application redesign

Work continued on the existing Cloudflare-based Japa Log application on 1 January 2027. The application was deployed as the Cloudflare Worker `om`, with the D1 database `om-db` and static assets `index.html`, `app.js` and `style.css`.

### Authentication configuration

An authentication setup issue was investigated. In `src/index.js`, the PBKDF2 iteration value was changed from `120000` to `100000`. The Worker was redeployed, after which the initial password setup endpoint returned a successful response:

```json
{"success":true,"message":"Initial password configured."}
```

This records the configuration change and the successful setup response; it does not by itself establish anything about the application's overall security beyond that specific operation.

### Application redesign and initial deployment

The Japa Log interface was redesigned and the updated application was deployed directly to Cloudflare. The initial deployment completed successfully.

The deployment reported:

- Worker: `om`
- Worker version: `34b6ca89-e3a4-44d5-895f-8e695660f475`
- Uploaded bundle: approximately 57.01 KiB
- D1 binding: unchanged

The D1 database binding was retained during deployment. The application continued to use the existing database rather than creating a replacement database.

### Workers.dev address change

The Cloudflare Workers.dev account subdomain was changed from `trulytito` to `titodutta`. As a result, the expected Japa Log address became:

`https://om.titodutta.workers.dev`

This was an account-subdomain change affecting the Worker URL, not a change to the Japa Log database.

### Multi-user architecture and Hindi removal

The application was extended from a single-user system to a multi-user system, while retaining the existing administrator account and historical records.

Hindi support was removed. English and Bengali were retained. Existing Hindi language preferences are migrated to English, and the backend accepts only English and Bengali.

The multi-user implementation included:

- A `users` table and a `user_settings` table.
- A `user_id` ownership field for Japa entries and login sessions, with indexes.
- An additive migration that checks the existing schema before adding missing columns.
- Migration of the existing password hash to a user named `admin`, with the administrator role, without replacing the password hash.
- Assignment of existing Japa entries and sessions to the administrator where their new `user_id` is null.
- Per-user settings and independent sessions.
- Server-side role-based access control and data isolation.
- Administrator-only user-management endpoints and interface.
- Guest-scoped entries, statistics, preferences, exports and restore operations.

The administrator username is now `admin`; the existing password is retained. No guest account was hardcoded or automatically created. The administrator is expected to create guest accounts through the new Users section.

### Administrator control panel

An administrator-only **Users** tab was added. It provides the ability to:

- Create guest accounts with a username and initial password.
- View registered accounts and their status.
- View a user's statistics and history.
- Reset a guest password.
- Activate or deactivate an account.
- Delete a guest account with safeguards and a confirmation step.

The implementation supports additional guest accounts beyond the first one. There is no fixed two-account limit. Guests cannot create accounts or access administrator functions. Their records and statistics are restricted to their own account by server-side checks.

The administrator can switch the Entries and Statistics views between their own account, combined records for all users, and an individual guest account. The default view remains the administrator's own account.

### Local testing and migration verification

Before production deployment, the implementation was tested locally.

The reported checks included:

- JavaScript syntax checks passed.
- Hindi removal audit found no remaining Devanagari characters, Hindi labels or Hindi dictionary entries in the frontend.
- English and Bengali translation coverage passed for all 176 DOM translation keys.
- HTML ID and form-balance checks passed.
- The Wrangler dry run bundled successfully and showed the existing `om-db` D1 binding.
- Vitest reported 2 test files and 8 of 8 tests passing.

The migration test simulated an existing single-user database. It verified preservation of the existing password hash, active session, historical entry identifiers and values, timestamps, statistics and preferences, while assigning existing records to the administrator. These were local test results, not a substitute for checking the live production data after deployment.

### Production deployment

The multi-user version was deployed manually using:

```bash
npx wrangler deploy
```

The successful deployment reported:

- Worker: `om`
- Current deployed version: `4a8419a6-7aea-4d75-b596-d53b7465489f`
- Four static assets uploaded: `i18n.js`, `app.js`, `style.css` and `index.html`
- D1 binding: `om-db`
- Worker URL: `https://om.titodutta.workers.dev`

The deployment retained the existing D1 binding. The migration was designed to run automatically through `ensureSchema()` on the first Worker request after deployment. No guest account was created automatically.

### Post-deployment administrator verification

After deployment, the administrator opened the application. The existing browser session logged in automatically, so the new username was not immediately apparent. The administrator username is `admin`; the existing password remains unchanged. The username was then identified for updating the saved Google Password Manager entry.

The new **User Management** panel was visible. Its Registered Accounts section showed the administrator account with the following live figures:

| Item | Value shown |
|---|---:|
| Username | `admin` |
| Role | Admin |
| Status | Active |
| Total Japa count | 93,964 |
| Entries | 68 |
| Practised days | 28 |
| Last entry | 1 January 2027 |

This confirmed that the administrator account was visible in the new control panel and that the displayed historical Japa totals and entry count were present after deployment. The administrator had not yet created a guest account at the time of this check.

### Data continuity and safeguards

The existing production D1 database was retained. The implementation was designed to add user ownership without changing historical Japa values, dates, times, notes, identifiers or creation timestamps. The local migration test verified this behaviour against a simulated legacy database.

The production deployment output confirmed that the Worker continued to use the `om-db` binding. The post-deployment Users panel displayed 68 administrator entries and a total count of 93,964. No independent full database comparison was performed after deployment, so the panel figures should be understood as the live application figures observed during verification.

### Status at the end of 1 January 2027

The Japa Log multi-user upgrade was deployed successfully. Hindi was removed, English and Bengali were retained, and the administrator account was migrated as `admin` with its existing password hash. The administrator-only Users panel was visible and showed 93,964 Japa counts, 68 entries and 28 practised days, with the last entry dated 1 January 2027.

No guest account had yet been created. The administrator can create the first guest account from **Users → Create Guest Account**. The application remains on the existing Cloudflare Worker `om` and D1 database `om-db`.
