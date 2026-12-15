# Backup standard — după Crăciun

`index-standard.html` este copia site-ului **înainte** de efectele festive:

- linia dreaptă standard sub header (fără beteală și globuri);
- fără fulgi de zăpadă.

Toate celelalte modificări (cardul de vacanță, statistici, filtre pe ani, icon pentru iPhone etc.) sunt incluse în acest backup.

## Cum revii la varianta standard

**Opțiunea A (recomandată):** înlocuiește conținutul fișierului `index.html` cu cel din `index-standard.html` și dă push pe `main`.

**Opțiunea B (manual, direct în `index.html`):**

1. Șterge blocul CSS marcat `CRĂCIUN — beteală sub header` și elementul `<div class="beteala">` de imediat după `</header>`; readu `border-bottom:1px solid var(--linie);` pe `header.antet`.
2. Șterge blocul CSS marcat `ZĂPADĂ discretă` și, la finalul fișierului, elementul `<div id="zapada">` împreună cu scriptul lui.
3. Șterge și cardul de vacanță din `PAUZA` / `randCardPauza()` dacă nu mai dorești nici mesajul de Crăciun.
