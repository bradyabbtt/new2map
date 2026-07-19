# Waypoint Route Planner - Vercel Deployment

This package includes two ways to connect OpenRouteService:

1. Recommended: add `ORS_API_KEY` in Vercel Project Settings -> Environment Variables, then redeploy.
2. Backup: open **Advanced Settings** on the deployed website and save an OpenRouteService key in that browser.

The Vercel server key always takes priority. The browser key is stored in localStorage only on that device and is sent through `/api/ors` for same-origin routing requests.

## Deploy

1. Upload all files in this folder to the root of the GitHub repository connected to Vercel.
2. Keep the `api` folder at the repository root.
3. Redeploy the project.
4. Open the website and press the sliders-style **Advanced Settings** button beside Map type.
5. Paste the OpenRouteService key and press **Save & test connection**.

## Recommended secure setup

In Vercel, add:

- Name: `ORS_API_KEY`
- Value: your OpenRouteService API key
- Environments: Production, Preview, Development

Redeploy after adding or changing the environment variable.
