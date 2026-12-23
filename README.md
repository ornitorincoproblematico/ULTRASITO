# ULTRASITO

Quattro siti web con identità visive distinte, presentati da un hub unico ([index.html](index.html)):

| Sito | Cartella | Accento |
|------|----------|---------|
| Ristorante | [`ristorante esempio/`](ristorante%20esempio/) | Oro |
| Caffè | [`cafe esempio/`](cafe%20esempio/) | Zafferano |
| Casa vacanze (B&B) | [`bnb esempio/`](bnb%20esempio/) | Salvia |
| Pizzeria | [`pizzeria fantasia/`](pizzeria%20fantasia/) | Teal adriatico + pomodoro |

## Uso

Progetto statico: basta aprire l'`index.html` di una qualsiasi cartella nel browser.

- **Hub principale** — [index.html](index.html): pagina di presentazione con le quattro card e link ai siti.
- **Siti** — ogni sottocartella contiene un singolo `index.html` autonomo (HTML + CSS inline, Google Fonts da CDN).

## Struttura

```
ULTRASITO/
├── index.html              # Hub: quattro identità, quattro siti
├── ristorante esempio/
│   └── index.html
├── cafe esempio/
│   └── index.html
├── bnb esempio/
│   └── index.html
└── pizzeria fantasia/
    ├── index.html
    ├── mappa.png           # Mappa Google statica (self-hosted)
    └── foto/               # Foto reali del locale
        ├── foto-1.jpg
        ├── foto-2.jpg
        └── foto-3.jpg
```
