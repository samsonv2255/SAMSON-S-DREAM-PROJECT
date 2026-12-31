# PrivacyLens 🔎

**Understand how websites track your online activity.** PrivacyLens is an open-source privacy-awareness tool with a React dashboard, a Node.js analysis API, and a Chrome Manifest V3 extension that observes third-party requests in the current tab.

![PrivacyLens](https://img.shields.io/badge/license-MIT-blue.svg) ![Node](https://img.shields.io/badge/Node.js-18%2B-green) ![React](https://img.shields.io/badge/React-18-61dafb)

## Features

- **Tracker detection:** recognizes a maintained list of common analytics, advertising, marketing and session-recording domains.
- **Third-party resource discovery:** extracts external script, iframe, image, source and stylesheet URLs from the initial HTML response.
- **Cookie review:** inspects `Set-Cookie` headers for `Secure`, `HttpOnly` and `SameSite` attributes.
- **Security headers:** checks for Content-Security-Policy, Strict-Transport-Security, X-Content-Type-Options, Referrer-Policy and Permissions-Policy.
- **Privacy risk score:** a transparent heuristic score from 0–100, with an explanation and recommendations.
- **Chrome extension:** observes third-party web requests for the active tab and labels known tracker domains. It keeps observed data in temporary extension session storage and does not transmit it to a server.
- **Modern dashboard:** responsive interface with scan summary, risk gauge, connection breakdown and detailed report tabs.

## Architecture

```text
privacylens/
├── client/                 # React + Vite dashboard
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       └── style.css
├── server/                 # Express analysis API
│   └── index.js
├── extension/              # Chrome Manifest V3 extension
│   ├── manifest.json
│   ├── background.js
│   ├── popup.html
│   ├── popup.css
│   └── popup.js
├── .env.example
├── .gitignore
├── LICENSE
├── package.json
└── README.md
```

## Requirements

- Node.js 18 or newer (Node.js 20 LTS recommended)
- npm
- Chrome or Chromium-based browser for the optional extension

## Run locally

1. Clone the repository and enter its folder:

   ```bash
   git clone https://github.com/YOUR_USERNAME/privacylens.git
   cd privacylens
   ```

2. Install root dependencies and frontend dependencies:

   ```bash
   npm install
   npm --prefix client install
   ```

3. (Optional) Copy `.env.example` to `.env` and adjust the port or allowed frontend origin. Defaults work locally.

4. Start the API and frontend together:

   ```bash
   npm run dev
   ```

5. Open **http://localhost:5173**. The API runs at **http://localhost:4000**.

To run separately:

```bash
npm run server
npm run client
```

To create a production frontend build:

```bash
npm --prefix client run build
```

The API can be started with `npm start` after dependencies have been installed.

## Install the Chrome extension

1. Start Chrome and open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Select **Load unpacked**.
4. Choose this repository's `extension/` directory.
5. Open a website in a new tab, reload it, then click the PrivacyLens extension icon.

The extension observes HTTP(S) requests from tabs and displays external hostnames. It uses broad host access so it can observe requests across websites. Chrome will show the associated permission warning. The extension does not block requests, inspect page text, or send browsing data to the API. Its session data is temporary and is cleared when a tab is closed or navigated.

## API

### `GET /api/health`

Returns a basic service health response.

### `POST /api/analyze`

Request:

```json
{
  "url": "https://example.com"
}
```

Returns a JSON report containing `riskScore`, `riskLevel`, summary counts, recognized trackers, third-party domains, cookie attributes, missing security headers, suspicious URL keyword signals, recommendations and limitations.

## How the risk score works

The score is a deliberately simple heuristic, not a standardized security rating. It adds capped points for recognized trackers, additional third-party domains, cookies missing selected attributes, lack of HTTPS, missing response security headers and tracking-related URL keywords. The final score is clamped to 0–100. The scoring function is in `server/index.js` (`scoreReport`) and can be improved through community discussion and tests.

## Important limitations and safety notes

- The API performs a **static first-response HTML inspection**. It does not run the website's JavaScript, emulate a browser, or see all network activity generated after page load.
- The extension observes browser network requests for the current tab, which is more useful for runtime visibility, but does not currently export or merge those events into the dashboard report.
- The API only sees cookies exposed in the initial response's `Set-Cookie` headers. It does not inspect browser cookie storage or JavaScript-created cookies.
- Tracker identification uses a small, explicit domain list. Unknown trackers and first-party tracking endpoints may not be recognized. Keyword matches are only signals, not proof of malicious behavior.
- A risk score is not a privacy certification, legal assessment, penetration test or complete security audit.
- The API includes basic DNS checks to reject local/private-network targets, rate limiting, response-size truncation and request timeouts. Do not expose an unauthenticated analysis service publicly without additional abuse controls, network egress restrictions and monitoring. DNS rebinding and other SSRF risks require further hardening for public deployment.
- Website analysis requests are made by the server to the submitted public URL. Only analyze sites you are authorized to inspect.

## Contributing

Issues and pull requests are welcome. Useful contributions include expanding and validating the tracker catalog, improving public-suffix handling in the extension, adding automated tests, and refining the scoring model with documented rationale. Please avoid collecting or uploading users' browsing history.

## License

MIT. See [LICENSE](LICENSE).
