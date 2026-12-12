# ValoraLocal

ValoraLocal is a web application for collecting customer feedback. A business shares a survey link or QR code, customers submit feedback, and an authorized dashboard summarizes the responses.

## How it fits together

- The Next.js application provides the survey, dashboard, and subscription screens.
- Firebase and Firestore hold application data. The repository includes Firestore rules and separate Firebase client and server code.
- Server-side integrations handle payment and subscription events from Mercado Pago and PayPal.

## Project structure

| Directory | Responsibility |
| --- | --- |
| [`app/`](app/) | Survey pages, dashboard, and Next.js endpoints. |
| [`firebase/`](firebase/) | Firebase initialization and application integration. |
| [`components/`](components/) | Shared user interface and feedback flows. |
| [`firestore.rules`](firestore.rules) | Firestore access rules. |

## Development

The dependency lockfile supports `npm ci`, and the project defines `npm run dev`, `npm run build`, and `npm run lint`. For end-to-end development, configure a separate Firebase project and test credentials for whichever payment integrations are being exercised. The old demo URL is currently unavailable.
