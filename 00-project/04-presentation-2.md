---
title: "Társasjáték-szabálymagyarázó alkalmazás"
author: "Sári Dávid projektje (2026-SD-02)"
---

# Társasjáték-szabálymagyarázó alkalmazás
## Részletes projektterv és specifikáció

---

# A specifikáció összefoglalása

- **Cél:** Mobilon is használható, reszponzív webalkalmazás társasjáték-szabályok helyzetfüggő értelmezésére.
- **Alapelv:** Minden MI-válasz kizárólag visszakeresett forrásokon (oldalszám, szakaszazonosító) alapulhat.
- **Kontextus-izoláció:** Szigorú szűrés játékra, kiadásra, kiegészítőkre és házi szabályokra.
- **Adatbiztonság:** Tartós tárolás verziókövetéssel; elavult válaszok nem jelenhetnek meg aktuálisként dokumentumcsere után.

---

# Fő felhasználói utak

1. **Kontextus beállítása:** Játék, kiadás, kiegészítők és házi szabályok kiválasztása.
2. **Kérdezés és pontosítás:** Helyzetleírás megadása; hiányzó adat esetén az MI visszakérdez.
3. **Bizonyíték-ellenőrzés:** Válasz megtekintése, hivatkozásra kattintva az eredeti szabálykönyvi szövegkörnyezet megnyitása.
4. **Visszacsatolás:** Kérdés és saját megjegyzés mentése, hibás válaszok megjelölése verziókövetéssel.

---

# Fő követelmények

- **Dokumentumfeldolgozás:** Szöveges PDF és Markdown bemenet bontása stabil szakaszazonosítókkal és belső kereszthivatkozások feloldásával.
- **Hibrid visszakeresés:** Kulcsszavas és szemantikus találatok egyesítése, majd indokolt szabállyal történő újrarangsorolása.
- **Konfliktuskezelés:** Ellentmondó szabályoknál választás kérése; elégtelen forrásnál a válasz elutasítása (hallucináció tiltása).
- **Architektúra:** Felület, adattárolás és MI-logika szétválasztása; prompt injection elleni védelem.

---

# Kezdeti technikai javaslat

- **Frontend (Mobil / Web UI):** **React + Tailwind CSS** *(2. opció: SvelteKit)* — REST API-n keresztül kapcsolódik a backendhez.
- **Backend & RAG-motor:** **Python (FastAPI) + LlamaIndex** *(2. opció: LangChain)* — vezérli a dokumentum-feldolgozást, a keresést és az MI-hívásokat.
- **Dokumentum-feldolgozás:** **PyMuPDF (fitz)** *(2. opció: Docling)* — kinyeri a PDF/MD szakaszokat és oldalszámokat az adatbázisba.
- **Adattárolás & Keresés:** **PostgreSQL + pgvector** *(2. opció: ChromaDB)* — kezeli a relációs adatokat, valamint a kulcsszavas és vektoros keresést.
- **LLM Szolgáltató:** **OpenAI API (GPT-4o / 4o-mini)** *(2. opció: Claude 3.5 Sonnet)* — a visszakeresett források alapján generálja a válaszokat.

---

# A 2. félév megvalósítási terve

1. **Sprint:** Alapok és Dokumentum-feldolgozó Pipeline
2. **Sprint:** Hibrid Keresőmotor és LLM Integráció
3. **Sprint:** Reszponzív Webes Felület
4. **Sprint:** Kutatás, Mérések és Összehasonlító Elemzés
5. **Sprint:** Stabilizálás, Verziókezelés és Átadás
---

# Nyitott kockázatok

- **PDF struktúra-vesztés:** Többhasábos vagy komplex tördelésű PDF-eknél sérülhet az oldalszám és a szakaszazonosító.
- **Ál-hivatkozások:** Az LLM létező szakaszra hivatkozik, de az tartalmilag nem támasztja alá az állítást.
- **Kiadások keveredése:** Kiegészítők és alapjáték szabályainak ütközése vagy téves összemosása a keresés során.
- **Szerzői jogok:** Kereskedelmi társasjáték-szabálykönyvek felhasználási feltételei a tesztelés során.

---

# Következő lépések

- **Jogtiszta mintaadatok kiválasztása:** 2–3 eltérő szerkezetű, nyilvánosan elérhető szabálykönyv (pl. CC-licencű vagy kiadó által szabadon közzétett PDF/Markdown) beszerzése és jogi ellenőrzése.
- **Adatmodell véglegesítése:** A dokumentumverziókat, szakaszokat és felhasználói visszajelzéseket tároló adatbázis-séma megtervezése.
- **Prototípus indítása:** Git-repozitórium inicializálása, a Docker-alapú PostgreSQL + pgvector környezet és a FastAPI alapváz felállítása.
- **Mérési metrikák rögzítése:** A kézzel ellenőrzött kérdés–válasz–forrás tesztkészlet első verziójának összeállítása.