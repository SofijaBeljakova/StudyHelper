# StudyHelper — Agiilne Tarkvaraprojekt

## Projekti kirjeldus
- **Eesmärk:** Lihtne veebirakendus tudengitele ja õppijatele digitaalsete mälukaartide (*flashcards*) loomiseks ja haldamiseks.
- **Probleem:** Õppematerjalid on tihti laiali ning paberkaartide tegemine on aeglane. StudyHelper võimaldab salvestada küsimused ja vastused andmebaasi, et need ei kaoks lehe värskendamisel.
- **Tehnoloogiad:** HTML, CSS, JavaScript (frontend), Java Spring Boot (backend), H2 / SQL (andmebaas)

---

## 1. Valitud metoodika ja põhjendus
Viisin projekti läbi **kohandatud Solo-Kanban** metoodika järgi (koos MVP-iteratsioonide elementidega).

**Miks just see metoodika mulle sobib?**
- **Üks arendaja:** Klassikalise Scrumi tseremooniad muutuvad üksi tehes formaalsuseks. Kanban keskendub töövoole (*To Do → In Progress → Done*) ja piirab korraga pooleli olevate ülesannete arvu (WIP-limiit).
- **Paindlikkus algajale:** Kuna backendi ja andmebaasi (CORS, API päringud, SQL) ühendamise ajakulu on raske täpselt ennustada, võimaldas Kanban mul liigutada teisejärgulised funktsioonid (kustutamine, unikaalsed ID-d, kasutajakontod) sujuvalt backlog'i, ilma et kogu plaan oleks lagunenud.
- **Fookus MVP-le:** Esmalt lõin töötava põhifunktsiooni (loomine → salvestamine → kuvamine) ja alles seejärel lisasin või planeerisin lisafunktsioone.

---

## 2. Tiimiliikmed ja rollid
Kuna tegemist on individuaalse õppeprojektiga, täidan kõiki metoodika rolle üksi:

| Liige | Metoodika roll | Vastutusala |
| :--- | :--- | :--- |
| **Sofija Beljakova** | **Product Owner** | Määran MVP piirid, prioriteedid ja backlog'i sisu. |
| **Sofija Beljakova** | **Scrum Master / Flow Coordinator** | Haldan projektitahvlit, jälgin takistusi (*blockers*) ja viin läbi retrospektiive. |
| **Sofija Beljakova** | **Arendaja & Testija (Dev/QA)** | Teostan frontendi (HTML/CSS/JS), backendi (Java Spring Boot), andmebaasi (H2/SQL), testimise ja Git-commit'id. |

---

## 3. Projektihaldus: Backlog, kasutajalood, hinnangud ja tahvel
Minu töö käik on jälgitav projektihaldustarkvaras (**GitHub Projects**), kus on veerud: `Backlog`, `To Do`, `In Progress`, `Done`.

### Kasutajalood ja hinnangud (kokku ~21 tundi)
| ID | Kasutajalugu / Ülesanne | Hinnang | Staatus |
| :--- | :--- | :---: | :--- |
| **US-1** | Kasutajana tahan luua uusi flashcard'e (küsimus ja vastus), et saaksin õppematerjali üles märkida. | 5 h (Frontend) | Done |
| **US-2** | Kasutajana tahan, et kaardid salvestataks andmebaasi, et need ei kaoks lehe värskendamisel. | 7–8 h (Backend) + 4–8 h (SQL/H2)* | Done |
| **QA-1** | Põhivoo käsitsi testimine ja API ühenduse (GET/POST, CORS) kontroll. | 1–4 h* | In Progress |
| **US-3** | Kasutajana tahan kaarte kustutada unikaalse ID alusel, et hoida nimekiri korras. | Backlog | To Do / Future |
| **US-4** | Kasutajana tahan olemasolevaid kaarte muuta. | Backlog | Future |

*\*Hinnangud põhinevad minu esialgsel ajaplaanil (~21 h).*

### Valmis-definitsioon (*Definition of Done*)
Loen ühe loo valminuks, kui:
1. Olen koodi laadinud Giti repositooriumisse (`main` harusse).
2. Kasutajaliides on selge ja arusaadav.
3. Põhifunktsioon töötab käsitsi testimisel ilma kriitiliste vigadeta.

---

## 4. Töö käik: Standupid, ülevaated ja retrospektiivid

### Standup 1 (Algusetapp)
- **Tehtud:** Lõin põhilise HTML/CSS paigutuse ja kaartide loomise vormi.
- **Käimas:** Tegelen kaartide salvestamisega (algul *localStorage*, seejärel üleminek andmebaasile) ja planeerin kustutamise loogikat.
- **Takistused:** Kustutamisnupu testimisel kustus vale kaart unikaalsete ID-de puudumise tõttu.
- **Otsus / Muutus:** Lükkasin kustutamise funktsiooni tagasi Backlog'i, et keskenduda esmalt stabiilsele salvestamisele andmebaasi.

### Standup 2 (Backend ja andmebaasi ühendamine)
- **Tehtud:** Ühendasin Java Spring Boot backendi H2 andmebaasiga; kaardid püsivad alles pärast lehe värskendamist.
- **Käimas:** Ühendan frontendi JavaScripti (`fetch`) REST API otspunktidega (`GET` / `POST /api/cards`).
- **Takistused:** Risk CORS-i piirangute tekkeks erinevate portide vahel.
- **Otsus / Muutus:** Otsustasin kasutada Spring Booti `@CrossOrigin` annotatsiooni ja hoida fookuse MVP-l (ma ei lisa disainiefekte enne API toimimist).

### Sprindi ülevaade ja retrospektiiv 
- **Mis läks hästi:** Piiritlesin ja realiseerisin selgelt MVP põhistsenaariumi (kaardi loomine ja andmete püsivus).
- **Mis oli keeruline:** Üksi töötades võttis andmebaasi ja CORS-i vigade silumine oodatust rohkem aega.
- **Mida muutsin:** Lisasin range WIP-piirangu (korraga 1 põhiülesanne `In Progress` veerus) ja hoidsin lisafunktsioonid (kustutamine, muutmine) eraldi tulevaste iteratsioonide all.

---

## 5. Lingid ja ekraanipildid
* **Giti repositoorium:** `https://github.com/SofijaBeljakova/StudyHelper.git`
* **Projektihaldus (Board / Backlog):** `https://github.com/users/SofijaBeljakova/projects/3`


