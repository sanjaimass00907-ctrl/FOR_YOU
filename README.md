# Birthday Website

Order: This is for you -> Flower -> Message -> Photo together -> Enter PIN (9043) -> Blue line animation -> Particle portrait (Mathi).

## Run in VS Code
1. Unzip, then File > Open Folder > `birthday-site`.
2. Install the **Live Server** extension (Ritwick Dey).
3. Right-click `index.html` > **Open with Live Server**.
(Do not double click index.html: browsers block the particle effects on file:// pages. Use Live Server or GitHub Pages.)

## Put it online with GitHub Pages (get a link)
1. Create a new repo on github.com (e.g. `birthday`), set it to Public.
2. Upload all files from this folder (drag and drop in "Add file > Upload files"), then Commit.
   Or in VS Code terminal:
   ```
   git init
   git add .
   git commit -m "birthday site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/birthday.git
   git push -u origin main
   ```
3. Repo > Settings > Pages > Source: **Deploy from a branch** > Branch: `main` / `(root)` > Save.
4. After about 1 minute your link is `https://<your-username>.github.io/birthday/`.

## Change things
- PIN: search `SECRET` in index.html (currently 9043).
- Photos: replace `first-chat.jpg`, `first-photo.jpg`, `portrait.png` (keep the same names).
