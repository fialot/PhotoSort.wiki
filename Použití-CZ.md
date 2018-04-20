# 1. Vyberte zdrojové složky

Pomocí tlačítka **Přidat** vyberte jednotlivé složky, ve kterých se nacházejí fotky z různých fotoaparátů. 
Tyto složky se pak objeví v tabulce pod tlačítkem.

Jednotlivé označené zdrojové složky lze odstranit tlačítkem **Odebrat**, nebo lze pomocí tlačítka **Vyčistit** odstranit všechny zdrojové složky.

## Nastavte posun času fotoaparátu

Může se stát, že se čas jednotlivých fotoaparátů liší. Proto jde pro každou zdrojovou složku nastavit časový posun fotografií. Stačí kliknout do tabulky do pole **Posun času** a nastavit, o kolik se má čas fotografií ve složce posunout.

Formát posunu času je následující: _`hh:mm:ss`_.

# 2. Vyberte cílovou složku

Pomocí tlačítka v části **Cílová složka** vyberte složku, kam se nakopírují setříděné fotografie.

# 3. Nastavte možnosti třídění
Program umožňuje následující volby:

### Zapsat posunutý čas do EXIF

Pokud je u nějaké složky nastaven posun času, bude nový čas přepsán v EXIF informacích cílových souborů z této složky.

### Nastavit čas souboru podle EXIF

Přepíše se čas vytvoření souboru v souborovém systému podle času z EXIF informací.

### Před zahájením kopírování vymazat cílovou složku

Před zahájením kopírování vymaže všechny soubory z cílové složky (případné složky v cílové složce se mazat nebudou).

## Nastavte masku názvu pro nové soubory

Možnosti pro nastavení masky jsou následující:

**%i** - Index (pořadí) souboru

**%i4** - Index (pořadí) souboru s pevnou délkou (například: **%i4** -> 0001)

**%N** - Starý název souboru

**%F** - Název složky, ze které soubor pochází

**%yyyy** - Rok pořízení fotografie (4 číslice)

**%yy** - Rok pořízení fotografie (poslední 2 číslice)

**%y** - Rok pořízení fotografie

**%MM** - Měsíc pořízení fotografie (2 číslice)

**%M** - Měsíc pořízení fotografie

**%dd** - Den pořízení fotografie (2 číslice)

**%d** - Den pořízení fotografie

**%hh** - Hodina pořízení fotografie (2 číslice)

**%h** - Hodina pořízení fotografie

**%mm** - Minuta pořízení fotografie (2 číslice)

**%m** - Minuta pořízení fotografie

**%ss** - Sekunda pořízení fotografie (2 číslice)

**%s** - Sekunda pořízení

# 4. Spusťte třídění

Tlačítkem **Start** zahájíte setřídění fotografií. V textovém poli můžete sledovat průběh třídění (a případné varování a chyby).

![alt text](https://github.com/fialot/PhotoSort/blob/master/PhotoSortCZ.png)