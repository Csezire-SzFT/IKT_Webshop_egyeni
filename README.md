# Végtelen Történet Könyváruház

Statikus (HTML + CSS) iskolai projekt: egy kitalált online könyvesbolt vásárlói és adminisztrátori felülettel. A weboldal nem valódi bolt, a bejelentkezés szimulált és a kosár csak bemutató jellegű.

---

## Tartalom

1. [Koncepció](#1-koncepció)
2. [Oldalak](#2-oldalak)
3. [Navigáció és menük](#3-navigáció-és-menük)
4. [Áruház és könyvoldalak](#4-áruház-és-könyvoldalak)
5. [Kosár](#5-kosár)
6. [Admin felület](#6-admin-felület)
7. [CSS felépítése](#7-css-felépítése)
8. [Reszponzivitás](#8-reszponzivitás)
9. [Fájlszerkezet](#9-fájlszerkezet)
10. [Források](#10-források)

---

## 1. Koncepció

- A nyitóoldal (`index.html`) a **Rólunk** szöveget jeleníti meg. Ez mindenkinek ugyanaz, vásárlónak és adminnak is.
- A vásárlói és az admin nézet között a **bejelentkezéssel** lehet váltani. A bejelentkező űrlapon két mező (felhasználónév, jelszó) és két gomb van:

| Gomb | Céloldal | Nézet |
|---|---|---|
| **Bejelentkezés** | `index.html` | vásárlói felület |
| **Admin** | `admin.html` | adminisztrátori felület |

- A két nézet a navigációs sáv menüpontjaiban különbözik egymástól (lásd [3. fejezet](#3-navigáció-és-menük)).

---

## 2. Oldalak

| Oldal | Fájl(ok) | Leírás |
|---|---|---|
| Rólunk (nyitóoldal) | `index.html` | A könyváruház bemutatása |
| Admin kezdőoldal | `admin.html` | Rólunk szöveg admin menüvel |
| Áruház | `store_01.html` – `store_03.html` | Könyvlista, oldalanként 2×2 könyv |
| Könyv adatlap | `book_01.html` – `book_12.html` | Egy-egy könyv részletes oldala |
| Felhasználók | `users.html` | Admin táblázat |
| Termékek | `products.html` | Admin táblázat |
| Rendelések | `orders.html` | Admin táblázat |

Az `index.html` kivételével minden oldal a `pages/` mappában található.

---

## 3. Navigáció és menük

Minden oldalon ugyanaz a `<nav>` blokk szerepel, minden menüponttal. Hogy melyik látszik, azt CSS osztályok döntik el:

- `storemenu`: csak a vásárlói oldalakon látható, az `admin.css` rejti el. 
- `adminmenu`: csak az admin oldalakon látható, a `styles.css` rejti el.

| Vásárlói nézet (`storemenu`) | Admin nézet (`adminmenu`) |
|---|---|
| Bejelentkezés / felhasználó ikon ▾ | Bejelentkezés / felhasználó ikon ▾ |
| Rólunk | Felhasználók |
| Áruház | Termékek |
| Kosár / kosár ikon ▾ | Rendelések |

▾ = legördülő menü (Bejelentkezés és Kosár)

Megvalósítás: a `<nav>` listájának `<li>` elemei kapnak egy osztályt (`storemenu` vagy `adminmenu`), és a CSS ez alapján rejti el a nem odaillő menüpontokat.

---

## 4. Áruház és könyvoldalak

### Áruház (`store_01` – `store_03`)

- Az **Áruház** menüpontból érhető el.
- Oldalanként **2×2 könyv**, összesen **3 oldal** (12 könyv).
- Egy könyv elrendezése: balra a **borítókép**, mellette a **szerző, cím, rövid leírás, ár**.
- Lapozás jobbra és balra **nyilakkal**.
- A könyvre kattintva a könyv adatlapja nyílik meg.

### Könyv adatlap (`book_01` – `book_12`)

- Egy könyv kiemelt megjelenítése: nagyobb borítókép, hosszabb leírás, további adatok.
- Lapozás a könyvek között **nyilakkal**, az áruházhoz hasonlóan.
- A **Vissza** gomb arra az áruházi oldalra visz, ahol a könyv szerepel:

| Könyvek | Vissza ide |
|---|---|
| `book_01` – `book_04` | `store_01.html` |
| `book_05` – `book_08` | `store_02.html` |
| `book_09` – `book_12` | `store_03.html` |

---

## 5. Kosár

A Kosár legördülő menüben egy táblázat jelenik meg **3 minta tétellel** (statikus tartalom):

| Szerző | Cím | Db | Egységár | Ár |
|---|---|---|---|---|
| … | … | … | … | … |
| | | | **Összesen:** | **…** |

---

## 6. Admin felület

Az admin oldalra a bejelentkezés admin gombja vezet, ahol először a Rólunk szöveg jelenik meg.
Az egyes listákhoz a menü elemeire történő kattintással lehet eljutni.
Az admin oldalak külön HTML fájlok: `users.html`, `products.html`, `orders.html`.
Mindegyik táblázatot tartalmaz, ezért egy közös CSS formázza őket (az alap stíluson felül).

---

## 7. CSS felépítése

| Fájl | Hatókör |
|---|---|
| `styles.css` | Alap stílus minden oldalra (fejléc, nav, lábléc, színek, betűk), admin menü elrejtése |
| `about.css` | A Rólunk oldal `<article>` része (`index.html`, `admin.html`) |
| `store.css` | Az áruház oldalainak `<article>` része |
| `book.css` | A könyv adatlapok `<article>` része |
| `admin.css` | Admin menü megjelenítése, vásárlói menü elrejtése; az admin táblázatok (közös) |

Az oldalanként egyedi CSS fájlok a `styles.css` után töltődnek be.

---

## 8. Reszponzivitás

Kisebb képernyőn:

- **Menü:** a „Bejelentkezés” és a „Kosár” felirat helyett csak ikon látszik.
- **Áruház:** kevesebb oszlop (2 helyett 1), a borítókép felülre kerül, a szöveg alá.
- **Könyv adatlap:** a kép és a leírás egymás alá kerül.

Tervezett töréspontok (tesztelendő): `768px` (tablet) és `480px` (mobil).

---

## 9. Fájlszerkezet

```
/
├── index.html
├── pages/
│   ├── admin.html
│   ├── store_01.html … store_03.html
│   ├── book_01.html  … book_12.html
│   ├── users.html
│   ├── products.html
│   └── orders.html
├── README.md
├── css/
│   ├── styles.css
│   ├── about.css
│   ├── store.css
│   ├── book.css
│   └── admin.css
└── images/
    ├── logo.png
    └── covers/       (könyvborítók)
```

---

## 10. Források

- **Rólunk szöveg:** Claude (Anthropic), mesterséges intelligencia által generált szöveg
- **Logó:** ChatGPT (OpenAI), a Claude által írt promptok alapján
- **Ikonok:** Font Awesome Free 7.3.0 (cdnjs) – https://cdnjs.cloudflare.com/ajax/libs/font-awesome/7.3.0/css/all.min.css
- **Könyvborítók:** a Libri és a Líra webáruházból. A könyveket és a linkeket a Claude gyűjtötte össze, a képeket én töltöttem le.
  A borítók a kiadók tulajdonát képezik, itt kizárólag oktatási célra szerepelnek.
- A kialakítás, az üzleti logika és a README.md alap szövege saját, a formázást Claude (Anthropic) biztosította. 
