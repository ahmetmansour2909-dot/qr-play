# QR Play Web App

A web application for restaurants that allows customers to play games and answer trivia questions for rewards.

## Features

- QR code scanning to access games
- GDevelop game integration
- Trivia quiz with general knowledge questions
- Reward system with unique codes
- Multi-language support (Arabic, Turkish, English)
- Phone number registration
- Play time limits (1 play every 3 hours)
- Admin panel for reward redemption

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the development server:
   ```bash
   npm run dev
   ```

3. Open your browser and navigate to `http://localhost:3000`

## Netlify Deployment

To deploy to Netlify:

1. Build the project (if using a build process) or prepare the `/public` folder
2. In Netlify, use "Deploy manually" and drag the **contents** of the `/public` folder:
   - `index.html`
   - `trivia.html` 
   - `health.html`
   - `style.css`
   - `app.js`
   - `trivia.js`
   - `i18n.js`
   - `config.json`
   - `/i18n/` folder (containing `ar.json`, `tr.json`, `en.json`)

**Important:** Upload the contents of `/public`, not the `/public` folder itself.

3. Test the deployment:
   - Visit `https://your-site.netlify.app` (should show landing page)
   - Visit `https://your-site.netlify.app/trivia.html?cat=general` (should show trivia)
   - Visit `https://your-site.netlify.app/health.html` (should show "OK")

## Project Structure

```
/public          - Static files served to clients
  /i18n          - Translation files
  index.html     - Main landing page
  trivia.html    - Trivia game page
  style.css      - Global styles
  app.js         - Main application logic
  config.json    - App configuration

/server          - Backend Express server
  index.js       - Main server file

package.json     - Project dependencies and scripts
README.md        - This file
```

## Development Status

✅ Initial project scaffold  
⏳ Phone registration system  
⏳ Game integration  
⏳ Trivia system  
⏳ Reward system  
⏳ Admin panel  
⏳ Database integration  

## Tech Stack

- **Frontend**: HTML, CSS, JavaScript (vanilla)
- **Backend**: Node.js + Express
- **Database**: SQLite (planned)
- **Deployment**: Netlify (frontend), Render/Vercel/Railway (backend)