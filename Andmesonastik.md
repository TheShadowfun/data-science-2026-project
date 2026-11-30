**Project H3: KAGGLE - CYCLING IN CHICAGO** 
LTAT.02.002 Sissejuhatus andmeteadusesse (sügis 2026)  
**Autorid:** Henrik Peegel, Arne Kerik  

Goal 1: Analyze effect of workdays, weekends, holidays, seasons, weathers, etc on bike usage patterns

Goal 2: Create a machine learning model to predict the likely destination and length of a bike ride, based on starting point, time and weather


---

## 1. Andmete allikad

1. **Rattasõitude andmed (`202201-divvy-tripdata.csv` … `202212-divvy-tripdata.csv`)**
   * **Omanik:** Andmete omanik on Chicago linn (*The City of Chicago*); teenust opereerib ja andmeid avaldab lepingu alusel **Lyft Bikes and Scooters, LLC** (varasem operaator *Motivate International Inc.*, mille Lyft omandas 2018. aastal) Chicago transpordiameti (CDOT) jaoks.
   * **Litsents:** Avaldatud kuupõhiselt [Divvy System Data](https://divvybikes.com/system-data) portaalis *Divvy Data License Agreement* alusel (mitte-eksklusiivne, tasuta kasutusõigus uurimis- ja analüüsitööks; keelatud on isikute tuvastamine või andmete eraldiseisva andmekoguna edasimüük).
   * **Kaggle:** 2022. aasta 12 kuu kokku kogutud failid Kaggle'ist `hansforstner/cyclistic-2022-data` (kokku **5 667 717 rida**, **13 tulpa**).
   * **Dokumentatsioon:** Ametlikku andmesõnastikku ei ole.

2. **Ilmaandmed (`ilm.csv`)**
   * **Allikas:** [Open-Meteo Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api).
   * **Olemus:** Tegemist **ei ole** füüsilise lennujaama või linna ilmajaama mõõtmistega, vaid **ECMWF ERA5 / ERA5-Land ilmamudeli reanalüüsi** võrgusilma arvutustega koordinaadipunktile **`41.862915, -87.64877`** (mudeli kõrgus `241.0 m`).
   * **Maht ja ajavöönd:** **8 760 rida** (365 × 24 tundi), **22 tulpa** (faili esimesed 3 rida on metaandmed). Ajavöönd failis on **UTC/GMT** (`utc_offset_seconds = 0`).

---

## 2. Andmed

[Divvy veebilehe](https://divvybikes.com/system-data) kirjelduse ja CSV-failide võrdlus:

1. **Alla 60 sekundi pikkused sõidud on alles:** Divvy veebileht väidab, et alla 60 s kestusega sõidud (valestardid / lukustuse kontrollid) on andmetest eemaldatud. Tegelikult on 2022. aasta andmetes **121 089** sellist rida (`100` negatiivset, `431` null-sekundilist ja `120 558` vahemikus 0–1 min).
2. **Töötajate hooldus- ja testsõidud on alles:** Divvy leht väidab, et personali hooldus- ja kontrollsõidud on eemaldatud. Tegelikult leidub andmetes **2 239** sõitu hooldus-/testjaamadest:
   * `Base - 2132 W Hubbard` (1 365 algust, 177 lõppu)
   * `Base - 2132 W Hubbard Warehouse` (635 algust, 65 lõppu)
   * `DIVVY CASSETTE REPAIR MOBILE STATION` (2 algust, 7 lõppu)
   * `Pawel Bialowas - Test- PBSC charging station` (1 algus, 1 lõpp – alguskoordinaadid Montrealis, Kanadas!)
   * Lisaks leidub 3 jaama lõpuga `- Charging` (`Bissell St & Armitage Ave - Charging`, `Lincoln Ave & Roscoe St - Charging`, `Wilton Ave & Diversey Pkwy - Charging`; kokku ~40 sõitu), mille puhul ei ole teada, kas tegu on avalike elektriratta laadimisdokkidega või hooldusdokkidega. Seevastu 9 `(Temp)`-lõpuga jaama ja `Divvy Valet - Oakwood Beach` on ajutised avalikud jaamad.
3. **Kasutajatüübid:** Veebileht kirjeldab tüüpe *Member*, *Single Ride* ja *Day Pass*, kuid CSV tulbas `member_casual` on ainult kaks väärtust (`member` ja `casual`) – ühekordsed sõidud ja päevapassid on eristamatult ühendatud.
4. **Ajavöönd ja ulatus:** Rattaandmed on Chicago ajas (`America/Chicago`, ilma ajavööndi infota), kuid `ilm.csv` on UTC/GMT ajas (`2022-01-01T00:00` kuni `2022-12-31T23:00`). Kohalikku aega teisendamisel katab ilm vahemiku `2021-12-31 18:00` kuni `2022-12-31 17:00`, mistõttu 31.12.2022 viimase 6 tunni (1 245 sõidu) jaoks ilmaandmed puuduvad.

---

## 3. Dokumentatsiooni probleemid

Järgneva täpne põhjus või tähendus ei ole selgelt teada (arvestatakse analüüsis ja järeldustes):

* **`docked_bike` tähendus:** Ei ole dokumenteeritud, mille poolest erineb `docked_bike` kategooriast `classic_bike`. Andmetest on näha, et `docked_bike` esineb 100% ainult `casual`-kasutajatel (`177 474` sõitu) ja selle kestus on keskmiselt märksa pikem.
* **0-sekundilised sõidud (`431` tk):** `started_at == ended_at` täpne põhjus on teadmata (võib olla samal sekundil uuesti lukustamine või logiviga).
* **Muud negatiivsed kestused (`61` tk väljaspool 06.11 ööd):** Kuni `-10 353,35` min (~7,2 päeva) ulatuvate negatiivsete kestuste põhjus on teadmata (ilmselt kellade sünkroonimis- või logiviga).
* **Puuduva lõppkoordinaadiga sõidud (`5 858` tk):** Esinevad vaid `classic_bike` (3 242) ja `docked_bike` (2 616) ratastel. Nendest **3 719 sõitu (63,5%)** lõpeb täpselt ~1 500 minuti (25 h) peal, mis viitab tõenäolisele süsteemsele ajalõpule, kuid dokumentatsioon seda ei kinnita ning ülejäänud 36,5% kestus varieerub 0,58 minutist 28,7 päevani.
* **Elektrirataste koordinaatide privaatsusümardus:** Jaamavabade elektrirataste koordinaadid on **100% juhtudest ümardatud ≤ 2 kümnendkohani** (alguses `833 064` ja lõpus `886 338` rida). Chicagos vastab 0,01° umbes **1,11 × 0,83 km ruudustikule**. Seetõttu on kogu andmestikus vaid `1 606` unikaalset `end_lat` väärtust (vs `668 346` `start_lat` väärtust), mis mõjutab tugevalt K-means sihtpiirkondade klasterdamist.
* **Suve- ja talveaja üleminek (DST):** Kuna ajatemplid on kohalikus seinakellaajas ilma UTC nihketa:
  * **13.03.2022** (kell 02:00 → 03:00; 02:xx sõite andmetes pole) on üle kesköö/öö sõitudel arvutatud kestus +60 min pikem tegelikust;
  * **06.11.2022** (kell 02:00 → 01:00) on 01:00–02:00 akent ületavatel sõitudel kestus -60 min nihkes (39 sõidul muutub see negatiivseks, teistel jääb positiivseks, kuid on ikkagi 60 min lühem tegelikust). Samuti esineb `ilm.csv` kohalikus ajas tund `2022-11-06 01:00` kaks korda.
* **Tegemata jäänud sõidud:** Andmed kajastavad ainult toimunud sõite; olukorrad, kus kasutaja ei saanud sõitu alustada tühja jaama tõttu, andmetes ei kajastu.

---

## 4. Tunnuste tabel: rattasõidud (`df_trips`)

| Tunnus | Tähendus / ühik | Tehniline tüüp / sisuline olemus | Väärtusvahemik / kategooriad | Puuduvad väärtused | Roll | Märkused ja mured |
| --- | --- | --- | --- | --- | --- | --- |
| `ride_id` | Sõidu unikaalne identifikaator | `str` / identifikaator | 16-kohaline hex-kood; 5 667 717 unikaalset | 0 (0%) | Ei kasuta modelleerimisel | Duplikaate ei ole. |
| `rideable_type` | Rattatüüp | `category` (`str`) / kategooriline | `electric_bike` (2 889 029), `classic_bike` (2 601 214), `docked_bike` (177 474) | 0 (0%) | Ennustaja | `docked_bike` esineb ainult `casual`-idel; täpne erinevus `classic_bike`-st dokumenteerimata. |
| `started_at` | Sõidu algusaeg (kohalik) | `datetime64` (`str`) / ajatempel | `2022-01-01 00:00:05` – `2022-12-31 23:59:26` | 0 (0%) | Ennustaja + ühendusvõti | `America/Chicago` ilma ajavööndi märketa (DST mõju 13.03 ja 06.11). |
| `ended_at` | Sõidu lõpuaeg (kohalik) | `datetime64` (`str`) / ajatempel | `2022-01-01 00:01:48` – `2023-01-02 04:56:45` | 0 (0%) | Sihttunnuse arvutamine | Kestus `ended_at - started_at`: 100 negatiivset, 431 nulli, 120 558 (0–1 min), 5 360 (> 24 h). |
| `start_station_name` | Algusjaama nimi | `str` / kategooriline | 1 674 unikaalset nime | `833 064` (14,70%) | Abitunnus / filtreerimine | Puudub **ainult** elektriratastel. 18 nimel mitu ID-d. Sisaldab hooldus-/testjaamu. |
| `start_station_id` | Algusjaama kood | `str` / kategooriline | 1 313 unikaalset koodi | `833 064` (14,70%) | Abitunnus | Segastiilid (`525`, `TA1306000016` jne). 329 ID-l on mitu nime. |
| `end_station_name` | Lõppjaama nimi | `str` / kategooriline | 1 692 unikaalset nime | `892 742` (15,75%) | Ei sobi sihttunnuseks | Puudub 30,68% elektriratastel, 0,15% `classic_bike` ja 1,47% `docked_bike` sõitudel. |
| `end_station_id` | Lõppjaama kood | `str` / kategooriline | 1 317 unikaalset koodi | `892 742` (15,75%) | Ei sobi sihttunnuseks | Sama nime-ID vastuolu nagu algusjaamas. |
| `start_lat` | Alguspunkti laiuskraad (°) | `float64` / ruumiline arvuline | `41.640` kuni `45.635` | 0 (0%) | Ennustaja | Jaamavabadel elektriratastel ümardatud 2 kümnendkohani. 1 testkirje Montrealis (`45.635`). |
| `start_lng` | Alguspunkti pikkuskraad (°) | `float64` / ruumiline arvuline | `-87.840` kuni `-73.796` | 0 (0%) | Ennustaja | Sama ümardus; Montreali testkirje (`-73.796`). |
| `end_lat` | Lõpp-punkti laiuskraad (°) | `float64` / ruumiline arvuline | `0.00` kuni `42.37` (1 606 unikaalset) | `5 858` (0,10%) | Sihttunnus (K-means piirkond) | Jaamavabadel elektriratastel ümardatud 2 kümnendkohani. 8 rida on `0.0` (`Green St & Madison Ave*`). |
| `end_lng` | Lõpp-punkti pikkuskraad (°) | `float64` / ruumiline arvuline | `-88.14` kuni `0.00` (1 590 unikaalset) | `5 858` (0,10%) | Sihttunnus (K-means piirkond) | 8 rida on `0.0`. 20 eeslinnasõitu asuvad laiemas Chicago piirkonnas (`41.55..-87.30` kuni `42.37..-87.83`). |
| `member_casual` | Kasutaja tüüp | `category` (`str`) / binaarne kategooria | `member` (3 345 685; 59,0%), `casual` (2 322 032; 41,0%) | 0 (0%) | Ennustaja | Ühendab *Single Ride* ja *Day Pass* kasutajad üheks `casual` klassiks. |

---

## 5. Tunnuste tabel: ilmaandmed (`ilm.csv`)

Kõigil 22 veerul on **0 puuduvat väärtust** (8 760 rida). Kuna tegu on Open-Meteo reanalüüsimudeli väärtustega, kehtivad need kogu Chicago jaoks ligikaudse hinnanguna.

| Tunnus | Tähendus / ühik | Tehniline tüüp / sisuline olemus | Vahemik / väärtused | Roll | Märkused |
| --- | --- | --- | --- | --- | --- |
| `time` | Tunni algus (UTC/GMT) | `str` / ajatempel | `2022-01-01T00:00` – `2022-12-31T23:00` | Ühendusvõti | Tuleb teisendada `America/Chicago` aega. |
| `temperature_2m (°C)` | Õhutemperatuur 2 m kõrgusel | `float64` / pidev | `-24.5` kuni `37.4` | Ennustaja | Tugev korrelatsioon päevase sõitude arvuga (*r = 0,899*). |
| `relative_humidity_2m (%)` | Suhteline õhuniiskus | `int64` / pidev | `19` kuni `100` | Võimalik ennustaja | Seotud temperatuuri ja kastepunktiga. |
| `dew_point_2m (°C)` | Kastepunkt 2 m kõrgusel | `float64` / pidev | `-29.5` kuni `25.3` | Võimalik ennustaja | Tugev kollineaarsus temperatuuriga. |
| `apparent_temperature (°C)` | Tajutav temperatuur | `float64` / pidev | `-32.9` kuni `39.3` | Ennustaja / alternatiiv | Arvestab tuule ja niiskuse mõju. |
| `precipitation (mm)` | Tunni kogusademed | `float64` / pidev | `0.0` kuni `19.3` | Ennustaja | Sademeid (> 0) esineb 14,8% tundidest. |
| `rain (mm)` | Vihm tunnis | `float64` / pidev | `0.0` kuni `19.3` | Võimalik ennustaja | `precipitation` osa. |
| `snowfall (cm)` | Lumesadu tunnis | `float64` / pidev | `0.0` kuni `1.89` | Võimalik ennustaja | Enamasti 0. |
| `snow_depth (m)` | Lumikatte paksus | `float64` / pidev | `0.0` kuni `0.14` | Võimalik ennustaja | Ei peegelda teede hooldust/lahtilükkamist. |
| `wind_speed_10m (km/h)` | Tuule kiirus 10 m kõrgusel | `float64` / pidev | `0.4` kuni `54.6` | Ennustaja | Põhiline tuuletunnus. |
| `wind_speed_100m (km/h)` | Tuule kiirus 100 m kõrgusel | `float64` / pidev | `0.5` kuni `82.5` | Ei kasuta | Rattaliiklusele vähem oluline. |
| `wind_direction_10m (°)` | Tuule suund 10 m kõrgusel | `int64` / **ringmuutuja** | `1` kuni `360` | Ei kasuta (vajaks `sin`/`cos`) | 1° ja 360° on lähestikku – lineaarselt mitte kasutada. |
| `wind_direction_100m (°)` | Tuule suund 100 m kõrgusel | `int64` / **ringmuutuja** | `1` kuni `360` | Ei kasuta | Sama märkus. |
| `wind_gusts_10m (km/h)` | Tuulepuhangud 10 m kõrgusel | `float64` / pidev | `2.5` kuni `83.9` | Võimalik ennustaja | Korreleeritud `wind_speed_10m`-ga. |
| `weather_code (wmo code)` | WMO ilmakood | `int64` / **kategooriline kood** | 13 koodi: `0, 1, 2, 3, 51, 53, 55, 61, 63, 65, 71, 73, 75` | Ennustaja | Ei ole järjestikuline suurus – vajalik *one-hot* kodeering või grupeerimine (selge, pilves, uduvihm, vihm, lumi). |
| `pressure_msl (hPa)` | Merepinna õhurõhk | `float64` / pidev | `986.2` kuni `1039.0` | Ei kasuta | Otsene mõju sõitudele vähetõenäoline. |
| `surface_pressure (hPa)` | Maapinna õhurõhk | `float64` / pidev | `958.1` kuni `1009.0` | Ei kasuta | Otsene mõju sõitudele vähetõenäoline. |
| `cloud_cover (%)` | Pilvisus kokku | `int64` / pidev | `0` kuni `100` | Võimalik ennustaja | Kattub osaliselt `weather_code` ja `sunshine_duration`-iga. |
| `cloud_cover_low (%)` | Madal pilvisus | `int64` / pidev | `0` kuni `100` | Ei kasuta | Detailne alamtunnus. |
| `cloud_cover_mid (%)` | Keskmine pilvisus | `int64` / pidev | `0` kuni `100` | Ei kasuta | Detailne alamtunnus. |
| `cloud_cover_high (%)` | Kõrge pilvisus | `int64` / pidev | `0` kuni `100` | Ei kasuta | Detailne alamtunnus. |
| `sunshine_duration (s)` | Päikesepaiste kestus tunnis | `float64` / pidev | `0.0` kuni `3600.0` | Võimalik ennustaja | Max 3600 s tunnis. |

---