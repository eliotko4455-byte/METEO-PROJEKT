# METEO – Wi-Fi meteostanica

**🇸🇰 Slovensky (SK)** | [🇬🇧 English (EN)](README_EN.md)

Vlastný projekt meteostanice postavenej na **Raspberry Pi**, so 7-palcovým dotykovým displejom a samostatným vonkajším meracím modulom. Aktuálna verzia **METEO246** používa grafické rozhranie **800 × 480 px**, čitateľné statické ikony počasia a upravené informačné panely na obrazovke hodín.

## Hardvér

- **Raspberry Pi** – hlavná jednotka, spracovanie nameraných údajov, predpovede počasia a ovládanie dotykového rozhrania.
- **Oficiálny 7" dotykový displej pre Raspberry Pi** – zobrazenie hodín, meteorologických údajov a nastavení.
- **Vnútorný senzor BME280** – teplota, relatívna vlhkosť a atmosférický tlak; pripojenie cez **I²C** (adresa `0x77`), s pravidelným meraním.
- **Vonkajší modul ESP32-C6 + BME280** – samostatné meranie teploty, vlhkosti a tlaku. Údaje odosiela cez **2,4 GHz Wi-Fi**.
- **Wi-Fi adaptér TP-Link pre 5 GHz** – pripojenie hlavnej jednotky k domácej sieti, s indikáciou sily signálu.

## Funkcie a ovládanie obrazoviek

### 1. Hlavná meteorologická obrazovka

- Aktuálna vnútorná a vonkajšia **teplota, vlhkosť a tlak**.
- Dátum, čas a aktuálny stav počasia. **Ikony počasia sú na všetkých obrazovkách statické** a menia sa podľa aktuálnych údajov o počasí alebo predpovede.
- Predpoveď na najbližších **5 hodín**, predpoveď na zajtra a samostatná **7-dňová predpoveď**.
- Graf vývoja teploty v priebehu dňa a samostatná obrazovka grafu s časovou osou.
- Pocitová teplota, vietor, zrážky a UV index podľa dostupných meteorologických údajov.
- Fáza Mesiaca, údaje o Slnku a časy východu a západu.
- Prístup k obrazovkám **Nastavenia, Grafy, Mapa, Radar a 7 dní**.
- Predpoveď využíva údaje **SHMÚ ALADIN** s náhradným zdrojom **Open-Meteo**, ak nie sú údaje SHMÚ dostupné.
- **Foreca** poskytuje ikony aktuálneho počasia, nasledujúcich 5 hodín a 7-dňovej predpovede; pri nedostupnosti služby zostávajú pôvodné zdroje počasia.
- Stavový riadok uvádza aktuálnosť meteorologických údajov a použitie ikon Foreca.

### 2. Obrazovka s analógovými hodinami

- Veľký analógový ciferník s aktualizáciou ručičiek.
- Aktuálny dátum, vnútorná a vonkajšia teplota a vlhkosť, atmosférický tlak a jeho 3-hodinový trend podľa dostupnej predpovede.
- Aktuálne počasie so statickou ikonou a dennými minimami a maximami teploty; bez zobrazenia viacdňovej predpovede alebo radarovej mapy na ciferníku.
- Indikácia sily domácej **5 GHz Wi-Fi** a spojenia s vonkajším modulom.
- Ukazovatele **jasu displeja**, **teploty procesora Raspberry Pi** a jeho aktuálnej **frekvencie v MHz**.
- Panel **Foreca** s pocitovou teplotou, nárazmi vetra a krátkodobou predpoveďou začiatku a intenzity zrážok do 60 minút, ak služba poskytuje minútové údaje pre danú lokalitu. Pri nedostupných alebo starých údajoch sa zobrazí `--`.
- Upravené rozloženie spodných panelov CPU, jasu, Foreca a Wi-Fi. Pri štarte sa najprv zobrazia hodiny, ďalšie údaje sa dopĺňajú následne.
- Dotykom na obrazovku hodín sa zobrazí hlavná meteorologická obrazovka; dotykom na voľnú plochu hlavnej obrazovky sa obnovia hodiny.

### 3. SETUP – nastavenia meteostanice

- **BACK LIGHT:** ručné nastavenie denného a nočného jasu, časov režimov a okamžitý náhľad zmeny jasu.
- **SUN AUTO:** automatické riadenie jasu podľa východu a západu slnka s plynulým **30-minútovým prechodom**.
- **SLNKO:** samostatná korekcia časov automatického prepínania podľa východu a západu slnka, v rozsahu ±120 minút a krokom 10 minút; bez zmeny údajov predpovede.
- **KOREKCIA:** kalibrácia zobrazovanej teploty a vlhkosti vnútorného BME280.
- **WiFi:** výber a konfigurácia domácej bezdrôtovej siete prostredníctvom dotykovej klávesnice.
- **ESP32:** nastavenie pripojenia vonkajšieho modulu k 2,4 GHz sieti.
- **FARBY:** samostatné nastavenie farieb zobrazenia vnútornej a vonkajšej teploty s trvalým uložením.
- Možnosť nastavenia uložiť alebo zrušiť.

## Radar a ďalšie funkcie

- **SHMÚ radar ZMAX:** celoobrazovkový radar so skutočnými **5-minútovými radarovými meraniami**, animáciou, časovým posuvom a históriou približne **50 minút**.
- **Radarová história na pozadí:** približne každé 4 minúty sa dopĺňa dostupná 50-minútová história SHMÚ aj pri zobrazení hodín alebo inej obrazovky. Už uložené snímky sa nesťahujú znova; skrytá radarová obrazovka sa nevykresľuje.
- Stav **„ZRÁŽKY V OKOLÍ“** vychádza zo skutočného radarového merania; pri nedostupných alebo starých dátach sa zobrazí upozornenie.
- **Mapa:** mapové podklady **OpenStreetMap**.
- Bezdrôtový zber údajov z vonkajšieho modulu s kontrolou aktuálnosti meraní.
- Možnosť vzdialeného zobrazenia a ovládania cez mobilný telefón.
- **Úspornejšia prevádzka:** pri prekrytí hlavnej obrazovky oknom SETUP sa obmedzuje zbytočné prekresľovanie; po zatvorení sa zobrazenie aktualizuje. Kontrola internetového pripojenia uprednostňuje skutočne prijaté meteorologické údaje pred pomocnými testmi. Statické ikony počasia nepotrebujú pravidelné animačné prekresľovanie.

## Inštalácia

Pripravený zaheslovaný balík **METEO246** obsahuje aktuálny program, inštalátor a pomocné skripty pre Raspberry Pi, pôvodný firmvér ESP32-C6 a návod **POSTUP_INSTALACIE.txt**. Inštalačný skript aj spúšťanie používajú verziu 246; poloha, IP vonkajšieho modulu a MAC Wi-Fi sa načítavajú z osobnej konfigurácie.

Vydanie **Ver246 je zatiaľ návrh**. Verejne zverejnené balíky nájdeš v [Releases](https://github.com/eliotko4455-byte/METEO-PROJEKT/releases). Pre novú stanicu použi postup novej inštalácie; na existujúcej stanici postup aktualizácie, ktorý zachová nastavenia a starú verziu.

Funkcie Foreca vyžadujú vlastný API kľúč v súbore `~/.foreca_api_key` s oprávneniami `0600`; kľúč nie je súčasťou balíka. Pri nedostupnosti služby zostávajú náhradné zdroje údajov. Balík nie je offline obraz SD karty: príprava OS, závislosti a meteorologické služby potrebujú internet.

Pri zostavení prešlo 7 kontrol skriptov, konfigurácie, zálohovania a obnovy. Šifrovaný archív bol úplne rozbalený a jeho súbory overené kontrolnými súčtami. Úplná inštalácia a funkcie na cieľovom Raspberry Pi, displeji a senzoroch sa musia overiť na zariadení.

## Fotografie skutočných obrazoviek

Snímky pochádzajú priamo z bežiacej meteostanice; uložené fotografie nemusia zachytávať všetky úpravy najnovšej verzie. Makro **PUBLIC FOTO** ich môže aktualizovať pod rovnakými názvami bez zmeny tejto dokumentácie.

<!-- METEO PUBLIC FOTO START -->

### Hlavná obrazovka
![Hlavná obrazovka meteostanice](METEO_HLAVNA.png)

### Nastavenia
![Obrazovka nastavení](METEO_NASTAVENIA.png)

### Hodiny
![Obrazovka s hodinami](METEO_HODINY.png)

<!-- METEO PUBLIC FOTO END -->

## Zdrojový kód a kontakt

Zdrojový kód projektu nie je verejne dostupný.

V prípade záujmu o zdrojový kód alebo technické informácie ma môžete kontaktovať e-mailom: **eligo2233@gmail.com**.

Projekt je určený na prezentáciu vlastnej konštrukcie meteostanice.
