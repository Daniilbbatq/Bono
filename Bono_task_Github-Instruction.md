# Projekto užduotis: „Bono“ Coming Soon puslapis + Git & GitHub

## Tikslas

Šiandien kuriame „Coming Soon“ tipo svetainės puslapį — **„Bono“** projektą.  
Užduotis leis:
- pasikartoti **HTML ir CSS** (naudojant mobile-first principą),
- išmokti naudoti **Git** pagrindines komandas,
- ir įkelti savo darbą į **GitHub** kaip tikrame projekte.

---

## 1. Paruošimas

1. Sukurk naują aplanką savo kompiuteryje:

   ```bash
   mkdir bono-coming-soon
   cd bono-coming-soon
   ```

2. Sukurk šiame aplanke failus:
   - `index.html`
   - `style.css`

3. Atidaryk aplanką savo kodo redaktoriuje (pvz., VS Code).

---

## 2. Inicijuok Git repozitoriją

Atidaryk terminalą ir įvykdyk šias komandas:

```bash
git init
git add .
git commit -m "Initialize project structure"
```

Patikrink, ar viskas veikia:

```bash
git status
```

---

## 3. Sukurk pagrindinę (mobile-first) struktūrą

**HTML**

`index.html` faile sukurk pradinę struktūrą ir `style.css` failą.

💾 Commit po šio etapo:

```bash
git add .
git commit -m "Add base HTML and mobile-first styles"
```

---

## 4. Sukurk GitHub repozitoriją

1. Eik į [https://github.com](https://github.com)
2. Spausk **New repository**
3. Įvesk pavadinimą:
   ```
   bono-coming-soon
   ```
4. Pasirink:
   - **Public**
   - Be README ar kitų failų
5. Spausk **Create repository**

Terminale susiek vietinį projektą su GitHub:

```bash
git remote add origin https://github.com/<tavo_vartotojas>/bono-coming-soon.git
git branch -M main
git push -u origin main
```

🔹 Pakeisk `<tavo_vartotojas>` į savo GitHub vardą.

---

## 5. Išplėsk puslapį: pridėk „Desktop“ versiją

Kai mobilioji versija jau tvarkinga, pridėk `media query` stilius, kad dizainas prisitaikytų prie didesnių ekranų.

💾 Commit po šio etapo:

```bash
git add .
git commit -m "Add responsive desktop layout with media queries"
git push
```

---

## 6. Pridėk paveikslėlius

1. Sukurk `images` aplanką.
2. Įkelk į jį reikiamus paveikslėlius. 

💾 Commit:

```bash
git add .
git commit -m "Add images folder with provided photos"
git push
```

---

## 7. Pabaigiamieji žingsniai

1. Patikrink, ar viskas veikia vietoje.
2. Atnaujink paskutinį commit: 

```bash
git add .
git commit -m "Finalize styles and fix form spacing"
git push
```

3. GitHub puslapyje turėtum matyti pilną projektą.
