# Saadhana Karthikeyan — Portfolio

A responsive, single-page portfolio site with a small OpenAI-powered portfolio assistant. The page is plain HTML, CSS, and JavaScript; the `/api/chat` serverless endpoint keeps the OpenAI key off the client.

## Run locally

Open `index.html` in a browser to view the page layout. The chatbot needs the Vercel function, so run the project through Vercel locally to use it. From a terminal in this folder:

```sh
npm install -g vercel
vercel login
vercel dev
```

Create a `.env.local` file in this folder containing `OPENAI_API_KEY=your_key`, then visit the local URL shown by `vercel dev`. `.env.local` is ignored by Git. Never put the key in `index.html`, commit it, or paste it into a chat.

The OpenAI API is billed separately from ChatGPT. Set an appropriate usage limit or budget alert in your OpenAI Platform account before sharing the public site.

## Customize

Edit `index.html`:

- Update the biography, project summaries, skills, education, and experience with verified details.
- Replace `YOUR_EMAIL@example.com` with the preferred public contact address.
- Replace the LinkedIn and GitHub links with personal profile URLs. They currently point to the service homepages.
- Add verified certification names and dates where indicated.
- Adjust the colors and layout in the `<style>` section near the top of the file.

The page honors `prefers-reduced-motion` and uses an observer to reveal sections as they enter the viewport.

## Configure the chatbot on Vercel

1. Create an API key in the OpenAI Platform.
2. In Vercel, open the portfolio project and go to **Settings → Environment Variables**.
3. Add `OPENAI_API_KEY` with the key as its value. Select the environments you plan to use, such as Production and Preview.
4. Save the variable and redeploy so the function receives it.

The assistant is instructed to answer only from the portfolio facts in `api/chat.js`. It has a short response limit and basic per-instance request throttling; this is not a substitute for an account usage limit.

## Deploy

Deploy this project to Vercel from the connected GitHub repository. The site files are served directly from the repository root; the `api/chat.js` function is deployed as a Vercel Function. Set `OPENAI_API_KEY` in Vercel before expecting the chat to answer. A GitHub Pages-only deployment will show the page but cannot run this Vercel API function.
