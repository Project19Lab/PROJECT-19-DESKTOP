# PROJECT 19.77 – Complete Desktop Edition

Unveränderte V8 mit allen Laboren und originalem Aquarius-Bild. Tauri 2 / Windows x64. Kein kompilierter Installer.

1. ZIP entpacken.
2. Neues GitHub-Repository PROJECT-19-DESKTOP erstellen (nicht das Live-Repository).
3. Alle entpackten Inhalte inklusive .github/workflows/windows.yml hochladen.
4. Actions > Windows desktop build > Run workflow.
5. Nach erfolgreichem Build das Artifact PROJECT19-Complete-Windows herunterladen und entpacken.
6. NSIS-Installer auf Windows testen. Unsigned: Windows kann warnen.

Lokale Alternative: Node.js 22, Rust stable, Visual Studio C++ Build Tools und WebView2 installieren, dann npm install und npm run tauri -- build.

Offline-Vorschau: dist/index.html öffnen; aquarius.png muss daneben bleiben. Der Installer ist für Offline-WebView2-Installation konfiguriert. Build benötigt Internet. Windows-Build und Funktionsprüfung stehen aus.
