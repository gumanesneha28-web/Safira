# Safira - Women Safety Route Recommendation (50% demo)

Single-file web app: index.html (no install, no build step).

Flow: Splash (photo + logo) -> Get Started -> 3 intro pages -> Welcome to Safira -> Login / Create Account -> Home -> Map -> Safe Places -> Emergency -> Profile.

## Run on your phone
1. Extract the zip. 2. Open safira/index.html in Chrome with internet ON.
For live GPS, host index.html on any free HTTPS site (GitHub Pages, Netlify Drop, Vercel).

## Run on laptop
Double-click index.html, or run: python -m http.server 3000  and open http://127.0.0.1:3000

Accounts/contacts are stored in the browser (localStorage), demo only. Safety score is a demo estimate;
FastAPI + MongoDB + ML model come in the 8th semester.
