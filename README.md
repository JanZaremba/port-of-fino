# Port of Fino · Jan Zaremba

Vyvíjím nástroje pro práci se zvukem, textem a videem. Zajímá mě, co lze zpracovat přímo na počítači uživatele a jak ověřit, že výsledek dává smysl.

[Projekty v PDF](Port-of-Fino-Jan-Zaremba.pdf)

## Kanarek · Přepis řeči bez internetu

**Python · NVIDIA Canary · CPU**

Pro dlouhé nahrávky jsem připravil postup, který rozdělí zvuk na kratší úseky a přepíše je přímo na počítači. Doplnil jsem normalizaci hlasitosti a nástroj pro kontrolu kvality přepisu.

> Když se hlasitost mezi mluvčími liší, pomůže před přepisem sjednotit úroveň zvuku. Výsledek je stále potřeba zkontrolovat.

## Golem · Ochrana údajů při práci s AI

**Python · FastAPI · Ollama**

Mezi webový formulář a lokální jazykový model jsem vložil krok pro anonymizaci textu. Aplikace také hlídá, kolik textu může model najednou zpracovat.

> Ukázka s vymyšlenými údaji — „Eva Nová volá v pátek“ se může změnit na „[OSOBA] volá v pátek“. Rozpoznání jmen vyžaduje kontrolu člověkem.

## VideoTrim · Střih videa v prohlížeči

**JavaScript · MP4 · H.264**

Vytvořil jsem nástroj pro výběr a spojování úseků videa bez odesílání na server. Kopíruje původní snímky bez překódování. Začátek střihu se proto může posunout k předchozímu klíčovému snímku.

> Pokud požadovaný střih připadá na čas 00∶12 a předchozí klíčový snímek je v 00∶10, export může začít o dvě sekundy dříve.

## Rezervace · Přesuny schůzek mezi místnostmi

**Python · HTML · automatizované testy**

Při práci na rezervačním modulu jsem řešil změnu místnosti, její kapacitu a potřebné vybavení. Připravil jsem testy pro přesun rezervace i pro situace, kdy nová místnost nevyhovuje.

> Příklad testovacího scénáře — schůzka pro osm lidí se přesouvá do místnosti pro šest. Systém má zachovat původní rezervaci, pokud přesun nelze provést.

Ukázky představují vlastní práci na vybraných projektech. Zdrojové soubory a pracovní data zůstávají soukromé.
