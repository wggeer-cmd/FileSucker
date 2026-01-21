# Build FileSucker installer with GitHub (no local scripts)

1) Go to https://github.com/new and create a repo named **FileSucker** (Public is fine).
2) On your repo page, click **Add file → Upload files**, then drag/drop the *contents* of this zip (the folders and files).
3) Click **Commit changes**.
4) Click the **Actions** tab → select **FileSucker Windows Build** → it will start automatically (or click **Run workflow**).
5) When it finishes, click the job → **Artifacts** → download **filesucker-windows-dist**.
   Inside you’ll see the **FileSucker Setup.exe** installer and the packaged **pdfx-worker.exe**.
6) Double-click **FileSucker Setup.exe** — it creates a desktop icon and runs like a normal app.