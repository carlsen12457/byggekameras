# Betonmast — Byggeplasskameraer

Statisk visningsside for byggeplasskameraer (byggekamera.no embeds).
Ingen backend, ingen database, ingen credits — tre filer hostet på Cloudflare Pages / GitHub Pages.

## Filer

| Fil            | Hva den gjør                                                        |
|----------------|---------------------------------------------------------------------|
| `index.html`   | Visningssiden. Leser `cameras.json`. Har to visningsmodus (se under).|
| `admin.html`   | Redigeringspanel. Legg til / rediger / slett / sorter kameraer.     |
| `cameras.json` | Selve kameralista (data). Den eneste filen du endrer ofte.          |

## Visnings-URL-er

Samme `index.html` gir flere visninger, styrt av parametre i URL-en. Det gjør at du kan
legge ulike URL-er inn i ulike iframes/skjermer uten at noen trenger å trykke på noe.

| URL                                             | Visning                                           |
|-------------------------------------------------|---------------------------------------------------|
| `index.html`                                    | **Rutenett** — alle kameraer i grid (hovedvisning)|
| `index.html?view=carousel`                      | **Karusell** — ett kamera om gangen, roterer selv hvert 10. sek. For infoskjerm (Fyresign o.l.) |
| `index.html?view=grid4`                         | **2×2** — fire kameraer samtidig, vinduet glir ett kamera om gangen hvert 20. sek (aldri tomme ruter) |
| `index.html?view=carousel&rotate=20`            | Karusell med 20 sek per kamera                    |
| `index.html?view=grid4&rotate=30`              | 2×2 med 30 sek per steg                            |
| `index.html?view=carousel&zone=Drammen`         | Karusell for kun kameraer i sonen «Drammen»       |
| `index.html?zone=Sandefjord`                    | Rutenett for kun én sone                           |

- `view` — `grid` (standard), `carousel` eller `grid4`.
- `rotate` — sekunder per steg. Standard: karusell 10 sek, 2×2 20 sek.
- `zone` — begrens visningen til kameraer med denne `zone`-verdien.

2×2 viser alltid fire fylte ruter og glir ett kamera videre per steg, så det blir aldri
halvtomme sider. Har en visning (eller sone) færre enn fire kameraer, vises bare de som finnes,
uten tomme ruter og uten rotasjon.

Topbaren i rutenettet har knapper til **Karusell** og **2×2**, og disse visningene har en **← Rutenett**-knapp tilbake.

## Væroverlegg

Hvert kamera kan vise sanntidsvær (temperatur, symbol, vind, nedbør neste time) hentet fra
met.no. Det krever at kameraet har `lat` og `lon` i `cameras.json` — fyll dem inn i admin
(«Koordinater (for vær)»). Mangler koordinatene, vises bare bildet uten væroverlegg.
Været oppdateres automatisk hvert 15. minutt.

> met.no er gratis og krever ingen nøkkel. Koordinatene som ligger inne nå er bysentrum —
> finjuster til den faktiske byggeplassen i admin for presist vær.

Rutenettet har klikk-for-fullskjerm med zoom og pan, «sist hentet»-tidsstempel per kamera,
og automatisk oppfrisking på faste 10-minutters-merker. Karusellen bytter bilde ved hvert slag,
så den holder seg fersk av seg selv.

## Slik redigerer du kameraer

1. Åpne `admin.html`.
2. Gjør endringene (legg til, rediger, flytt opp/ned, slett).
3. Trykk **Last ned cameras.json**.
4. Legg den nedlastede `cameras.json` inn i repoet (erstatt den gamle) og commit.
   Alle visninger oppdateres automatisk innen ~1 minutt.

> Endringer i admin lagres IKKE av seg selv — det er nedlastings-/commit-steget som gjør dem live.

## Hosting

Ligger i dag på Cloudflare Pages (`byggekameras.pages.dev`), koblet til GitHub-repoet.
Hver gang du pusher til `main`, bygger Cloudflare siden på nytt automatisk.

### Teste lokalt
Åpne IKKE `index.html` via `file://` — da blokkerer nettleseren `fetch` av `cameras.json`.
Bruk en lokal server i mappen:

```
python -m http.server 8000
```

Gå så til `http://localhost:8000/`.

## Oppdatere via Claude Code (for større endringer)

Kameralista ligger i `cameras.json`. Reglene for at den alltid validerer:
- JSON-array av objekter.
- Hvert objekt har: `name`, `stream_url`, `stream_type`, `zone`, `status`.
- `stream_type`: `"iframe"` | `"hls"` | `"mp4"` (byggekamera.no = `iframe`).
- `status`: `"online"` | `"offline"` | `"unknown"`.
- Rekkefølgen i arrayet = visningsrekkefølgen.

## Merknader
- Alle `stream_url` bør være `https://` (Pages tvinger HTTPS; `http://` blir blokkert som mixed content).
- byggekamera.no tillater iframe-embedding (samme som brukes på Fyresign-skjermene).
