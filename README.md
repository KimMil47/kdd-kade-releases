# KDD & KADE — Repository Pubblica Aggiornamenti

Questa cartella è pronta per essere pubblicata come **repository pubblica unica su GitHub** (es. `kdd-kade-releases`) per gestire gli aggiornamenti online di **entrambi**:
- **KDD** (`Kim Display Deck`)
- **KADE** (`KADE IDE`)

## Setup iniziale (una sola volta)
1. Repo pubblica: `https://github.com/KimMil47/kdd-kade-releases`.
2. Da terminale dentro `d:\Vibing\VDD\updates-repo`:
   ```powershell
   git init
   git add .
   git commit -m "Initial update manifest"
   git branch -M main
   git remote add origin https://github.com/<TUO_USER>/kdd-kade-releases.git
   git push -u origin main
   ```
3. Sostituisci `OWNER/kdd-kade-releases` in `latest.json` con il tuo username/repo reale.
4. L'URL del manifest da incollare in **Impostazioni → Aggiornamenti** (in KDD e KADE) sarà:
   ```
   https://raw.githubusercontent.com/KimMil47/kdd-kade-releases/main/latest.json
   ```

## Come pubblicare una nuova versione
1. Lancia `d:\Vibing\VDD\publish_release.bat` per:
   - aggiornare il numero di versione in `package.json`, `tauri.conf.json` e `Cargo.toml`;
   - compilare il pacchetto `.zip` / `.exe`;
   - calcolare automaticamente lo SHA-256 e aggiornare `updates-repo/latest.json`.
2. Crea una **GitHub Release** nella repo pubblica e carica lo `.zip` appena creato (`KDD-Portable.zip` o `KADE-IDE-Portable.zip`).
3. Fai `git add latest.json && git commit && git push` in `updates-repo`.
4. Tutti gli utenti riceveranno subito la notifica di aggiornamento dentro KDD / KADE!
