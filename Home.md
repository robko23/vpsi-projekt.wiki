# Konkrétnější specifikace
## Team:
- Robin – Backend
- Ondra – SWI
- Kuba – Frontend
- Martin – SWI
- Michal – Manažer/analytik/CEO

## Zadání ze Školy:
Každý tým má 15 min slot, kdy bude reflektovat minimálně:
- Co se udělalo a co se plánuje dělat a feedback od zákazníka - Postupně se pracuje na požadavcích, architektuře, funkčnosti, atd atd. – agilní vývoj
- Rychlé představení / retrospektiva procesů vývoje - jak má nastavenou spolupráci (role, postupy, nástroje), jaké technologie, jaké postupy vývoje (vodopádový model? agilní vývoj), jaké jsou problémy z hlediska procesů a na co se zaměří do další prezentace.

## Návrh:
### Z otázek
Jako polar flow (nebo podobné) + na hlavní obrazovce na kalendáři dvě tlačítka plánování tréninků a plnění kalorických plánů bez řešení druhu energetického zdroje (grafika odlišností od polar flow není definovaná můžem jak chcem). Obecně inspirovat se vzhledem ale nelpí na tom konkrétně. U tréninku stačí základních 6 údajů číselných na začátku stránky. Technologie jsou na nás. 

### Ze psané specifikace
- Spojení s hodinkami a export tréninků se základními informacemi – rozkliknutí z kalendáře viz. obr.
- Tvorba tréninkových plánů do kalendáře na hlavní obrazovce - v detailu cviky, počet opakování, série.
- Tvorba jídelníčku – jen kalorické cíle naplánovat a možná sledovat jejich plnění (konkrétní spracování je jim fuk)
- Možnost sdílet úspěchy s ostatními (interní fórum nebo sociální sítě) – záložka nahoře v menu. S komentováním a lajkováním
- Bezpečnost jen https a dodržet GDPR a zabezpečit hesla.
- Registrace přes e-mail a heslo. Uživatel vyplní osobní údaje (věk, váha, výška, cíle) při tvorbě profilu ale dostupné i z nastavení.
- Možnost přihlášení přes sociální sítě (např. Google, Facebook) je vítána, ale není nutností (když není nutností sral bych na to).
- Historie tréninků a statistiky výkonů. Nastavení aplikace (jazyk, jednotky, soukromí).
- Notifikace (na komentáře a odpovědi při sdílení i jiné)
- Kód bude dobře dokumentovaný, strukturovaný a verzován. Připravenost na budoucí rozšíření (modulární architektura).
- Dodržování základních pravidel přístupnosti (dostatečný kontrast, alternativní texty pro obrázky).
- Optimalizace pro různé platformy (mobil, tablet, desktop) a následná podpora.

### Funkční analýza
- Kdo? Zájemci o sport, popřípadě sportovci pro monitorování aktivity
- Co? Strukturovaná data v rámci uživatelských vstupů, popřípadě reakce na signály od klienta
- Kde? Mobilní telefony, webová rozhraní, hodinky
- Kdy? Před a po sportovní aktivitě
- Jak? V rámci HTTP požadavků a následné serializaci a uložení do databáze
- Proč? Zvýšení informovanosti uživatele o sportovních aktivitách

### Usecase
![UseCase](https://github.com/user-attachments/assets/689b1f47-9bc6-4987-ab9a-d6fd85a9d9f1)

### User stories
- Jako uživatel se chci zaregistrovat do aplikace a vyplnit základní údaje, abych mohl sledovat svůj pokrok.
- Jako uživatel chci mít možnost přidat do svého plánu nové cviky, abych si mohl vytvořit trénink na míru.
- Jako uživatel chci synchronizovat data z chytrých hodinek (prostřednictvím webových API), abych nemusel ručně zadávat spálené kalorie a kroky.
- Jako uživatel chci dostávat upozornění, když mám naplánovaný trénink, abych na něj nezapomněl.
- Jako uživatel chci vidět statistiky mého pokroku v čase (grafy a přehledy), abych věděl, jestli se zlepšuji.

### Aktivitní diagramy
![Activity1](https://github.com/user-attachments/assets/0ffb3204-8816-49e9-af34-81b6994a4b15)
![Activity2](https://github.com/user-attachments/assets/bb23fb5b-82d1-4b96-81a7-8c45729f0393)

### Sekvenční diagramy
![Snímek obrazovky z 2025-03-10 08-15-58](https://github.com/user-attachments/assets/a1a111a4-b456-4516-a441-73f84883e29d)
### Technologie
Rozhodli jsme se začít v pythonu a použijeme asi django jako REST api. Na tvorbu frontedndu (webové stránky) využijeme HTML.

### Grafická předloha
Screenshoty z polar flow jsou jen pro návrh rozložení styl můžeme určit odlišný. Pro jednotnost řekněme že to budeme stylizovat do modré barvy (zadavatel nespecifikoval a je mu to fuk)

![Snímek obrazovky z 2025-03-03 16-52-31](https://github.com/user-attachments/assets/d4f22ab2-f7e6-4e12-8331-b4fa7b9a0045)

![Snímek obrazovky z 2025-03-03 16-51-22](https://github.com/user-attachments/assets/394c38bd-523e-4791-9583-cea81e2cbe52)

![Snímek obrazovky z 2025-03-04 10-00-31](https://github.com/user-attachments/assets/942c12db-8201-47b7-9e50-94c7d31315bf)

![Snímek obrazovky z 2025-03-04 10-01-50](https://github.com/user-attachments/assets/2f3e58ef-5ead-40f6-973c-96b44aa647bb)


