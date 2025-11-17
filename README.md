# Power BI Report – Monitoring veterinárních antimikrobiálních léčiv v ČR

> **Projekt vznikl v rámci _Engeto Online Datové Akademie_.**  
> **Autor:** Tomáš Čáp
> **Kontakt:** tomas.cap[at]centrum.cz

---


## Úvod

Tento Power BI report poskytuje přehled o veterinárních antimikrobiálních léčivých přípravcích registrovaných v České republice. Zaměřuje se na legislativní rámec dle **Nařízení Komise (EU) 2021/578** a požadavky **EMA** související s monitorováním prodeje a spotřeby antibiotik.

Cílem projektu je umožnit analytikům, interním auditorům i regulačním orgánům lépe porozumět vývoji registrací, struktuře trhu a dominantním ATCvet skupinám.


## Hlavní cíle reportu

- Zobrazit **aktuální strukturu** veterinárních ATB v ČR.
- Analyzovat **dlouhodobý vývoj registrací** (platných i zrušených).
- Umožnit **interaktivní průzkum** ATCvet kódů, látek a držitelů registrací.  
- Identifikovat **dominantní účinné látky**, lékové formy a tržní koncentrace.  
- Sloužit jako podklad pro **reporting ÚSKVBL → EMA**.


## Základní informace o projektu

| Název | Veterinární antimikrobiální přípravky registrované v ČR |
|-------|----------------------------------------------------------|
| Podtitulek | Analýza struktury a trendů registrací |
| Autor | Tomáš Čáp |
| Program | Engeto Online Datová Akademie |
| Zdroj dat | Interní databáze ÚSKVBL (neveřejná) |


## Datové zdroje a datový model

### Hlavní tabulky
- `drugs_valid` – aktuálně registrované VLP  
- `drugs_surrendered` – zrušené VLP od 1. 1. 2020  
- `drug_codes` – kódy balení

### Referenční číselníky
- `ref_responsibility`  
- `ref_asu_codes`  
- `ref_asu_groups`  

### Vazby v datovém modelu

drugs_all.responsibility → ref_responsibility.code  
drugs_all.atc_vet_code → ref_asu_codes.atc_vet_code  
ref_asu_codes.asu_group → ref_asu_groups.asu_group  

### **Hlavní analytická tabulka**
- `drugs_all` – sloučení platných a zrušených VLP


## Transformace dat (Power Query)

1. Přejmenování dotazů do angličtiny + sjednocení názvů (`snake_case`).  
2. Redukce sloupců.  
3. Oprava datových typů.  
4. Vytvoření odvozených polí:  
   - `rok_registrace = YEAR([datum_registrace])`  
   - `is_asu_product = if asu_group <> null then true else false`  
5. `Append` – union `drugs_valid` + `drugs_surrendered`.  
6. `Merge` s referenčními číselníky.  
7. Načtení do modelu a vytvoření relací.


## Vizualizace v reportu

- 📈 **Line chart** – časový vývoj registrací  
- 📊 **Column chart** – zastoupení ATCvet skupin  
- 🗺️ **Map** – země původu držitelů registrací  
- 📄 **Table** – detailní seznam VLP  
- 🔢 **KPI Cards** – klíčové ukazatele

### Analytické okruhy
- Podíl registrovaných vs. zrušených VLP  
- TOP 10 nejčastějších ATB  
- Nejčastější lékové formy  
- Trendy účinných látek  
- Sledování legislativních procesů registrace  


## Interaktivita reportu

- **Slicery** – státy odpovědnosti, ATCvet kódy
- **Page navigation** – přehledné přepínání mezi stránkami  
- **Externí odkazy** – zdroje EMA a legislativa  


## Grafický styl

- Barevná paleta vycházející z vizuální identity ústavu  
- Konzistentní typografie a struktura  
- Minimalistické pozadí a jednotný layout  
- Stručný úvod na první stránce reportu  

## Struktura repozitáře

📁 /engeto-power-bi-project   
 ├── engeto_power_bi_project_vet_antimicrobials.pbix  
   ├── README.md  




## Kontakt

V případě dotazů nebo návrhů na zlepšení:  
**Tomáš Čáp – tomas.cap[at]centrum.cz**



