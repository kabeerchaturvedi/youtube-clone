# youtube-clone

YouTube clone built with React, Redux Toolkit and Tailwind CSS. The home page lists popular videos from the YouTube Data API.

## Setup

The app lives in the `youtube-app` folder and needs Node.js and your own Google API key.

1. In the [Google Cloud console](https://console.cloud.google.com/apis/credentials), enable **YouTube Data API v3** and create an API key.
2. Install the dependencies and create your `.env` file:

   ```bash
   cd youtube-app
   npm install
   cp .env.example .env
   ```

3. Put your key in `.env`:

   ```
   REACT_APP_GOOGLE_API_KEY=your_google_api_key_here
   ```

4. Start the app with `npm start` and open http://localhost:3000. Restart it whenever you change `.env`.

`npm run build` creates a production build in `youtube-app/build`.

## Keeping the key safe

- `.env` is ignored by Git. Only `.env.example`, which holds a placeholder, is committed.
- Create React App puts `REACT_APP_*` values into the built JavaScript, so anyone who opens a deployed copy can read the key. Restrict the key in the Google Cloud console to your site's address (HTTP referrers) and to the YouTube Data API v3.
