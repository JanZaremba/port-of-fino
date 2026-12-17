# Port of Fino · Jan Zaremba

Vyvíjím nástroje pro práci se zvukem, textem a videem. Zajímá mě, co lze zpracovat přímo na počítači uživatele a jak ověřit, že výsledek dává smysl.

[Stručný profil v PDF](Port-of-Fino-Jan-Zaremba.pdf) · [Celý katalog v PDF](Katalog.pdf)

**56 projektů, modulů a autorských prací v šesti oblastech**

- [Řeč a vícejazyčné zpracování](#oblast-1) · 13
- [Dokumenty, vyhledávání a soukromí](#oblast-2) · 9
- [Webové aplikace a týmová práce](#oblast-3) · 11
- [Správa IT a automatizace](#oblast-4) · 8
- [Video, vizualizace a interaktivní tvorba](#oblast-5) · 7
- [Výuka a autorské weby](#oblast-6) · 8

## Čtyři příklady z praxe

### Kanarek · Přepis řeči bez internetu

**Nástroj** · Python · NVIDIA Canary · CPU

Pro dlouhé nahrávky jsem připravil postup, který rozdělí zvuk na kratší úseky a přepíše je přímo na počítači. Doplnil jsem normalizaci hlasitosti a nástroj pro kontrolu kvality přepisu.

> Když se hlasitost mezi mluvčími liší, pomůže před přepisem sjednotit úroveň zvuku. Výsledek je stále potřeba zkontrolovat.

### Golem · Ochrana údajů při práci s AI

**Prototyp** · Python · FastAPI · Ollama

Mezi webový formulář a lokální jazykový model jsem vložil krok pro anonymizaci textu. Aplikace také hlídá, kolik textu může model najednou zpracovat.

> Ukázka s vymyšlenými údaji — „Eva Nová volá v pátek“ se může změnit na „[OSOBA] volá v pátek“. Rozpoznání jmen vyžaduje kontrolu člověkem.

### VideoTrim · Střih videa v prohlížeči

**Testy** · JavaScript · MP4 · H.264

Vytvořil jsem nástroj pro výběr a spojování úseků videa bez odesílání na server. Kopíruje původní snímky bez překódování. Začátek střihu se proto může posunout k předchozímu klíčovému snímku.

> Pokud požadovaný střih připadá na čas 00∶12 a předchozí klíčový snímek je v 00∶10, export může začít o dvě sekundy dříve.

### Rezervace · Přesuny schůzek mezi místnostmi

**Testy** · Python · HTML · automatizované testy

Při práci na rezervačním modulu jsem řešil změnu místnosti, její kapacitu a potřebné vybavení. Připravil jsem testy pro přesun rezervace i pro situace, kdy nová místnost nevyhovuje.

> Příklad testovacího scénáře — schůzka pro osm lidí se přesouvá do místnosti pro šest. Systém má zachovat původní rezervaci, pokud přesun nelze provést.

## Katalog prací

Stav podle podkladů k 4. 12. 2026. Související verze a kopie sdružuji. Uvádím jen práce s doloženým účelem. Fáze popisuje dostupné podklady a sama o sobě nepotvrzuje provoz u uživatelů.

- **Návrh** – popsaný postup nebo rozhraní
- **Experiment** – ověřování metody
- **Prototyp** – pracovní verze
- **Testy** – existují testy, výsledek uvádím jen tam, kde je doložený
- **Nástroj** – popsaný postup použití
- **Balíček** – připraveno k instalaci
- **Výukový materiál** – zpracované příklady
- **Archiv** – dochovaný výstup

<a id="oblast-1"></a>

### Řeč a vícejazyčné zpracování

| Projekt | Fáze | Účel a přínos |
|---|---|---|
| Kanarek | Nástroj | Dlouhou nahrávku rozdělí na úseky a přepíše na CPU bez připojení k internetu. Připravil jsem i kontrolu kvality a varianty pro rozlišení hlasů a ONNX. |
| Zápis z porad | Prototyp | Whisper převádí řeč na text a Ollama z něj připravuje strukturovaný zápis. Účastník může zkontrolovat návrh místo ručního přepisu celé porady. |
| Přepisovač | Prototyp | Série verzí pro zpracování zvuku z mikrofonu. Slouží k porovnání různých postupů při průběžném přepisu. |
| Přepis s rozlišením mluvčích | Prototyp | Spojuje český přepis s informací o tom, kdo kdy mluvil. Výstupem je text, webový přehled nebo titulky. Obnova celé služby čeká na ověření závislostí. |
| Duna | Experiment | Porovnává dělení zvuku, přepis a překlad češtiny a vietnamštiny. Dvě varianty umožňují sledovat, jak se mění kvalita výsledku. |
| Směrování podle jazyka | Experiment | Podle rozpoznaného jazyka vybírá cestu pro český nebo vietnamský přepis. Cílem je omezit chyby při střídání jazyků. |
| NeMo a DiariZen | Experiment | Zkoumám, kde v nahrávce končí řeč jednoho člověka a začíná další. Tyto hranice pomáhají rozdělit rozhovor na jednotlivé repliky. |
| Pyannote a VoxLingua | Experiment | Propojuje rozlišení hlasů s detekcí jazyka. U vícejazyčného rozhovoru tak lze určit, kterým jazykem je konkrétní úsek veden. |
| Parakeet | Experiment | Ověřuje přepis dlouhých nahrávek a variantu pro běhové prostředí ONNX. Cílem je porovnat různé možnosti zpracování stejného zvuku. |
| Sherpa-ONNX | Experiment | Zkouší přepis a rozlišení mluvčích na místním zařízení pro situace, kdy nahrávka nemá opustit počítač. |
| Nemotron a Gemma | Experiment | Porovnání českých a vietnamských přepisů v několika vývojových verzích. Umožňuje dohledat, která úprava vedla k odlišnému textu. |
| Průběžný přepis | Experiment | Varianty s Whisperem a SimulStreaming zkoumají, jak brzy zobrazit první slova a kdy má smysl předchozí text opravit. |
| Syntéza řeči | Prototyp | Webové rozhraní s technologií Piper převádí text na mluvené slovo. Doplňuje jej průzkum dostupných českých hlasů. |

<a id="oblast-2"></a>

### Dokumenty, vyhledávání a soukromí

| Projekt | Fáze | Účel a přínos |
|---|---|---|
| Golem | Prototyp | Webové rozhraní pro lokální modely Ollama. Před předáním textu modelu zařazuje anonymizaci a kontrolu délky vstupu. Výsledek anonymizace vyžaduje lidskou kontrolu. |
| Anonymizátor | Testy | Nahrazuje citlivé údaje v českých dokumentech. Testovací texty pomáhají odhalit přehlédnuté údaje i případy, kdy nástroj skryl příliš mnoho. |
| Chytré hledání v příručkách | Experiment | Vyhledá relevantní pasáže dokumentace a poskytne je modelu jako podklad pro odpověď. Uživatel se může ptát vlastními slovy. |
| Hodnocení vyhledávání | Experiment | Sestavuje sady otázek nad dokumenty a porovnává výsledky různých verzí vyhledávače. Pomáhá najít témata, kde vyhledávání selhává. |
| Offline editor PDF | Nástroj | Umožňuje upravit PDF lokálně. Pro naskenované podklady počítá také s volitelným rozpoznáváním textu. |
| Archivní PDF | Prototyp | Přenosné nástroje pro práci s formátem PDF/A. Cílem je usnadnit přípravu dokumentů k dlouhodobému uchování. |
| Editory šablon | Prototyp | Dvě webové varianty pro práci se šablonami DOTX. Zaměřují se na opakovanou přípravu dokumentů se stejnou strukturou. |
| Návrhy odpovědí | Prototyp | Z e-mailu připravuje pracovní návrh odpovědi. Odesílatel může před odesláním zkontrolovat formulace i věcnou správnost. |
| Šifrovaná galerie | Prototyp | Generátor sestavuje galerie se šifrovaným obsahem. Zkoumá možnosti sdílení obrazových materiálů s omezeným přístupem. |

<a id="oblast-3"></a>

### Webové aplikace a týmová práce

| Projekt | Fáze | Účel a přínos |
|---|---|---|
| Modulární portál | Prototyp | Sdružuje běžné služby týmu do jednoho rozhraní. Několik variant ověřuje, jak oddělit společné jádro, navigaci a jednotlivé moduly. |
| Rezervace místností | Testy | Řeší kapacitu, vybavení a změny místnosti. Testy pokrývají také přesun schůzky, aby při nevyhovující cílové místnosti nezmizela původní rezervace. |
| Diskusní fórum | Balíček | Odděluje prostor pro diskusi od moderátorské správy. Modul má vlastní instalační balíček a postup začlenění do portálu. |
| Týmová káva | Balíček | Modul pro evidenci účastníků a souhrny společné spotřeby. Připravil jsem balíček pro zkušební nasazení a samostatné rozhraní pro správu. |
| Docházka a pohotovosti | Prototyp | Soustředí směny, nepřítomnosti a pohotovosti do společného přehledu. Různé verze zkoušejí, jak zjednodušit plánování služeb. |
| Kalendář | Testy | Webová ukázka kalendáře se samostatnými testy. Slouží k ověření práce s termíny před propojením s dalšími službami. |
| Kontaktní adresář | Prototyp | Varianty adresáře pro budovy a týmy usnadňují dohledání správného kontaktu. Veřejná prezentace neobsahuje skutečné kontakty. |
| Asistent technické podpory | Prototyp | Lokální jazykový model pomáhá uživateli popsat závadu a sestavit srozumitelný požadavek pro podporu. Aplikace běží v kontejneru Docker. |
| Evidence požadavků | Prototyp | Spojuje formulář a serverovou část pro práci s podněty. Umožňuje zkoušet předání požadavku od uživatele ke správci. |
| Přenosná instalace portálu | Testy | Příprava instalačního média USB a testů sestavení. Cílem je opakovat instalaci bez ručního skládání všech součástí. |
| Návrhy navigace | Návrh | Porovnání variant úvodní stránky, barevnosti a názvů služeb. Cílem je zkrátit cestu k nejčastějším úkonům. |

<a id="oblast-4"></a>

### Správa IT a automatizace

| Projekt | Fáze | Účel a přínos |
|---|---|---|
| Přehled bezpečnostních upozornění | Nástroj | Dvě verze offline aplikace zpracovávají záznamy CVE a exportují přehledy pro rozhodování o aktualizacích. |
| Inventura zařízení | Prototyp | PowerShell a webové přehledy pomáhají správcům evidovat zařízení, tiskárny a software ve vlastní síti. Výsledky lze dále zpracovat v tabulce. |
| Informační panel zařízení | Prototyp | Celoobrazovkový panel v PowerShellu soustředí údaje o počítači na jedno místo pro rychlou orientaci při podpoře. |
| Tiskový nástroj | Testy | Pythonový projekt pro přípravu tisku. Podle záznamu prošlo devět z devíti testů. Tisk na čisté instalaci Windows zbývá ověřit. |
| Provozní přehledy | Prototyp | Konfigurace Grafany a Loki propojuje provozní záznamy s přehledy. Správce může při řešení potíží sledovat události v čase. |
| Konverzační integrace | Experiment | Zkouška propojení aplikace s komunikační platformou Webex pomocí bota. Ověřuje možnosti automatizace zpráv. |
| Spolupráce vývojových asistentů | Experiment | Zkouší předávání úloh a kontrolu výsledků mezi asistenty. Součástí je porovnávání variant práce s lokálními modely. |
| Zálohování a obnova projektů | Nástroj | Inventář verzí, automatické zálohy a kontrolní součty umožňují dohledat zdroje a ověřit jejich kopie. Úplná obnova všech aplikací zůstává otevřená. |

<a id="oblast-5"></a>

### Video, vizualizace a interaktivní tvorba

| Projekt | Fáze | Účel a přínos |
|---|---|---|
| VideoTrim | Testy | V prohlížeči vybírá a spojuje úseky MP4 bez nahrávání na server a bez překódování. Střih se může posunout k předchozímu klíčovému snímku. |
| Monitoring živých titulků | Prototyp | Sleduje výskyt zvolených slov v živých titulcích televizních a parlamentních přenosů. Usnadňuje nalezení relevantních pasáží v dlouhém vysílání. |
| Kamerová ukázka s AI | Experiment | Zkoumá, jak model pro obraz a text popisuje scénu z kamery. Zaměřuje se na možnosti i chyby automatického popisu. |
| Digitální akvárium | Prototyp | Scéna v Godotu využívá řízení pohybu jednotlivých ryb a efekty pro plavání. Součástí je i varianta pro zamykací obrazovku. |
| Prostorové scény | Experiment | Studie kabiny, výtahu a dalších 3D objektů v Godotu a prohlížeči zkoumají různé způsoby prezentace prostoru a pohybu. |
| Webová obrazová studie | Archiv | Web propojuje obrazovou sérii s pěti videi. Dochovaly se výstupy a prezentace, původní skripty pro vykreslení chybějí. |
| Tiskové štítky | Prototyp | Skript připravuje arch štítků ve formátu A4 jako PDF i tiskový obrázek. Při změně podkladů lze arch vygenerovat znovu. |

<a id="oblast-6"></a>

### Výuka a autorské weby

| Projekt | Fáze | Účel a přínos |
|---|---|---|
| Jak hodnotit modely AI | Výukový materiál | Výukové zápisníky ukazují, jak chyby při přípravě dat zkreslují výsledky a jak navrhnout poctivější vyhodnocení modelu. |
| Programování s AI | Archiv | Článek o tom, jak mohou lidé ve veřejné správě navrhovat drobné pracovní nástroje s pomocí AI a kde potřebují odbornou kontrolu. |
| AIFACT24 | Archiv | Webová esej propojuje otázky sebereflexe umělé inteligence, etiky technologií a ekologických dopadů. |
| Budoucnost AI | Archiv | Autorský web o vztahu technologií, svobody a kontroly a o možnostech komunikace mezi kulturami. |
| BOTIO | Archiv | Webová sci-fi povídka zkoumá propojení lidského mozku s technologiemi a jeho dopad na osobní rozhodování. |
| K984 | Archiv | Článek o kamerách v obchodech otevírá otázku hranice mezi bezpečností a soukromím s odkazem na Orwellův román 1984. |
| ONID | Archiv | Webový text o dinosauřích kostrách jako předmětu investic a o významu jejich dostupnosti pro vědu. |
| Smysl | Archiv | Autorský článek o lidské existenci a vztahu člověka k vesmíru. Součást kolekce krátkých webových textů. |

Ukázky představují vlastní práci na vybraných projektech. Zdrojové soubory a pracovní data zůstávají soukromé.
