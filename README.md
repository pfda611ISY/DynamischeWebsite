# Teck Company - TeckCo

Website für ein fiktionales Tech-Unternehmen, das Softwarelösungen für Unternehmen anbietet.

**Seiten:** Landing Page, Unsere Leistungen, Unsere Kunden, Zukunft & Visionen, Über Uns, Shop, Karriere, Kontakt


## Technische Grundlagen

**Technologie-Stack:** HTML5 + CSS 

**HTML5 Features:**
- Semantische Tags (`<header>`, `<nav>`, `<main>`, `<footer>`, `<section>`, `<details>`)
- Video-Backgrounds (`<video autoplay muted loop playsinline>`)

**CSS3 Features:**
- CSS Variables für zentrale Farbverwaltung
- `:has()` Pseudo-Class für CSS-only Dark/White Mode Toggle
- `clamp()` für dynamisches Text-Sizing
- CSS Grid & Flexbox für responsive Layouts
- `backdrop-filter` für Glassmorphism-Effekt
- Keyframe Animationen (fadeIn, fadeUp)


## Ordnerstruktur

```
TeckCo/
├── BilderAllgemein/         # Gemeinsame Bilder
├── footer/                  # Globale CSS (footer.css)
├── header/                  # Globale CSS (header.css)                             
├── Karriere/                # karriere.html + karriere.css
├── Kontakt/                 # index.html + style.css
├── LandingPage/             # styles.css 
├── Shop/                    # shop.html + shop.css
├── UeberUns/                # UeberUns.html + CSS
├── UnsereKunden/            # Kunden.html + Kunden.css
├── UnsereLeistungen/        # UnsereLeistungen.html + CSS
├── Zukunft/                 # Zukunft.html + Zukunft.css
├── index.html               # index.html.html 
└── README.md                # README.md mit Infos zum Projekt
```

## Anwendungshinweise

**Starten der Anwendung**

Um das Projekt zu starten muss der gesamte Ordner "TeckCo" heruntergeladen werden.      
Nun kann die index.html mit einem Doppelclick geöffnet werden.        
Von hier aus können dann auch über die Navbar die anderen Seiten besucht werden.      



## Quellcode-Besonderheiten

**1. CSS-only Dark/White Mode:**
```css
header:has(input#toggle-button:checked) ~ main {
  --primaryColor: #1e40af;  /* Wechselt zu Light Mode */
}
```
`:has()` ermöglicht Theme-Wechsel ohne JavaScript - Checkbox steuert CSS-Variablen.

**2. Dynamisches Text-Sizing:**
```css
h1 { font-size: clamp(2rem, 5vw, 3.5rem); }
```
Automatische Skalierung zwischen Min/Max - spart Media Queries.

**3. Auto-fit Grid:**
```css
grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
```
Browser berechnet Spalten automatisch - responsive ohne Media Query.


## Testhinweise

**Validierung:**
- HTML: https://validator.w3.org/
- CSS: https://jigsaw.w3.org/css-validator/


