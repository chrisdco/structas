# Smart Structuring

Photos of handwritten records in, clean tables out. A team project from March 2025, kept here as it was.

[See the site](https://structas.vercel.app)

![The Smart Structuring home page: "Handwritten to High-Impact"](docs/home.webp)

## What it did

- **Read documents.** Upload photos of prescriptions, get the fields back as a table, and download a CSV.
- **Answer questions about the data.** Chat pages passed each question to Informatica workflows, including one over Salesforce.
- **Move the data on.** A dashboard linked to the Informatica tools that loaded it into Salesforce and Snowflake.

## How it fitted together

```
Next.js app ──► FastAPI service ──► Gemini reads the image ──► fields as JSON ──► table and CSV
     │
     └────────► Informatica workflows ──► web search, Salesforce
```

This repository is the Next.js app. The FastAPI service was a separate, private repository. Sign-in is Kinde.

## Where it stands

Not maintained. The home page works. The chat no longer does, because the Informatica workspace behind it no longer answers. There are no tests.

If I built it again, I would check every extracted field against a schema, show how sure the model was, and have a person confirm anything medical before it is saved.

## Run it

```bash
npm install --legacy-peer-deps
npm run dev
```

The flag is needed because some packages have moved on since 2025. Signing in needs Kinde keys, and image upload needs `NEXT_PUBLIC_FASTAPI_API_URL`.

## Credits

Built by Team Winged. The landing page is based on [Launch UI](https://launchuicomponents.com) by Mikołaj Dobrucki, whose commits are in this history, and is used under the [MIT licence](LICENSE.md).
