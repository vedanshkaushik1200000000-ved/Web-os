# Mr Doc — Project Hub

A website/PWA starter for a personal, local-first project launcher.

## Run locally
Open `index.html` in a modern browser for basic testing. For PWA/offline support and service workers, serve the folder through HTTPS or localhost.

## GitHub Pages
Upload the files in this folder to the root of a GitHub repository, then enable GitHub Pages in repository settings.

## Important limitations in this first build
- The default password is `mrdoc`. Change it in Settings before personal use.
- The password is a convenience UI lock only. GitHub Pages is public static hosting; it cannot protect source code or provide real private authentication.
- Projects are stored in IndexedDB in the current browser profile. Clearing browser data may remove them.
- Backup currently exports/imports JSON, not ZIP. A ZIP library and folder-import workflow are not bundled yet.
- Imported projects, full folder structures, drag-and-drop icon layout, recycle-bin restore UI, nested app permissions, true multi-window management, and a real terminal are not implemented in this starter.
- Apps run in a sandboxed iframe. Some external sites block iframe embedding; app behavior may differ.
- The editor currently provides basic text editing and autosave, not full IDE-grade syntax highlighting or autocomplete.
- Browser apps cannot run arbitrary Android shell commands or access the whole device filesystem.
- The PWA shell can work offline after its first successful load/cache. Individual apps need their own offline support.

## Storage
Browser-managed IndexedDB quota varies by browser and device. Export backups regularly. No automatic project upload occurs.
