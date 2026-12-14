<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>

# Run and deploy your AI Studio app

This contains everything you need to run your app locally.

View your app in AI Studio: https://ai.studio/apps/11edb691-c93f-4495-8b49-a77f36452230

## Run Locally

**Prerequisites:**  Node.js


1. Install dependencies:
   `npm install`
2. Set the `GEMINI_API_KEY` in [.env.local](.env.local) to your Gemini API key
3. Run the app:
   `npm run dev`


## Deploy to Vercel

This project includes a Vercel serverless endpoint at `api/weather.ts`, so the
weather search API works after deployment as well as locally.

1. Import the GitHub repository into Vercel.
2. Keep the framework preset as **Vite**.
3. Use `npm run build` as the build command and `dist` as the output directory.
4. In Vercel, open **Settings → Environment Variables** and add
   `OPENWEATHERMAP_API_KEY` with your OpenWeatherMap API key.
5. Redeploy after adding or changing the environment variable.

Do not commit your real `.env` file or API key. The `.env.example` file is safe
to keep in the repository.
