![Panorama přístavu Portofino v Itálii](https://upload.wikimedia.org/wikipedia/commons/6/6d/Portofino_Panorama.jpg)

*[Portofino Panorama](https://commons.wikimedia.org/wiki/File:Portofino_Panorama.jpg) · Blackfalcon, 2006 · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) · beze změn*

# Jan Zaremba · Port of Fino

Vyvíjím nástroje pro práci s řečí, dokumenty a týmovými službami. Zaměřuji se na situace, kdy data mají zůstat na zařízení uživatele. U každého řešení mě zajímá, jak poznat chybu dřív, než se podle výsledku někdo rozhodne.

> Text a rozvržení tohoto portfolia vygenerovala AI na základě mých projektů a dokumentace.

[Profil na jednu stranu](Port-of-Fino-Jan-Zaremba.pdf) · [Katalog 56 prací](Katalog.pdf) · [Profil na GitHubu](https://github.com/JanZaremba)

<details><summary>English summary</summary>

I build local AI and web tools for speech, documents and team workflows. My work includes offline transcription, Czech–Vietnamese speech processing, anonymisation and meeting-room bookings. I use AI assistants in development and documentation. AI generated this portfolio’s text and layout from my projects and notes.

</details>

## Šest vybraných projektů

### Kanarek — Přepis bez odesílání zvuku

**Nástroj · Python · NVIDIA Canary**

Pro dlouhé nahrávky jsem připravil dělení na úseky a přepis na CPU. Doplnil jsem normalizaci hlasitosti a kontrolu kvality.

> U tiché odpovědi po hlasité otázce porovnávám přepis před úpravou hlasitosti a po ní. Rozhoduje shoda s nahrávkou.

### Golem — Kontrola textu před zpracováním

**Prototyp · FastAPI · Ollama**

Mezi formulář a lokální model jsem vložil anonymizaci a kontrolu délky vstupu. Uživatel tak může omezit množství předávaných údajů.

> Příklad vstupu „Eva Nová volá v pátek“ a zamýšlený výstup „[OSOBA] volá v pátek“. Zbývá ověřit, že text neprozrazuje identitu jinak.

### Modulární portál — Rezervace a služby na jednom místě

**Prototyp · Python · HTML**

Oddělil jsem společnou navigaci od modulů pro rezervace a diskusi. U přesunů schůzek jsem připravil testy kapacity a vybavení.

> Při přesunu osmi lidí do místnosti pro šest má systém změnu odmítnout a zachovat původní rezervaci. Jde o očekávané chování.

### Duna — Čeština a vietnamština v jedné nahrávce

**Experiment · Přepis · překlad · A/B**

Porovnávám různé způsoby dělení zvuku před přepisem a překladem. Cílem je odlišit chybu při rozdělení vět od chyby samotného modelu.

> Stejnou větu zpracuji vcelku a rozdělenou uprostřed. V obou výsledcích sleduji, jestli nezmizela část sdělení.

### Anonymizátor — Ochrana údajů v českých dokumentech

**Prototyp · Pseudonymizace · testy**

Připravil jsem testovací texty pro dva druhy chyb. Nástroj může přehlédnout citlivý údaj nebo naopak odstranit informaci potřebnou pro pochopení textu.

> Ve větě „Jana bydlí v ulici Na Výsluní“ je potřeba odděleně posoudit jméno i adresu. Samotné skrytí jména nestačí.

### Monitoring živých titulků — Hledání událostí v dlouhém vysílání

**Prototyp · Titulky · klíčová slova**

Zpracovávám živé titulky televizních a parlamentních přenosů. Výskyty vybraných slov pomáhají dohledat pasáž k následné kontrole.

> Výskyt slova „rozpočet“ označí místo k přečtení. Teprve okolní věty ukážou, zda řečník skutečně mluvil o sledovaném tématu.

Při vývoji a dokumentaci využívám také AI asistenty. Ukázky jsou ilustrační a neobsahují pracovní data. Zdrojové kódy projektů zůstávají soukromé.

## Katalog 56 prací

Stav podle podkladů ze 4. prosince 2026. Související verze jsou sloučené. Uvedená fáze ani přítomnost testů nepotvrzují provozní nasazení. Aktuální údržbu nehodnotím.

- [Řeč a vícejazyčné zpracování](#oblast-1) · 13
- [Dokumenty, vyhledávání a soukromí](#oblast-2) · 9
- [Webové aplikace a týmová práce](#oblast-3) · 11
- [Správa IT a automatizace](#oblast-4) · 8
- [Video, vizualizace a interaktivní tvorba](#oblast-5) · 7
- [Výuka a autorské weby](#oblast-6) · 8

<a name="oblast-1"></a>

### Řeč a vícejazyčné zpracování

| Projekt | Fáze nebo typ | Účel a přínos | Co je doloženo |
|---|---|---|---|
| Kanarek | Nástroj | Dlouhou nahrávku rozdělí na úseky a přepíše na CPU bez připojení k internetu. Připravil jsem i kontrolu kvality a varianty pro rozlišení hlasů a ONNX. | Popis použití |
| Zápis z porad | Prototyp | Whisper převádí řeč na text a Ollama z něj připravuje strukturovaný zápis. Účastník může zkontrolovat návrh místo ručního přepisu celé porady. | Pracovní verze |
| Přepisovač | Prototyp | Série verzí pro zpracování zvuku z mikrofonu. Slouží k porovnání různých postupů při průběžném přepisu. | Pracovní verze |
| Přepis s rozlišením mluvčích | Prototyp | Spojuje český přepis s informací o tom, kdo kdy mluvil. Výstupem je text, webový přehled nebo titulky. Obnova celé služby čeká na ověření závislostí. | Pracovní verze |
| Duna | Experiment | Porovnává dělení zvuku, přepis a překlad češtiny a vietnamštiny. Dvě varianty umožňují sledovat, jak se mění kvalita výsledku. | Pracovní podklady |
| Směrování podle jazyka | Experiment | Podle rozpoznaného jazyka vybírá cestu pro český nebo vietnamský přepis. Cílem je omezit chyby při střídání jazyků. | Pracovní podklady |
| NeMo a DiariZen | Experiment | Zkoumám, kde v nahrávce končí řeč jednoho člověka a začíná další. Tyto hranice pomáhají rozdělit rozhovor na jednotlivé repliky. | Pracovní podklady |
| Pyannote a VoxLingua | Experiment | Propojuje rozlišení hlasů s detekcí jazyka. U vícejazyčného rozhovoru tak lze určit, kterým jazykem je konkrétní úsek veden. | Pracovní podklady |
| Parakeet | Experiment | Ověřuje přepis dlouhých nahrávek a variantu pro běhové prostředí ONNX. Cílem je porovnat různé možnosti zpracování stejného zvuku. | Pracovní podklady |
| Sherpa-ONNX | Experiment | Zkouší přepis a rozlišení mluvčích na místním zařízení pro situace, kdy nahrávka nemá opustit počítač. | Pracovní podklady |
| Nemotron a Gemma | Experiment | Porovnání českých a vietnamských přepisů v několika vývojových verzích. Umožňuje dohledat, která úprava vedla k odlišnému textu. | Pracovní podklady |
| Průběžný přepis | Experiment | Varianty s Whisperem a SimulStreaming zkoumají, jak brzy zobrazit první slova a kdy má smysl předchozí text opravit. | Pracovní podklady |
| Syntéza řeči | Prototyp | Webové rozhraní s technologií Piper převádí text na mluvené slovo. Doplňuje jej průzkum dostupných českých hlasů. | Pracovní verze |

<a name="oblast-2"></a>

### Dokumenty, vyhledávání a soukromí

| Projekt | Fáze nebo typ | Účel a přínos | Co je doloženo |
|---|---|---|---|
| Golem | Prototyp | Webové rozhraní pro lokální modely Ollama. Před předáním textu modelu zařazuje anonymizaci a kontrolu délky vstupu. Výsledek anonymizace vyžaduje lidskou kontrolu. | Pracovní verze |
| Anonymizátor | Prototyp | Nahrazuje citlivé údaje v českých dokumentech. Testovací texty pomáhají odhalit přehlédnuté údaje i případy, kdy nástroj skryl příliš mnoho. | Testy v projektu |
| Chytré hledání v příručkách | Experiment | Vyhledá relevantní pasáže dokumentace a poskytne je modelu jako podklad pro odpověď. Uživatel se může ptát vlastními slovy. | Pracovní podklady |
| Hodnocení vyhledávání | Experiment | Sestavuje sady otázek nad dokumenty a porovnává výsledky různých verzí vyhledávače. Pomáhá najít témata, kde vyhledávání selhává. | Pracovní podklady |
| Offline editor PDF | Nástroj | Umožňuje upravit PDF lokálně. Pro naskenované podklady počítá také s volitelným rozpoznáváním textu. | Popis použití |
| Archivní PDF | Prototyp | Přenosné nástroje pro práci s formátem PDF/A. Cílem je usnadnit přípravu dokumentů k dlouhodobému uchování. | Pracovní verze |
| Editory šablon | Prototyp | Dvě webové varianty pro práci se šablonami DOTX. Zaměřují se na opakovanou přípravu dokumentů se stejnou strukturou. | Pracovní verze |
| Návrhy odpovědí | Prototyp | Z e-mailu připravuje pracovní návrh odpovědi. Odesílatel může před odesláním zkontrolovat formulace i věcnou správnost. | Pracovní verze |
| Šifrovaná galerie | Prototyp | Generátor sestavuje galerie se šifrovaným obsahem. Zkoumá možnosti sdílení obrazových materiálů s omezeným přístupem. | Pracovní verze |

<a name="oblast-3"></a>

### Webové aplikace a týmová práce

| Projekt | Fáze nebo typ | Účel a přínos | Co je doloženo |
|---|---|---|---|
| Modulární portál | Prototyp | Sdružuje běžné služby týmu do jednoho rozhraní. Několik variant ověřuje, jak oddělit společné jádro, navigaci a jednotlivé moduly. | Varianty a testy |
| Rezervace místností | Prototyp | Řeší kapacitu, vybavení a změny místnosti. Testy pokrývají také přesun schůzky mezi místnostmi. | Testy v projektu |
| Diskusní fórum | Modul | Odděluje prostor pro diskusi od moderátorské správy. Modul má vlastní instalační balíček a postup začlenění do portálu. | Instalační balíček |
| Týmová káva | Modul | Modul pro evidenci účastníků a souhrny společné spotřeby. Připravil jsem balíček pro zkušební nasazení a samostatné rozhraní pro správu. | Instalační balíček |
| Docházka a pohotovosti | Prototyp | Soustředí směny, nepřítomnosti a pohotovosti do společného přehledu. Různé verze zkoušejí, jak zjednodušit plánování služeb. | Pracovní verze |
| Kalendář | Prototyp | Webová ukázka kalendáře se samostatnými testy. Slouží k ověření práce s termíny před propojením s dalšími službami. | Testy v projektu |
| Kontaktní adresář | Prototyp | Varianty adresáře pro budovy a týmy usnadňují dohledání správného kontaktu. Veřejná prezentace neobsahuje skutečné kontakty. | Pracovní verze |
| Asistent technické podpory | Prototyp | Lokální jazykový model pomáhá uživateli popsat závadu a sestavit srozumitelný požadavek pro podporu. Aplikace běží v kontejneru Docker. | Pracovní verze |
| Evidence požadavků | Prototyp | Spojuje formulář a serverovou část pro práci s podněty. Umožňuje zkoušet předání požadavku od uživatele ke správci. | Pracovní verze |
| Přenosná instalace portálu | Prototyp | Příprava instalačního média USB a testů sestavení. Cílem je opakovat instalaci bez ručního skládání všech součástí. | Testy v projektu |
| Návrhy navigace | Návrh | Porovnání variant úvodní stránky, barevnosti a názvů služeb. Cílem je zkrátit cestu k nejčastějším úkonům. | Návrh rozhraní |

<a name="oblast-4"></a>

### Správa IT a automatizace

| Projekt | Fáze nebo typ | Účel a přínos | Co je doloženo |
|---|---|---|---|
| Přehled bezpečnostních upozornění | Nástroj | Dvě verze offline aplikace zpracovávají záznamy CVE a exportují přehledy pro rozhodování o aktualizacích. | Popis použití |
| Inventura zařízení | Prototyp | PowerShell a webové přehledy pomáhají správcům evidovat zařízení, tiskárny a software ve vlastní síti. Výsledky lze dále zpracovat v tabulce. | Pracovní verze |
| Informační panel zařízení | Prototyp | Celoobrazovkový panel v PowerShellu soustředí údaje o počítači na jedno místo pro rychlou orientaci při podpoře. | Pracovní verze |
| Tiskový nástroj | Prototyp | Pythonový projekt pro přípravu tisku. Podle záznamu prošlo devět z devíti testů. Tisk na čisté instalaci Windows zbývá ověřit. | 9 z 9 testů prošlo |
| Provozní přehledy | Prototyp | Konfigurace Grafany a Loki propojuje provozní záznamy s přehledy. Správce může při řešení potíží sledovat události v čase. | Pracovní verze |
| Konverzační integrace | Experiment | Zkouška propojení aplikace s komunikační platformou Webex pomocí bota. Ověřuje možnosti automatizace zpráv. | Pracovní podklady |
| Spolupráce vývojových asistentů | Experiment | Zkouší předávání úloh a kontrolu výsledků mezi asistenty. Součástí je porovnávání variant práce s lokálními modely. | Pracovní podklady |
| Zálohování a obnova projektů | Nástroj | Inventář verzí, automatické zálohy a kontrolní součty umožňují dohledat zdroje a ověřit jejich kopie. Úplná obnova všech aplikací zůstává otevřená. | Popis použití |

<a name="oblast-5"></a>

### Video, vizualizace a interaktivní tvorba

| Projekt | Fáze nebo typ | Účel a přínos | Co je doloženo |
|---|---|---|---|
| VideoTrim | Prototyp | V prohlížeči vybírá a spojuje úseky MP4 bez nahrávání na server a bez překódování. Střih se může posunout k předchozímu klíčovému snímku. | Testy v projektu |
| Monitoring živých titulků | Prototyp | Sleduje výskyt zvolených slov v živých titulcích televizních a parlamentních přenosů. Usnadňuje nalezení relevantních pasáží v dlouhém vysílání. | Pracovní verze |
| Kamerová ukázka s AI | Experiment | Zkoumá, jak model pro obraz a text popisuje scénu z kamery. Zaměřuje se na možnosti i chyby automatického popisu. | Pracovní podklady |
| Digitální akvárium | Prototyp | Scéna v Godotu využívá řízení pohybu jednotlivých ryb a efekty pro plavání. Součástí je i varianta pro zamykací obrazovku. | Pracovní verze |
| Prostorové scény | Experiment | Studie kabiny, výtahu a dalších 3D objektů v Godotu a prohlížeči zkoumají různé způsoby prezentace prostoru a pohybu. | Pracovní podklady |
| Webová obrazová studie | Autorská práce | Webová prezentace kombinuje obrazovou sérii a pět videí. Dochovaly se výstupy, původní skripty pro vykreslení chybějí. | Archivovaný výstup |
| Tiskové štítky | Prototyp | Skript připravuje arch štítků ve formátu A4 jako PDF i tiskový obrázek. Při změně podkladů lze arch vygenerovat znovu. | Pracovní verze |

<a name="oblast-6"></a>

### Výuka a autorské weby

| Projekt | Fáze nebo typ | Účel a přínos | Co je doloženo |
|---|---|---|---|
| Jak hodnotit modely AI | Výuka | Výukové zápisníky ukazují, jak chyby při přípravě dat zkreslují výsledky a jak navrhnout poctivější vyhodnocení modelu. | Výukové příklady |
| Programování s AI | Autorská práce | Článek o tom, jak mohou lidé ve veřejné správě navrhovat drobné pracovní nástroje s pomocí AI a kde potřebují odbornou kontrolu. | Archivovaný výstup |
| AIFACT24 | Autorská práce | Webová esej propojuje otázky sebereflexe umělé inteligence, etiky technologií a ekologických dopadů. | Archivovaný výstup |
| Budoucnost AI | Autorská práce | Autorský web o vztahu technologií, svobody a kontroly a o možnostech komunikace mezi kulturami. | Archivovaný výstup |
| BOTIO | Autorská práce | Webová sci-fi povídka zkoumá propojení lidského mozku s technologiemi a jeho dopad na osobní rozhodování. | Archivovaný výstup |
| K984 | Autorská práce | Článek o kamerách v obchodech otevírá otázku hranice mezi bezpečností a soukromím s odkazem na Orwellův román 1984. | Archivovaný výstup |
| ONID | Autorská práce | Webový text o dinosauřích kostrách jako předmětu investic a o významu jejich dostupnosti pro vědu. | Archivovaný výstup |
| Smysl | Autorská práce | Autorský článek o lidské existenci a vztahu člověka k vesmíru. Součást kolekce krátkých webových textů. | Archivovaný výstup |

## Spojení

[Jan Zaremba na GitHubu](https://github.com/JanZaremba) · Pro pracovní nabídky prosím využijte kontakt v mém životopise.
