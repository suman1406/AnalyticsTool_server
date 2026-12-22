# Analytics Tool — API

The backend for a social-data analytics dashboard. It exposes Express routes for analysis over MongoDB-backed datasets, with separate modules for authentication, statistical summaries and natural-language processing. The companion web app is [Analytics Frontend](https://github.com/suman1406/Analytics_frontend).

## Scope and architecture

- Express JSON API: `server.js` mounts authentication, users, summary, analysis, sentiment, topic modelling, hashtags, demographics and advanced analytics routes under `/api`.
- Controllers under `controllers/` separate analysis and aggregation concerns.
- `models/` defines MongoDB/Mongoose dataset models, including public social-media sentiment and location-oriented datasets.
- NLP and statistics dependencies include Natural, TF-IDF, VADER/sentiment, stopword, LDA, k-means and regression utilities.
- Authentication-related middleware and email templates support user workflows; verify deployment settings before relying on them.

## Local setup

```bash
npm install
npm run dev
```

Set `MONGO_URI` to a local/authorized MongoDB instance and `PORT` if needed. Inspect `config/db.js`, authentication middleware and `mail/` for any other environment configuration; use local, untracked configuration and synthetic test users. Existing dataset-specific queries require the corresponding collections and data to be supplied.

```bash
npm start
npm test
```

The test script runs Jest with coverage; source test modules cover analysis, aggregation, clustering, demographics, hashtags, sentiment and advanced operations. Test execution and coverage figures have not been asserted here.

## Limitations

This is a project API, not a production-ready analytics service. Availability, dataset licensing, privacy, data quality, authentication hardening and rate limiting must be reviewed before public use. Sentiment and topic outputs are statistical estimates rather than factual assessments of individuals.
