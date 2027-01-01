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

### Application redesign and deployment

The Japa Log interface was redesigned and the updated application was deployed directly to Cloudflare. The deployment completed successfully.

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

### Data continuity

The existing Japa Log data was important throughout the redesign and deployment. The application was to retain its existing D1 database and binding. The deployment record confirms that the D1 binding remained unchanged; it should not be interpreted as an independent audit of every stored record.

### Status at the end of 1 January 2027

The redesigned Japa Log application had been deployed successfully to the `om` Worker, the initial password setup endpoint had returned success after the PBKDF2 configuration adjustment, and the expected Worker address was `https://om.titodutta.workers.dev`. The existing D1 binding remained in place.
