# Betonmast — Byggeplasskameraer

Statisk visningsside for byggeplasskameraer (byggekamera.no embeds).
Ingen backend, ingen database, ingen credits — bare tre filer hostet på GitHub Pages.

## Filer

| Fil            | Hva den gjør                                                        |
|----------------|---------------------------------------------------------------------|
| `index.html`   | Visningssiden. Leser `cameras.json` og viser kameraene i et grid.   |
| `admin.html`   | Redigeringspanel. Legg til / rediger / slett / sorter kameraer.     |
| `cameras.json` | Selve kameralista (data). Dette er den eneste filen du endrer ofte. |

## Slik redigerer du kameraer

1. Åpne `admin.html` (lokalt eller på den publiserte siden).
2. Gjør endringene dine (legg til, rediger, flytt opp/ned, slett).
3. Trykk **Last ned cameras.json**.
4. Legg den nedlastede `cameras.json` inn i repoet (erstatt den gamle) og commit.
   Siden oppdateres automatisk innen ~1 minutt.

> Endringer i admin lagres IKKE av seg selv — det er nedlastings-/commit-steget
> som gjør dem live. Dette er prisen for gratis statisk hosting (ingen server som
> kan skrive til fil).

---

## Førstegangsoppsett: GitHub-repo + Pages

Du trenger en GitHub-konto. Alt under gjøres i nettleseren — ingen kommandolinje nødvendig.

### 1. Lag repoet
- Gå til https://github.com/new
- **Repository name:** `byggekameras`
- Sett til **Public** (feedene er allerede offentlige embeds)
- Hak av **Add a README file** (valgfritt — du kan erstatte den med denne)
- Klikk **Create repository**

### 2. Last opp filene
- I repoet: klikk **Add file → Upload files**
- Dra inn `index.html`, `admin.html`, `cameras.json` (og evt. `README.md`)
- Klikk **Commit changes**

### 3. Slå på GitHub Pages
- Gå til **Settings** (øverst i repoet) → **Pages** (venstremenyen)
- Under **Source**: velg **Deploy from a branch**
- **Branch:** `main`, mappe: `/ (root)` → klikk **Save**
- Etter ~1 minutt ligger siden på:
  `https://<brukernavn>.github.io/byggekameras/`
  (for deg: `https://carlsen12457.github.io/byggekameras/`)

Visningssiden er nå `…/byggekameras/` og admin på `…/byggekameras/admin.html`.

### 4. (Valgfritt) Eget domene
Vil du ha f.eks. `kameraer.betonmast…` i stedet for github.io-adressen:
- Legg domenet inn under **Settings → Pages → Custom domain**
- IT må peke en CNAME i DNS til `<brukernavn>.github.io`
- Alternativt: flytt filene til **Cloudflare Pages** (samme gratisprinsipp, enklere egendomene).

---

## Oppdatere via Claude Code (for større endringer)

Siden dataene ligger i `cameras.json`, kan Claude Code redigere lista og pushe for deg.
Nyttig ved batch-endringer ("legg til disse fem kameraene fra e-posten", "bytt domene
på alle URL-er", "sorter etter region").

I repoet med Claude Code kan du f.eks. si:

> Oppdater `cameras.json`: legg til et nytt kamera "Brygga (Larvik)" med URL
> https://app.byggekamera.no/live/… , type iframe, sone Standard, status online.
> Commit og push.

Reglene for `cameras.json` (slik at den alltid validerer):
- Filen er et JSON-array av objekter.
- Hvert objekt har feltene: `name`, `stream_url`, `stream_type`, `zone`, `status`.
- `stream_type`: `"iframe"` | `"hls"` | `"mp4"` (byggekamera.no = `iframe`).
- `status`: `"online"` | `"offline"` | `"unknown"`.
- Rekkefølgen i arrayet = visningsrekkefølgen på siden.

---

## Teste lokalt

Åpne IKKE `index.html` direkte via `file://` — da blokkerer nettleseren `fetch` av
`cameras.json`. Bruk en enkel lokal server i mappen:

```
python -m http.server 8000
```

Gå så til `http://localhost:8000/`. (Admin fungerer på samme måte.)

## Merknader
- Alle `stream_url` bør være `https://` — GitHub Pages tvinger HTTPS, og `http://`
  blir blokkert som "mixed content".
- byggekamera.no tillater iframe-embedding (samme som brukes på Fyresign-skjermene).
