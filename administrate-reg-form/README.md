
# Administrate Public Registration Form (Dynamic URLs)

Minimal Netlify site that serves one page for any event, e.g.
- `/e/MY-EVENT-CODE`
- `/?id=EVENT_ID`

## What it does
- Loads event details by **code** (or **id**).
- Renders a simple form.
- On submit, finds/creates a **Contact** and registers it to the event using **GraphQL**.
- Never exposes your API token in the browser.

## Deploy (UI-only, no CLI)
1. Create a new **GitHub** repo and upload this folder as-is.
2. In **Netlify**:
   - New site from Git → pick your repo.
   - Build command: _none_ (leave empty).
   - Publish directory: `public`
   - Functions directory: `netlify/functions`
3. In Netlify → **Site settings → Environment variables**, add:
   - `ADMINISTRATE_GRAPHQL_ENDPOINT` e.g. `https://<tenant>.getadministrate.com/graphql`
   - `ADMINISTRATE_API_TOKEN` (Bearer token)
   - `ALLOWED_ORIGIN` (for CORS), e.g. `*` while testing
   - `DEFAULT_ACCOUNT_ID` (Account to attach new Contacts to; optional but recommended)
4. Deploy. Your live URL will look like `https://<random>.netlify.app` (add a custom domain later).

## Usage
- Visit `https://<your-site>/e/<EVENT_CODE>` to load an event.
- Or `https://<your-site>/?id=<EVENT_ID>`.
- Fill the form and submit. A success message appears if registration worked.

## Where to edit GraphQL fields
- `netlify/functions/event.js` → event query fields.
- `netlify/functions/register.js` → contact queries + registration mutation.

## Docs
- Register learners on an event: `event.registerContacts` (Core API)
  https://developer.getadministrate.com/docs/core/Training/events.md
- Create a contact: `contact.create` (Core API)
  https://developer.getadministrate.com/docs/core/CRM/contacts.md
