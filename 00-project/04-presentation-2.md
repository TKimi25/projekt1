---
title: "Társasjáték-szabálymagyarázó alkalmazás"
author: "Sári Dávid projektje (2026-SD-02)"
---

# Társasjáték-szabálymagyarázó alkalmazás
## Projekt specifikáció és megvalósítási terv

---

# A specifikáció összefoglalása

- **Cél:** Mobilon is használható webalkalmazás szabálykönyvek feltöltésére és helyzetfüggő kérdések megválaszolására.
- **Működési elv:** A rendszer visszakeresi a releváns szabályrészeket, és az állításokat pontos forráshelyekkel támasztja alá.
- **Kizárások:** Teljes játékmotor, gépi ellenfél és automatikus játéklevezetés nem része a feladatnak.
- **Bővítési lehetőségek:** Többnyelvű kérdezés, táblázatok értelmezése vagy közös játékalkalom kérdésgyűjteménye (nem kötelező).

---

# Fő felhasználói utak

1. **Kiválasztás:** A felhasználó játékot, kiadást és opcionálisan kiegészítőt választ.
2. **Kérdezés:** Helyzetfüggő kérdést tesz fel a játékmenettel kapcsolatban.
3. **Pontosítás:** Hiányzó helyzetadat esetén a rendszer visszakérdez.
4. **Válasz és források:** A felhasználó megtekinti a választ és az alkalmazott forrásrészleteket.
5. **Kontextus ellenőrzése:** A hivatkozás megnyitásakor láthatóvá válik az eredeti szövegkörnyezet.
6. **Visszajelzés és mentés:** Kérdések és saját megjegyzések mentése, hibás válaszok jelölése (verziókövetéssel).

---

# Főbb követelmények

- **Dokumentumkezelés:** Szöveges PDF és Markdown bemenet; oldalszám, szakaszazonosító, kiadás és kiegészítő rögzítése.
- **Válaszadás megbízhatósága:**
  - Elégtelen forrás esetén a rendszer jelzi, hogy a válasz nem állapítható meg.
  - Ellentmondó forrásoknál választást kér vagy feloldatlan kérdést jelez.
  - Házi szabályok elkülönített jelölése.
- **Biztonság és integritás:**
  - A dokumentum tartalma adatként kezelendő (nem írhatja felül az alkalmazás utasításait).
  - Verziócsere után nem maradhat elavult forrásra mutató, aktuálisként jelölt válasz.
  - API-kulcsok szerveroldalon maradnak, titkok nem kerülnek a Git repóba.

---

# Kezdeti technikai javaslat

- **Architektúra:** Elkülönített alkalmazáslogika, adattárolás, dokumentumfeldolgozás és MI-integráció.
- **Dokumentumfeldolgozó folyamat:** Stabil szakaszazonosítók, szakaszhierarchia és szakaszok közötti hivatkozások feloldása.
- **Hibrid keresés:** Kulcsszavas és szemantikus jelöltek egyesítése, majd indokolt szabállyal történő újrarangsorolás.
- **Adatvédelem és hibatűrés:** Reszponzív webes felület tartós tárolással; az MI elérhetetlensége nem okozhat adatvesztést.

---

# A 2. félév megvalósítási terve

- **1. Dokumentumfeldolgozás:** PDF/Markdown elemző, szakaszhierarchia- és belső hivatkozás-kezelő megvalósítása.
- **2. Keresési motor (RAG):** Alkalmazhatósági szűrés (kiadás/kiegészítő szerint), hibrid visszakeresés és újrarangsorolás.
- **3. Webalkalmazás és tárolás:** Reszponzív felület, forráskörnyezet-megjelenítő, kérdés- és visszajelzés-mentés.
- **4. Kiértékelés és mérés:**
  - Rögzített méretű darabolás vs. szakaszhierarchia-alapú megoldás összehasonlítása.
  - Kulcsszavas, szemantikus és kombinált keresés mérése.
  - Kézzel ellenőrzött tesztkészleten: találati arány, hivatkozások tartalmi helyessége, visszautasítások indokoltsága és késleltetés.

---

# Nyitott kockázatok

- **Visszakeresési pontosság:** A több szakaszt igénylő kérdéseknél a teljes bizonyítékkészlet megtalálása.
- **Hivatkozások valódisága:** Egy létező szakaszra mutató hivatkozás nem garantálja, hogy alátámasztja az állítást (külön tartalmi ellenőrzés szükséges).
- **Verziókövetés:** Dokumentumcsere vagy index-újraépítés után az elavult válaszok helyes elkülönítése.
- **PDF-feldolgozás:** Oldalszámok és szakaszszerkezet pontos kinyerése eltérő formátumú szabálykönyvekből.
- **Jogi megfelelőség:** A teszteléshez használt szabálykönyvek felhasználási feltételeinek tisztázása.

---

# Következő lépések

- **Tesztkészlet összeállítása:** Kézzel ellenőrzött kérdés–válasz–forrás minták (beleértve hiányos adatokat és kiegészítőből eredő eltéréseket).
- **Dokumentumok kiválasztása:** Felhasználási feltételek ellenőrzése a minta szabálykönyveknél.
- **Prototípus elkészítése:** Szakaszhierarchiát és hivatkozásokat kezelő feldolgozó implementálása.
- **Repozitórium előkészítése:** Git repó struktúra kialakítása futtatási útmutatóval és reprodukálható mérési keretrendszerrel.