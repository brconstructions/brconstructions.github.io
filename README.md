BR CONSTRUCTIONS - UPLOAD LAYOUT (GitHub repo root)

  Root:   index.html  404.html  firestore.rules  firebase.json  .firebaserc  manifest.webmanifest  sw.js
          sitemap.xml  robots.txt  icons/
  Pages:  about  services  gallery  projects  team  contact  brochure  privacy  terms  offline
          login (customers)  account (customers)  admin (staff only), each as folder/index.html
  Every page keeps its CSS and JS inside its own index.html. Links start with / so host it at the root of a domain.

FIREBASE (project br-constructions)
1. Authentication > Sign-in method: turn on Email/Password and Google.
2. Authentication > Settings > Authorized domains: add the domain the site is hosted on.
3. Firestore > Rules: paste firestore.rules from this folder and Publish (it has new rules for chat, tasks, notes and settings).
4. Open /admin FIRST, before sharing the site. Username admin, password admin123. The first login creates the admin
   account, so nobody else can register that email. Change the password afterwards (Authentication > Users).
5. Sitemap: open sitemap.xml and robots.txt and replace YOURDOMAIN.com with your real domain.

AI ASSISTANT (Gemini)
- Admin > Settings > AI assistant: paste one or more Gemini API keys (one per line), set the model name, turn it on.
- Keys saved there are public to anyone who opens your site. In Google Cloud > Credentials, restrict each key to your
  website address (HTTP referrers) and set a low quota. For stronger protection, use a server proxy later.
- Write facts about your business in the "extra business information" box. The assistant does not give prices.

THINGS TO KNOW
- Admin and customer logins use separate sessions. The customer login refuses the admin email.
- Photos are shrunk in the browser and saved inside Firestore, so no paid plan or Storage is needed.
- Reviews appear on the site only after you approve them in Admin > Reviews.
- Sign-in and chat do not work when you open the files from your computer; use the hosted site.
- Install as an app: open the site in Chrome on a phone and choose Add to Home screen.
