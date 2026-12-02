# My Simple Webpage

Proiect web simplu realizat cu **HTML5** și **CSS3**. Pagina conține un
antet cu navigare, o galerie foto cu trei imagini, secțiuni informative
și un subsol. Fișierul CSS include și stiluri pentru componente ale unei
aplicații meteo.

## Structura proiectului

``` text
proiect/
├── index.html
├── styles.css
└── README.md
```

## Fișiere

### `index.html`

Conține structura paginii: - antetul (`header`) cu titlul și meniul de
navigare; - zona principală (`main`); - galeria (`section#galerie`), cu
trei imagini; - secțiunile `home`, `about` și `contact`; - subsolul
(`footer`).

### `styles.css`

Conține regulile de prezentare: - resetarea marginilor și a spațierii
implicite; - stilizarea corpului paginii, antetului, meniului,
secțiunilor și subsolului; - grila galeriei realizată cu **CSS Grid**,
în trei coloane, cu spațiu de `1rem` între imagini; - stiluri pentru
componente meteo, inclusiv câmpuri de introducere, butoane, rezultate și
grile pentru prognoză; - reguli responsive pentru ecrane mai mici.

## Rulare

1.  Salvează codul HTML în fișierul `index.html`.
2.  Salvează codul CSS în fișierul `styles.css`.
3.  Asigură-te că ambele fișiere se află în același director.
4.  Deschide `index.html` într-un browser web.

Fișierul HTML încarcă foaia de stil prin:

``` html
<link rel="stylesheet" href="styles.css">
```

Nu este necesar un server sau un proces de compilare pentru această
pagină statică.

## Galerie responsive

Galeria folosește trei coloane pe ecranele mai mari și o singură coloană
la o lățime de maximum `600px`.

Pentru ca regula media să funcționeze corect, aceasta trebuie plasată în
afara regulii `#galerie .galerie-grid img`, la nivelul principal al
fișierului CSS:

``` css
#galerie .galerie-grid img {
    width: 100%;
    height: auto;
    display: block;
    border-radius: 8px;
    object-fit: cover;
}

@media (max-width: 600px) {
    #galerie .galerie-grid {
        grid-template-columns: 1fr;
    }
}
```

## Tehnologii

-   HTML5
-   CSS3
-   CSS Grid
-   Media Queries
