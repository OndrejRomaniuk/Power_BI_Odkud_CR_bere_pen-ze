# Czech Tax Revenue Dashboard

Power BI projekt zaměřený na analýzu daňových příjmů České republiky v časové, regionální a odvětvové dimenzi. Cílem projektu je ukázat, jak lze z veřejně dostupných a vlastnoručně připravených dat vytvořit analytický report s vysokou výpovědní hodnotou, dobrou vizualizací a pokročilým datovým modelem.

## O projektu

Tento projekt jsem vytvořil jako portfolio ukázku pro roli datového analytika. Zaměřuji se v něm na:

- vývoj daňových příjmů ČR v čase,
- rozpad podle druhu daně,
- regionální pohled na příjmy a výdaje,
- doplnění o top nejbohatší fyzické osoby v ČR,
- doplnění o největší plátce daní z řad právnických osob,
- vizualizaci prostorových dat pomocí custom shape mapy,
- pokročilé interaktivní prvky v Power BI.

Projekt není jen klasický dashboard, ale ukázka toho, že umím pracovat s daty od jejich přípravy až po finální prezentaci výsledků.

## Co report obsahuje

### Daňové příjmy ČR
- přehled daňových příjmů podle druhu daně,
- časové řady,
- porovnání mezi kategoriemi,
- agregace na úrovni státu i krajů.

### Regionální analýza
- příjmy a výdaje po krajích,
- daňové příjmy na úrovni regionů,
- shape mapa ČR vytvořená z vlastních GIS podkladů,
- vlastní geografická vrstva připravená pro vizualizaci v Power BI.

### Top subjektů
- tabulka nejbohatších fyzických osob v ČR,
- tabulka největších plátců daní mezi právnickými osobami,
- srovnání jejich podílu a významu v kontextu celkových příjmů státu.

## Použité Power BI techniky

V projektu jsem využil i pokročilejší prvky Power BI, například:

- **Calculated Groups** pro zjednodušení logiky metrik a přepínání pohledu,
- **Field Parameters** pro dynamickou práci s dimenzemi a metrikami,
- **Bookmarks** pro řízenou navigaci a interaktivní scénáře,
- **Indexové metriky** pro porovnávání vývoje v čase,
- **Custom theme JSON** pro jednotný vizuální styl reportu,
- **Custom visual pro shape mapu** pro vlastní geografickou vizualizaci.

## Datový model

Datový model je záměrně přizpůsoben struktuře vstupních dat, která neodpovídala čistému star schema ani snowflake schématu.

Model je proto postaven jako **obrácená star-like architektura**, kde se více fact tabulek napojuje na sdílené dimenze. Tento přístup lépe odpovídá realitě dostupných dat a umožňuje flexibilní analytické použití bez zbytečného násilného přeuspořádání zdrojů.

## Proč tento projekt dává smysl

Projekt ukazuje víc než jen schopnost „naklikat dashboard“. Demonstruje:

- práci s reálnými daty z více zdrojů,
- schopnost navrhnout datový model podle datové reality,
- porozumění daňovým a regionálním ukazatelům,
- pokročilou znalost Power BI,
- schopnost vytvořit report, který je analyticky užitečný i vizuálně čitelný.

## Technologie

- Power BI Desktop
- Power Query
- DAX
- GIS podklady pro vlastní shape mapu
- Custom theme JSON
- Data preparation a modelování

## Struktura projektu

- `data/` – vstupní data a připravené tabulky,
- `model/` – popis datového modelu,
- `report/` – Power BI report,
- `gis/` – podklady pro mapovou vizualizaci,
- `docs/` – dokumentace a poznámky k projektu.

## Co se tu dá dobře ukázat při pohovoru

Tento projekt je vhodný jako ukázka pro:
- datového analytika,
- BI analytika,
- Power BI specialistu,
- junior až medior data role.

Dobře ukazuje, že umím:
- najít a vyhodnotit vhodná data,
- zpracovat je do použitelného modelu,
- navrhnout metriky a vizuály,
- přemýšlet nad strukturou reportu i nad jeho business přínosem.

## Poznámka k datům

Projekt pracuje s veřejně dostupnými daty a s daty, která jsem dále zpracoval a upravil pro analytické účely. U některých částí jsou použity agregace, vlastní příprava dat nebo ilustrativní rozšíření tam, kde veřejná data nebyla dostupná v požadované granularitě.
