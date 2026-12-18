# StudyHelper
Agile Project

 # StudyHelper (StudyBuddy) — Agiilne Tarkvaraprojekt

## Projekti kirjeldus
* **Eesmärk:** Lihtne veebirakendus tudengitele ja õppijatele digitaalsete mälukaartide (*flashcards*) loomiseks ja haldamiseks.
* **Probleem:** Õppematerjalid on tihti laiali ning paberkaartide tegemine on aeglane. StudyHelper võimaldab salvestada küsimused ja vastused andmebaasi, et need ei kaoks lehe värskendamisel.
* **Tehnoloogiad:** HTML, CSS, JavaScript (frontend), Java Spring Boot (backend), H2 / SQL (andmebaas)

---

## 1. Valitud metoodika ja põhjendus
Projekt on läbi viidud **kohandatud Solo-Kanban** metoodika järgi (koos MVP-iteratsioonide elementidega).

**Miks just see metoodika sobib?**
* **Üks arendaja:** Klassikalise Scrumi tseremooniad muutuvad üksi tehes formaalsuseks. Kanban keskendub töövoole (*To Do → In Progress → Done*) ja piirab korraga pooleli olevate ülesannete arvu (WIP-limiit).
* **Paindlikkus algajale:** Kuna backendi ja andmebaasi (CORS, API päringud, SQL) ühendamise ajakulu on raske täpselt ennustada, võimaldab Kanban liigutada teisejärgulised funktsioonid (kustutamine, unikaalsed ID-d, kasutajakontod) sujuvalt backlog'i, ilma et kogu plaan laguneks.
* **Fookus MVP-le:** Esmalt luuakse töötav põhifunktsioon (loomine → salvestamine → kuvamine) ja alles seejärel lisafunktsioonid[cite: 1, 2, 3].

---

## 2. Tiimiliikmed ja rollid
Kuna tegemist on individuaalse õppeprojektiga, täidab üks liige kõiki metoodika rolle:

| Liige | Metoodika roll | Vastutusala |
| :--- | :--- | :--- |
| **Sofija Beljakova** | **Product Owner** | Määrab MVP piirid, prioriteedid ja backlog'i sisu. |
| **Sofija Beljakova** | **Scrum Master / Flow Coordinator** | Haldab projektitahvlit, jälgib takistusi (*blockers*) ja viib läbi retrospektiive. |
| **Sofija Beljakova** | **Arendaja & Testija (Dev/QA)** | Frontend (HTML/CSS/JS), Backend (Java Spring Boot), andmebaas (H2/SQL), testimine ja Git-commit'id[cite: 1, 2]. |

---

## 3. Projektihaldus: Backlog, kasutajalood, hinnangud ja tahvel
Töö käik on jälgitav projektihaldustarkvaras (**Trello / GitHub Projects**), kus on veerud: `Backlog`, `To Do`, `In Progress`, `Done`.

### Kasutajalood ja hinnangud (kokku ~21 tundi)
| ID | Kasutajalugu / Ülesanne | Hinnang | Staatus |
| :--- | :--- | :---: | :--- |
| **US-1** | Kasutajana tahan luua uusi flashcard'e (küsimus ja vastus), et saaksin õppematerjali üles märkida. | 5 h (Frontend) | Done |
| **US-2** | Kasutajana tahan, et kaardid salvestataks andmebaasi, et need ei kaoks lehe värskendamisel. | 7–8 h (Backend) + 4–8 h (SQL/H2)* | Done |
| **QA-1** | Põhivoo käsitsi testimine ja API ühenduse (GET/POST, CORS) kontroll. | 1–4 h* | In Progress |
| **US-3** | Kasutajana tahan kaarte kustutada unikaalse ID alusel, et hoida nimekiri korras. | Backlog | To Do / Future |
| **US-4** | Kasutajana tahan olemasolevaid kaarte muuta. | Backlog | Future |

*\*Hinnangud põhinevad esialgsel ajaplaanil (~21 h).*

### Valmis-definitsioon (*Definition of Done*)
Üks lugu loetakse valminuks, kui:
1. Kood on laetud Giti repositooriumisse (`main` harusse).
2. Kasutajaliides on selge ja arusaadav.
3. Põhifunktsioon töötab käsitsi testimisel ilma kriitiliste vigadeta[cite: 1, 2].

---

## 4. Töö käik: Standupid, ülevaated ja retrospektiivid

### Standup 1 (Algusetapp)
* **Tehtud:** Põhiline HTML/CSS paigutus ja kaartide loomise vorm.
* **Käimas:** Kaartide salvestamine (algul *localStorage*, seejärel üleminek andmebaasile) ja kustutamise loogika planeerimine.
* **Takistused:** Kustutamisnupu testimisel kustus vale kaart unikaalsete ID-de puudumise tõttu.
* **Otsus / Muutus:** Kustutamise funktsioon lükati tagasi Backlog'i, et keskenduda esmalt stabiilsele salvestamisele andmebaasi[cite: 2].

### Standup 2 (Backend ja andmebaasi ühendamine)
* **Tehtud:** Java Spring Boot backend ühendatud H2 andmebaasiga; kaardid püsivad alles pärast lehe värskendamist.
* **Käimas:** Frontendi JavaScripti (`fetch`) ühendamine REST API otspunktidega (`GET` / `POST /api/cards`).
* **Takistused:** Risk CORS-i piirangute tekkeks erinevate portide vahel.
* **Otsus / Muutus:** Kasutada Spring Booti `@CrossOrigin` annotatsiooni ja hoida fookus MVP-l (ei lisata disainiefekte enne API toimimist)[cite: 2].

### Sprindi ülevaade (*Review*) ja retrospektiiv (*Retrospective*)
* **Mis läks hästi:** MVP põhistsenaarium (kaardi loomine ja andmete püsivus) on selgelt piiritletud ja realiseeritud.
* **Mis oli keeruline:** Üksi töötades võttis andmebaasi ja CORS-i vigade silumine oodatust rohkem aega.
* **Mida muutsime:** Lisasime range WIP-piirangu (korraga 1 põhiülesanne `In Progress` veerus) ja hoidsime lisafunktsioonid (kustutamine, muutmine) eraldi tulevaste iteratsioonide all[cite: 1, 2, 3].

---

## 5. Lingid ja ekraanipildid
* **Giti repositoorium:** `https://github.com/SofijaBeljakova/StudyHelper.git`
* **Projektihaldus (Board / Backlog):** `[Lisa siia Trello või GitHub Projects link]`

### Ekraanipildid
* *[Lisa ekraanipilt 1: Backlog koos kasutajalugude ja hinnangutega]*
* *[Lisa ekraanipilt 2: Kanban tahvel (To Do / In Progress / Done)]*
