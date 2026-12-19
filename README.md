# Haram Fatima — Portfolio + BrightSmile Dental Project (React + Node.js)

Ye meri portfolio website hai: **React (client)** + **Node.js / Express (server)**.
**BrightSmile Dental** ki poori website isi portfolio ke andar ek project page ke
tor par lagi hui hai — portfolio card par **"View live project"** click karo,
dental website khul jayegi, aur wahan se **"Back to portfolio"** se wapas aa sakte ho.

This is my portfolio website with the full BrightSmile Dental concept site
integrated inside it as a project page.

## Pages / Routes
- **Portfolio home:** `http://localhost:5173/` (live par: `your-site.com/#/`)
- **BrightSmile Dental project:** `http://localhost:5173/#/projects/brightsmile-dental`

`#` wala URL (HashRouter) is liye use kiya hai taake GitHub Pages par bhi
refresh aur direct link kaam kare, bina kisi server setting ke.

## Pehle ye install karo / Prerequisites
- **Node.js** (LTS version) — https://nodejs.org se download karo. Check: `node -v`
  (Ye extension nahi hai, alag se install karna parta hai — is ke baghair project nahi chalega.)
- **VS Code** — https://code.visualstudio.com

## VS Code extensions (ye download kar lo)
VS Code kholo → left side **Extensions** icon (Ctrl+Shift+X) → naam search karke Install karo.
Is project folder ko open karte hi VS Code khud bhi ye extensions suggest kar dega
(`.vscode/extensions.json` mein list hai).

| Extension | Kyun chahiye |
|---|---|
| **ES7+ React/Redux/React-Native snippets** | React code ke shortcuts — `rafce` likho, pura component ban jata hai |
| **Prettier - Code formatter** | Code ko ek click mein saaf aur proper format kar deta hai |
| **ESLint** | Galtiyan (errors) likhte hi underline karke bata deta hai |
| **Auto Rename Tag** | JSX/HTML tag ka naam badlo to closing tag khud badal jata hai |
| **Path Intellisense** | File import karte waqt path ke suggestions deta hai |
| **Error Lens** (optional) | Error usi line par laal rang mein likha nazar aata hai |
| **GitLens** (optional) | Git history aur changes dekhne ke liye, GitHub par kaam asaan hota hai |

## VS Code mein chalana / Run locally (development)
1. Is folder ko VS Code mein open karo: **File → Open Folder → haram-fatima-portfolio**
2. VS Code mein terminal kholo: **Terminal → New Terminal**
3. Ye commands chalao:
   ```bash
   npm install
   npm install --prefix client
   npm install --prefix server
   npm run dev
   ```
4. Browser mein kholo: **http://localhost:5173**
   (Server API http://localhost:5000 par chalta hai; dono forms — portfolio contact
   aur BrightSmile booking — wahan POST karte hain.)
5. Band karne ke liye terminal mein `Ctrl + C` dabao.

## Production (final website ek hi server se)
```bash
npm run build
npm start
```
Phir browser mein: **http://localhost:5000** — Node server built React site + API dono serve karta hai.

## Code kahan hai / Project structure
- `client/src/App.jsx` — routes: `/` portfolio, `/projects/brightsmile-dental` dental site
- `client/src/components/` — portfolio ke Header, Hero, Services, Work, Pricing, FAQ, About, Contact, Footer
- `client/src/data/site.js` — **yahan se portfolio ka text, prices, projects aur links edit karo**
- `client/src/index.css` — portfolio colours/design (dark charcoal + lime green)
- `client/src/projects/brightsmile-dental/` — **poori BrightSmile Dental website**
  - `BrightSmilePage.jsx` — dental page (back-to-portfolio bar ke sath)
  - `components/` — Header, Hero, Sections, Services, People, Booking
  - `data/siteData.js` — dental ka text, services, prices, doctors edit karo yahan se
  - `brightsmile.css` — dental design (white + navy), `.brightsmile-page` ke andar scoped
    hai taake portfolio ke colours se clash na kare
- `client/public/assets/brightsmile/` — dental logo aur doctor images
- `client/src/assets/` — meri photo aur BrightSmile logo (portfolio card ke liye)
- `server/index.js` — Express server: `GET /api/health`, `POST /api/contact`
  (ek hi endpoint dono forms handle karta hai: portfolio contact + dental booking)

## GitHub par dalna / Push to GitHub
1. GitHub par ek new empty repository banao (README add mat karo).
2. Terminal mein:
   ```bash
   git init
   git add .
   git commit -m "Haram Fatima portfolio with BrightSmile project"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
   git push -u origin main
   ```

## Free mein live karna / Go live for free
**Option A — GitHub Pages (sirf client; forms WhatsApp par fallback karenge):**
Repo → **Settings → Pages → Source: GitHub Actions**. Phir har `git push` par
`.github/workflows/deploy.yml` khud site build karke live kar dega.
Portfolio aur BrightSmile dono pages live honge (dental page ka link
`your-site.com/#/projects/brightsmile-dental` hoga).

**Option B — Render / Railway (poori Node app, dono forms ke sath):**
Render.com ya Railway.app par new **Web Service** banao, GitHub repo connect karo:
- Build command: `npm install --prefix client && npm install --prefix server && npm run build`
- Start command: `npm start`
Server `process.env.PORT` khud use kar leta hai, is liye koi change nahi chahiye.

## Contact
- WhatsApp: 0348-1234433 — https://wa.me/923481234433
- Email: haramfatimach69@gmail.com
- Instagram: @thegraphicgirl_haram
