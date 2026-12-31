# Power System Experts

A server-rendered portfolio and content-management website for **Power System Experts**, built by **Muhammad Zahir**. The project brings together a public consultancy website, Markdown-powered articles, and a protected admin area for managing the site's content.

## Project overview

Visitors can explore the consultancy's power-system services, read articles, and use the contact page. Administrators can sign in to a dashboard to manage articles, client entries, and admin accounts. Pages are rendered with EJS and styled with Tailwind CSS.

### Professional highlights

- Built a full-stack Node.js application with server-rendered pages and MongoDB-backed content.
- Implemented cookie-based JWT authentication and password hashing for admin access.
- Added a Markdown article workflow with generated slugs and sanitized HTML.
- Connected a browser-based contact form through EmailJS.
- Added responsive navigation, scroll-triggered effects, and homepage search/social metadata.

## Tech stack

| Area | Technologies |
| --- | --- |
| Runtime and modules | Node.js, npm, ES modules |
| Web application | Express 4, EJS |
| Data | MongoDB, Mongoose |
| Styling | Tailwind CSS 3 |
| Admin security | JSON Web Tokens (`jsonwebtoken`), cookies (`cookie-parser`), `bcryptjs` |
| Articles | `marked`, DOMPurify, `jsdom`, `slugify` |
| Middleware and configuration | `method-override`, `dotenv` |
| Contact form | EmailJS browser SDK |
| Development server | `nodemon` |

## Features

- **Public website:** homepage with consultancy overview, services, mission, vision, team, and client information.
- **Service pages:** detailed pages for Power System Planning, Grid Interconnection, Protection and Control, Operational Studies, Capacity Building and Training, and Substation Design.
- **Articles and Markdown blog:** article listing and individual pages; Markdown is rendered, sanitized, and assigned a URL slug from its title.
- **Admin authentication and dashboard:** admin sign-in, JWT stored in a cookie, and protected management pages.
- **Content management:** create, edit, and delete articles; add and remove client entries; create and remove admin accounts.
- **Contact form:** name, email, and message fields sent through the EmailJS browser integration. Replace the EmailJS account credentials and service/template configuration in `public/scripts/message.js` before using your own deployment.
- **Responsive navigation:** desktop links and a toggleable mobile menu.
- **Scroll effects:** sections reveal as they enter the viewport; a back-to-top control is included in the footer.
- **SEO and sharing:** the homepage includes a title, description, keywords, canonical URL, robots directive, Open Graph metadata, and `EngineeringService` JSON-LD. Article pages render their title and publication date.
- **Footer:** location details and LinkedIn and YouTube links.

## Architecture

```text
.
├── config/          MongoDB connection
├── controllers/     Admin, client, and article request handlers
├── middleware/      Authentication and error handling
├── models/          Mongoose admin, client, and article models
├── routes/          Public, admin, article, service, and protected routes
├── public/
│   ├── input.css    Tailwind source stylesheet
│   ├── output.css   Generated stylesheet served by Express
│   └── scripts/     Navigation, animation, contact, and scroll behavior
├── views/           EJS layouts and page templates
├── server.js        Express app setup and route mounting (port 5000)
├── tailwind.config.js
└── package.json
```

### Main routes

| Path | Purpose |
| --- | --- |
| `/` | Public homepage |
| `/services/:name` | Service detail page |
| `/articles/all` | Public article listing |
| `/articles/:slug` | Individual article |
| `/contact_us` | Contact page and form |
| `/admin` | Admin sign-in and first-admin bootstrap |
| `/admin/protected/` | Protected admin dashboard |
| `/admin/protected/*` | Protected article, client, and admin management pages/actions |
| `/protected/*` | Protected management routes also mounted at this path |

## Local setup

### Requirements

- Node.js and npm
- A MongoDB connection string (local or hosted)

### Install and run

1. Install dependencies:

   ```sh
   npm install
   ```

2. Create a `.env` file in the project root and provide the values described below.
3. Start the app:

   ```sh
   npm start
   ```

   The application listens on **port 5000**. Open `http://localhost:5000`.

4. In a separate terminal, compile/watch the Tailwind stylesheet during development:

   ```sh
   npm run tailwind-build
   ```

   This watches `public/input.css` and writes generated styles to `public/output.css`.

### Environment variables

| Variable | Purpose |
| --- | --- |
| `MONGO_URI` | MongoDB connection URI used by Mongoose |
| `JWT_SECRET` | Secret used to sign and verify admin JWTs; use a strong private value |
| `FIRST_ADMIN` | Name for the initial admin account, created when no admins exist |
| `FIRST_ADMIN_PASSWORD` | Password for that initial admin account |
| `NODE_ENV` | Conventional environment setting (for example, `development` or `production`); the current application does not branch on this value |

Keep `.env` and all credentials out of source control. Configure the EmailJS credentials, service, and template in the contact implementation using your own EmailJS account; do not reuse embedded project values.

## Available scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the Express app through `nodemon` |
| `npm run tailwind-build` | Runs the Tailwind CLI in watch mode from `public/input.css` to `public/output.css` |

## Skills demonstrated

- Structuring an Express application with route, controller, model, and middleware layers.
- Building server-rendered interfaces with EJS and responsive utility-first styling.
- Modeling content with MongoDB/Mongoose and implementing CRUD workflows.
- Handling authentication, password hashing, signed tokens, and cookies.
- Processing Markdown safely, generating slugs, and rendering dynamic content.
- Integrating a third-party browser service and managing environment-based configuration.
- Supporting discoverability with semantic page metadata and structured data.

## Deployment notes

This repository is the actual website the company once used, but now the companies official website has been upgraded. It is a production ready application, and was deployed using railway app. A deployment needs a reachable MongoDB instance, securely configured environment variables, and EmailJS credentials/configuration that you control. The server currently uses a fixed port of `5000`; configure the hosting environment to expose that port. Review authentication, cookie settings, validation, and operational safeguards before relying on the application for production use.
