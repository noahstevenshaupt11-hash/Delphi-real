DELPHI v9 – STATIC VERCEL DEPLOY

Diese Version ist bereits gebaut.
Es gibt KEIN package.json und KEIN node_modules.
Vercel muss daher kein npm install und keinen Vite-Build ausführen.

GitHub/Vercel:
1. Neues leeres GitHub Repository erstellen ODER altes Repository komplett leeren.
2. ALLE Dateien aus diesem Ordner in die Wurzel des Repository hochladen:
   - index.html
   - assets/
   - vercel.json
   - README-DEPLOY.txt
3. Repository in Vercel importieren.
4. Framework Preset: Other (falls gefragt).
5. Build Command: leer / None.
6. Output Directory: leer.
7. Deploy.

Hinweis: Das ist die stabile v9-Webseite. Das Supabase-Reservierungssystem wird danach separat eingebaut, sobald diese Basis sauber online ist.
