---
title: "Társasjáték-szabálymagyarázó alkalmazás"
author: "Sári Dávid projektje (2026-SD-02)"
theme: default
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

# Kezdeti technikai javaslat (Tech Stack)

```mermaid
flowchart TD
  UI["<b>Frontend (Mobil / Web UI)</b><br/>1. opció: React + Tailwind CSS<br/>2. opció: SvelteKit + Tailwind CSS"]
  API["<b>Backend & RAG-motor</b><br/>1. opció: Python (FastAPI) + LlamaIndex<br/>2. opció: Python (FastAPI) + LangChain"]
  
  subgraph Adat és Feldolgozás
    direction LR
    PARSER["<b>Dokumentum-feldolgozás</b><br/>1. opció: PyMuPDF (fitz)<br/>2. opció: Docling"]
    DB["<b>Adattárolás & Hibrid Keresés</b><br/>1. opció: PostgreSQL + pgvector<br/>2. opció: PostgreSQL + ChromaDB"]
  end

  LLM["<b>LLM Szolgáltató</b><br/>1. opció: OpenAI API (GPT-4o / 4o-mini)<br/>2. opció: Anthropic Claude 3.5 Sonnet"]

  UI <-->|REST API| API
  API -->|PDF / MD bontás| PARSER
  PARSER -->|Szakaszok & Vektorok| DB
  API <-->|Kulcsszavas + Szemantikus keresés| DB
  API <-->|Kontextus + System Prompt| LLM
```

---

# A 2. félév megvalósítási terve

1. **1–3. hét (Dokumentum-pipeline):** PDF/Markdown parser, szakaszhierarchia- és kereszthivatkozás-feloldó megírása, PostgreSQL + pgvector séma kialakítása.
2. **4–6. hét (Hibrid RAG és LLM):** Kulcsszavas + szemantikus keresés egyesítése, újrarangsoroló logika, visszakérdező és konfliktuskezelő promptok fejlesztése.
3. **7–9. hét (Webes felület):** Mobilbarát React/SvelteKit kliens, hivatkozás-megnyitó oldalpanel, megjegyzés- és hibajelző funkciók.
4. **10–12. hét (Kutatás és mérés):** Tesztkészlet összeállítása, darabolási és keresési stratégiák összehasonlítása, késleltetés és pontosság mérése.
5. **13–14. hét (Véglegesítés):** Verziócsere-tesztek, dokumentáció, futtatási útmutató és prezentáció véglegesítése.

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