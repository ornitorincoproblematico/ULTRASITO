# ULTRASITO

Sette siti web con identità visive distinte, presentati da un hub unico ([index.html](index.html)):

| Sito | Cartella | Accento |
|------|----------|---------|
| Ristorante | [`ristorante esempio/`](ristorante%20esempio/) | Oro |
| Caffè | [`cafe esempio/`](cafe%20esempio/) | Zafferano |
| Casa vacanze (B&B) | [`bnb esempio/`](bnb%20esempio/) | Salvia |
| Pizzeria | [`pizzeria fantasia/`](pizzeria%20fantasia/) | Teal adriatico + pomodoro |
| Rosticceria | [`nonno marcello/`](nonno%20marcello/) | Basilico + mostarda (Bari, dati reali) |
| Pizzeria | [`pizzeria il rustico/`](pizzeria%20il%20rustico/) | Brace + oro (Bari, dati reali) |
| Bar & gelato | [`bar miramare/`](bar%20miramare/) | Turchese + fragola (Bari, dati reali) |

## Uso

Progetto statico: basta aprire l'`index.html` di una qualsiasi cartella nel browser.

- **Hub principale** — [index.html](index.html): pagina di presentazione con le sette card e link ai siti. Le card senza foto usano illustrazioni SVG inline.
- **Siti** — ogni sottocartella contiene un singolo `index.html` autonomo (HTML + CSS inline, Google Fonts da CDN).
- **Tre locali baresi con dati reali** — `nonno marcello/`, `pizzeria il rustico/`, `bar miramare/`: indirizzo, telefono e orari presi dalle schede Google (da confermare col locale), mappa via OpenStreetMap senza API key.

## Struttura

```
ULTRASITO/
├── index.html              # Hub: sette identità, sette siti
├── ristorante esempio/
│   └── index.html
├── cafe esempio/
│   └── index.html
├── bnb esempio/
│   └── index.html
├── pizzeria fantasia/
│   ├── index.html
│   ├── mappa.png           # Mappa Google statica (self-hosted)
│   └── foto/               # Foto reali del locale
│       ├── foto-1.jpg
│       ├── foto-2.jpg
│       └── foto-3.jpg
├── nonno marcello/
│   └── index.html          # Dati reali: indirizzo, tel, orari Google
├── pizzeria il rustico/
│   └── index.html          # Dati reali: indirizzo, tel, orari Google
└── bar miramare/
    └── index.html          # Dati reali: indirizzo, tel (orari da confermare)
```
