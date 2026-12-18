# Kody wydziałów ksiąg wieczystych i sądy prowadzące księgi wieczyste według gmin

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25397616.svg)](https://doi.org/10.5281/zenodo.25397616)

*English version below.*

Zestawienie w formacie CSV:

- 348 czteroznakowych kodów wydziałów ksiąg wieczystych, każdy przypisany do sądu rejonowego, sądu okręgowego i sądu apelacyjnego;
- sąd rejonowy prowadzący księgi wieczyste dla każdej z 2479 gmin w Polsce, z kodami wydziałów tego sądu;
- kody wydziałów dla 18 dzielnic m.st. Warszawy;
- tabela wartości znaków do liczenia cyfry kontrolnej numeru księgi.

Księgi wieczyste prowadzą 304 sądy rejonowe; 303 z nich mają kod w wykazie, a Sąd Rejonowy w Czeladzi go nie ma.

Stan prawny: 18 grudnia 2026 r. Dane są aktualne do 31 grudnia 2026 r. Zmiany od 1 stycznia 2027 r. opisujemy w sekcji „Znane zmiany”.

Wersja interaktywna (wyszukiwarka kodu i gminy): https://kwadres.pl/kody-wydzialow-ksiag-wieczystych

## Pliki

| Plik | Wiersze | Zawartość |
|---|---|---|
| `data/kw_department_codes.csv` | 348 | kod wydziału, sąd rejonowy, sąd okręgowy, sąd apelacyjny, wiersz i opis z urzędowego wykazu |
| `data/kw_courts_by_gmina.csv` | 2479 | gmina (kod TERYT), powiat, województwo, sąd prowadzący księgi wieczyste, kody wydziałów |
| `data/kw_warsaw_districts.csv` | 18 | dzielnica Warszawy, kod wydziału |
| `data/kw_check_digit_values.csv` | 34 | wartość każdego znaku w algorytmie cyfry kontrolnej |

Format: UTF-8 bez BOM, separator przecinek, pierwszy wiersz to nagłówek. Nazwy kolumn są angielskie, polskie odpowiedniki podaje słownik niżej. Kolumna `note` jest po angielsku. Opis kolumn: tabela niżej i `datapackage.json`.

## Słownik kolumn

### kw_department_codes.csv

| Kolumna | Nazwa polska | Opis |
|---|---|---|
| `code` | kod wydziału | 4 znaki: dwie litery, cyfra, litera, np. `WA4M` |
| `district_court` | sąd rejonowy | sąd rejonowy, do którego należy wydział; nazwa według obowiązującego rozporządzenia o obszarach właściwości sądów |
| `regional_court` | sąd okręgowy | sąd okręgowy, w którego obszarze leży sąd rejonowy (stan obecny) |
| `appeal_court` | sąd apelacyjny | sąd apelacyjny, w którego obszarze leży sąd okręgowy (stan obecny) |
| `annex_row` | lp. w wykazie | numer wiersza w urzędowym wykazie kodów (1–348) |
| `annex_department` | wydział w wykazie | opis wydziału z wykazu, z dopisanym „Sąd Rejonowy”; dla wydziałów zamiejscowych z siedzibą wydziału |
| `is_branch` | wydział zamiejscowy | `true`, gdy wykaz opisuje wydział zamiejscowy |
| `annex_printed_code` | kod w druku | wypełnione tylko tam, gdzie poprawiliśmy błąd druku (2 kody) |

### kw_courts_by_gmina.csv

| Kolumna | Nazwa polska | Opis |
|---|---|---|
| `teryt` | kod TERYT gminy | 7 znaków: województwo, powiat, gmina, rodzaj (1 miejska, 2 wiejska, 3 miejsko-wiejska) |
| `gmina` | gmina | nazwa gminy |
| `gmina_type` | rodzaj gminy | `gmina miejska`, `gmina wiejska`, `gmina miejsko-wiejska` |
| `county` | powiat | nazwa powiatu albo miasta na prawach powiatu |
| `voivodeship` | województwo | nazwa województwa |
| `district_court` | sąd rejonowy | sąd prowadzący księgi wieczyste dla gminy; dla Lublina dwa sądy rozdzielone znakiem ` \| ` |
| `regional_court` | sąd okręgowy | sąd okręgowy właściwy dla tego sądu rejonowego |
| `appeal_court` | sąd apelacyjny | sąd apelacyjny właściwy dla tego sądu okręgowego |
| `department_codes` | kody wydziałów | wszystkie kody wydziałów tego sądu, rozdzielone spacją; puste dla Sądu Rejonowego w Czeladzi |
| `note` | uwagi | wyjątki i zmiany od 1 stycznia 2027 r. |

### kw_warsaw_districts.csv

| Kolumna | Nazwa polska | Opis |
|---|---|---|
| `teryt` | kod TERYT dzielnicy | 7 znaków, rodzaj 8 (dzielnica m.st. Warszawy) |
| `district` | dzielnica | nazwa dzielnicy |
| `district_court` | sąd rejonowy | Sąd Rejonowy dla Warszawy-Mokotowa w Warszawie |
| `department_code` | kod wydziału | kod wydziału dla tej dzielnicy |

### kw_check_digit_values.csv

| Kolumna | Nazwa polska | Opis |
|---|---|---|
| `character` | znak | cyfra 0–9 albo litera używana w kodach (bez Q i V) |
| `value` | wartość | wartość znaku w algorytmie cyfry kontrolnej |

## Podstawa prawna

- Kody wydziałów: załącznik nr 1 do rozporządzenia Ministra Sprawiedliwości z dnia 20 sierpnia 2003 r. w sprawie sposobu przenoszenia treści dotychczasowej księgi wieczystej do struktury księgi wieczystej prowadzonej w systemie informatycznym, tekst jednolity Dz.U. 2016 poz. 463.
- Sądy prowadzące księgi wieczyste: rozporządzenie Ministra Sprawiedliwości z dnia 25 września 2014 r. w sprawie określenia sądów rejonowych prowadzących księgi wieczyste oraz obszarów ich właściwości miejscowej, tekst jednolity Dz.U. 2025 poz. 657.
- Obszary właściwości sądów: rozporządzenie Ministra Sprawiedliwości z dnia 28 grudnia 2018 r. w sprawie ustalenia siedzib i obszarów właściwości sądów apelacyjnych, sądów okręgowych i sądów rejonowych oraz zakresu rozpoznawanych przez nie spraw, tekst jednolity Dz.U. 2026 poz. 492.

Akty normatywne nie są przedmiotem prawa autorskiego (art. 4 pkt 1 ustawy z dnia 4 lutego 1994 r. o prawie autorskim i prawach pokrewnych, Dz.U. 2025 poz. 24).

## Jak powstało zestawienie

1. Z tekstu rozporządzenia o obszarach właściwości sądów odczytaliśmy, które gminy należą do którego sądu rejonowego oraz do którego sądu okręgowego i apelacyjnego należy ten sąd.
2. Z rozporządzenia o sądach prowadzących księgi wieczyste odczytaliśmy, który sąd prowadzi księgi dla obszaru każdego sądu. Wyjątki dla pojedynczych gmin (np. Rabka-Zdrój, Szydłów, gminy wokół Krakowa) wpisaliśmy ręcznie i porównaliśmy z tekstem rozporządzenia.
3. Nazwy gmin dopasowaliśmy do kodów TERYT. Gminy o tej samej nazwie rozróżniliśmy po powiecie.
4. Kody wydziałów przypisaliśmy do sądów po nazwie sądu w wierszu wykazu. Kod wydziału zamiejscowego przypisaliśmy do sądu, którego jest wydziałem.
5. Każdy z 348 kodów porównaliśmy z urzędowym PDF wykazu. Wyniki kontroli są w pliku `CHECKS.md`.

## Ograniczenia

- **Wykaz kodów nie obowiązuje od 5 sierpnia 2017 r.** Załącznik nr 1 uchyliło rozporządzenie z dnia 31 lipca 2017 r. (Dz.U. 2017 poz. 1500). Obecny tekst jednolity tego rozporządzenia (Dz.U. 2024 poz. 1584) nie zawiera wykazu kodów i nie znaleźliśmy aktu, który by go zastąpił. Kody z wykazu nadal występują w numerach ksiąg, ale wydziały utworzone później mogą mieć kody spoza wykazu.
- **Sąd Rejonowy w Czeladzi** (utworzony w 2023 r.) prowadzi księgi dla Czeladzi, Wojkowic i gminy Bobrowniki (powiat będziński). Wykaz z 2016 r. nie zawiera jego kodu, więc kolumna `department_codes` jest dla tych trzech gmin pusta.
- **Lublin** dzielą dwa sądy wzdłuż ulic opisanych w rozporządzeniu. Plik podaje oba sądy; właściwy sąd dla adresu trzeba sprawdzić w rozporządzeniu.
- **Warszawa i Poznań:** sąd ma kilka kodów, a wykaz przypisywał je do części miasta. Kody dzielnic Warszawy są w osobnym pliku; dla Poznania opis części miasta jest w kolumnie `annex_department`.
- **Wydziały zamiejscowe:** wykaz opisuje 41 kodów jako wydziały zamiejscowe. Nie sprawdzaliśmy, czy każdy z tych wydziałów nadal istnieje; kod przypisujemy do sądu macierzystego.
- **Dwa błędy druku poprawione:** w urzędowym tekście kod Sądu Rejonowego w Kwidzynie, wydziału zamiejscowego w Sztumie, wydrukowano jako `GD21`, a kod Sądu Rejonowego w Zamościu jako `ZAIZ`. Kod ma zawsze postać litera-litera-cyfra-litera, więc podajemy `GD2I` (pierwszy kod tego sądu to `GD1I`) i `ZA1Z`. Pierwotny zapis jest w kolumnie `annex_printed_code`.
- **Kod w numerze księgi wskazuje wydział, w którym księgę założono albo do którego ją przeniesiono podczas migracji.** Po zmianie granic właściwości księga zwykle zachowuje numer, więc kod w numerze może wskazywać inny sąd niż sąd dziś właściwy dla gminy.
- Zestawienie nie zawiera numerów ani treści ksiąg wieczystych.

## Znane zmiany od 1 stycznia 2027 r.

- Gmina wiejska Chełm (TERYT 0603032) zmienia nazwę na „Pokrówka” (Dz.U. 2026 poz. 1023, § 5). Rozporządzenie zmieniające obszary właściwości sądów (Dz.U. 2026 poz. 1448) wpisuje nową nazwę do obszaru Sądu Rejonowego w Chełmie. Sąd i kod wydziału się nie zmieniają.
- 12 miejscowości otrzymuje status miasta (Dz.U. 2026 poz. 1023, § 3), więc ich gminy wiejskie stają się miejsko-wiejskimi i ostatnia cyfra kodu TERYT zmieni się z 2 na 3. Dotyczy to gmin: Choceń, Milejów, Rzekuń, Czudec, Gorzyce (powiat tarnobrzeski), Wielopole Skrzyńskie, Żołynia, Bakałarzewo, Filipów, Mielnik, Kazimierz Biskupi, Kobyla Góra. Sądy się nie zmieniają.
- Ten sam akt przesuwa granice sześciu par gmin; w każdej parze obie gminy należą do tego samego sądu.

Wiersze gminy Chełm i tych 12 gmin mają opis w kolumnie `note`. Kolejną wersję opublikujemy po 1 stycznia 2027 r., gdy rejestr TERYT przyjmie nowe kody.

## Cyfra kontrolna numeru księgi

Numer księgi ma postać `KOD/NNNNNNNN/C`, np. `XY1Z/00012345/3` (numer fikcyjny). Rozporządzenie mówi tylko, że cyfrę kontrolną wylicza się na podstawie kodu wydziału i numeru księgi (§ 3 ust. 3 rozporządzenia z 20 sierpnia 2003 r.); nie podaje algorytmu. Poniższy algorytm sprawdziliśmy na 15 numerach ksiąg opublikowanych przez organy publiczne w ogłoszeniach o przetargach (wynik: 15 zgodnych).

1. Weź 12 znaków: kod wydziału i 8 cyfr numeru.
2. Zamień każdy znak na wartość z pliku `kw_check_digit_values.csv` (cyfry 0–9 mają swoją wartość, X = 10, A = 11, B = 12, … Z = 33, bez Q i V).
3. Pomnóż wartości przez wagi 1, 3, 7, 1, 3, 7, 1, 3, 7, 1, 3, 7.
4. Zsumuj iloczyny. Cyfra kontrolna to reszta z dzielenia sumy przez 10.

Przykład `XY1Z/00012345`: 10·1 + 32·3 + 1·7 + 33·1 + 0·3 + 0·7 + 0·1 + 1·3 + 2·7 + 3·1 + 4·3 + 5·7 = 213, cyfra kontrolna 3.

Poprawna cyfra kontrolna nie oznacza, że księga istnieje.

## Dane źródłowe i licencja

Kody TERYT i nazwy gmin, powiatów i województw pochodzą ze zbioru „Państwowy rejestr granic i powierzchni jednostek podziałów terytorialnych kraju (PRG)” Głównego Urzędu Geodezji i Kartografii (https://dane.gov.pl/pl/dataset/726), pobranego 18 grudnia 2026 r. przez usługę WFS. Zbiór jest udostępniany na licencji CC BY 4.0. Opracowano na podstawie materiałów państwowego zasobu geodezyjnego i kartograficznego.

Zestawienie udostępniamy na licencji Creative Commons Uznanie autorstwa 4.0 Międzynarodowe (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/deed.pl

## Aktualizacja

Po każdej zmianie rozporządzeń o obszarach właściwości sądów albo podziału terytorialnego. Najbliższa: po 1 stycznia 2027 r.

## Jak cytować

kwadres.pl (BSI OÜ). *Kody wydziałów ksiąg wieczystych i sądy prowadzące księgi wieczyste według gmin*, wersja 2026.12.18. CC BY 4.0. https://kwadres.pl/kody-wydzialow-ksiag-wieczystych

## Kontakt

Błędy i zmiany przepisów: info@kwadres.pl

---

# Polish land register department codes and competent district courts by gmina

A CSV dataset with:

- the 348 four-character land register (księgi wieczyste, KW) department codes, each assigned to a district court (sąd rejonowy), regional court (sąd okręgowy) and court of appeal (sąd apelacyjny);
- the district court that keeps land registers for each of Poland's 2,479 gminas (municipalities), with that court's department codes;
- the department codes for the 18 districts of Warsaw;
- the character values used to compute the check digit of a land register number.

304 district courts keep land registers; 303 of them have a code on the list, and the District Court in Czeladź has none.

Law as of 18 December 2026; the data are valid until 31 December 2026. Changes from 1 January 2027 are listed under "Known changes".

Interactive version (code and gmina lookup, in Polish): https://kwadres.pl/kody-wydzialow-ksiag-wieczystych

## Files

| File | Rows | Content |
|---|---|---|
| `data/kw_department_codes.csv` | 348 | department code, district, regional and appeal court, row and wording in the official list |
| `data/kw_courts_by_gmina.csv` | 2,479 | gmina (TERYT code), county, voivodeship, district court keeping land registers, department codes |
| `data/kw_warsaw_districts.csv` | 18 | Warsaw district, department code |
| `data/kw_check_digit_values.csv` | 34 | value of each character in the check-digit algorithm |

Format: UTF-8 without BOM, comma separator, header row. Court and place names are in Polish; the `note` column is in English. Column definitions are in the tables above (the "Nazwa polska" column gives the Polish name) and in `datapackage.json`.

## Legal basis

- Department codes: annex 1 to the Regulation of the Minister of Justice of 20 August 2003 on transferring the content of existing land registers into the electronic land register structure, consolidated text Dz.U. 2016 item 463.
- Courts keeping land registers: Regulation of the Minister of Justice of 25 September 2014 on the district courts that keep land registers and their territorial jurisdiction, consolidated text Dz.U. 2025 item 657.
- Court areas: Regulation of the Minister of Justice of 28 December 2018 on the seats and territorial jurisdiction of courts of appeal, regional courts and district courts, consolidated text Dz.U. 2026 item 492.

Normative acts are not subject to copyright in Poland (Article 4(1) of the Act of 4 February 1994 on copyright and related rights, Dz.U. 2025 item 24).

## Method

1. From the court-area regulation we read which gminas belong to each district court, and the regional court and court of appeal of each district court.
2. From the land register regulation we read which court keeps the registers for each court's area. The exceptions for single gminas (e.g. Rabka-Zdrój, Szydłów, gminas around Kraków) were entered by hand and checked against the regulation text.
3. Gmina names were matched to TERYT codes. Gminas with the same name were told apart by county.
4. Department codes were assigned to courts by the court name in the row of the official list. The code of a branch department (wydział zamiejscowy) was assigned to the court it belongs to.
5. Every one of the 348 codes was compared with the official PDF of the list. Results of the checks are in `CHECKS.md`.

## Limitations

- **The code list has not been in force since 5 August 2017.** Annex 1 was repealed by the regulation of 31 July 2017 (Dz.U. 2017 item 1500). The current consolidated text of that regulation (Dz.U. 2024 item 1584) contains no code list, and we found no act that replaced it. The codes still appear in land register numbers, but departments created later may use codes not on the list.
- **The District Court in Czeladź** (created in 2023) keeps the registers for Czeladź, Wojkowice and the gmina of Bobrowniki (Będzin county). The 2016 list has no code for it, so `department_codes` is empty for these three gminas.
- **Lublin** is divided between two courts along streets described in the regulation. The file gives both courts; the court for a given address must be checked in the regulation.
- **Warsaw and Poznań:** the court has several codes, which the list assigned to parts of the city. The Warsaw district codes are in a separate file; for Poznań the parts of the city are described in `annex_department`.
- **Branch departments:** the list describes 41 codes as branch departments. We did not verify that each still exists; the code is assigned to the parent court.
- **Two misprints corrected:** the official text prints the code of the District Court in Kwidzyn, branch in Sztum, as `GD21` and the code of the District Court in Zamość as `ZAIZ`. A code is always letter-letter-digit-letter, so we give `GD2I` (the court's first code is `GD1I`) and `ZA1Z`. The printed form is kept in `annex_printed_code`.
- **The code in a land register number identifies the department where the register was opened or to which it was migrated.** When court boundaries change, a register usually keeps its number, so the code may point to a different court from the one now competent for the gmina.
- The dataset contains no land register numbers or register content.

## Known changes from 1 January 2027

- The rural gmina of Chełm (TERYT 0603032) is renamed Pokrówka (Dz.U. 2026 item 1023, § 5). The amendment of the court-area regulation (Dz.U. 2026 item 1448) puts the new name in the area of the District Court in Chełm. Court and department code do not change.
- 12 localities receive town status (Dz.U. 2026 item 1023, § 3), so their rural gminas become urban-rural and the last digit of the TERYT code changes from 2 to 3: Choceń, Milejów, Rzekuń, Czudec, Gorzyce (Tarnobrzeg county), Wielopole Skrzyńskie, Żołynia, Bakałarzewo, Filipów, Mielnik, Kazimierz Biskupi, Kobyla Góra. Courts do not change.
- The same act moves the boundary between six pairs of gminas; in each pair both gminas belong to the same court.

The rows for Chełm and the 12 gminas are marked in the `note` column. The next version will follow after 1 January 2027, once the TERYT register carries the new codes.

## Check digit of a land register number

A land register number has the form `CODE/NNNNNNNN/C`, e.g. `XY1Z/00012345/3` (a fictitious number). The regulation states only that the check digit is computed from the department code and the register number (§ 3(3) of the regulation of 20 August 2003); it gives no algorithm. We tested the algorithm below on 15 register numbers published by public bodies in property sale notices (15 of 15 matched).

1. Take 12 characters: the department code and the 8 digits of the number.
2. Replace each character with its value from `kw_check_digit_values.csv` (digits 0–9 keep their value, X = 10, A = 11, B = 12, … Z = 33; Q and V are not used).
3. Multiply the values by the weights 1, 3, 7, 1, 3, 7, 1, 3, 7, 1, 3, 7.
4. Add the products. The check digit is the sum modulo 10.

Example `XY1Z/00012345`: 10·1 + 32·3 + 1·7 + 33·1 + 0·3 + 0·7 + 0·1 + 1·3 + 2·7 + 3·1 + 4·3 + 5·7 = 213, check digit 3.

A valid check digit does not mean the register exists.

## Source data and licence

TERYT codes and the names of gminas, counties and voivodeships come from the dataset "Państwowy rejestr granic i powierzchni jednostek podziałów terytorialnych kraju (PRG)" (National Register of Boundaries) of the Head Office of Geodesy and Cartography (GUGiK), https://dane.gov.pl/pl/dataset/726, retrieved on 18 December 2026 through its WFS service. It is published under CC BY 4.0. Opracowano na podstawie materiałów państwowego zasobu geodezyjnego i kartograficznego (prepared using materials of the national geodetic and cartographic resource).

This dataset is published under Creative Commons Attribution 4.0 International (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/

## Updates

After each change of the court-area regulations or of the territorial division. Next: after 1 January 2027.

## How to cite

kwadres.pl (BSI OÜ). *Polish land register department codes and competent district courts by gmina*, version 2026.12.18. CC BY 4.0. https://kwadres.pl/kody-wydzialow-ksiag-wieczystych

## Contact

Errors and changes in the law: info@kwadres.pl
