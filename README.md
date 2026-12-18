# Projekt chwytaka - Systemy CAD/CAM

**Imię i nazwisko:** Miłosz Dębowski  
**Numer albumu:** 415045  
**Grupa:** 1


**Środowisko CAD:** Autodesk Inventor 2027.1  
**Slicer CAM:** Bambu Studio

---

## 1. Opis zadania

### 1.1. Skoczek i założenia dotyczące chwytu

Zadaniem projektowym było opracowanie chwytaka przeznaczonego do podnoszenia przydzielonej figury szachowej - skoczka wykonanego metodą druku 3D. Ze względu na rozbudowaną geometrię górnej części figury, zmierzono wymiary skoczka w kilku miejscach i na tej podstawie utworzono uproszczony model przypominający pionka, w którym najistotniejsze są średnice na odpowiednich wysokościach.

| Parametr skoczka | Wartość zmierzona |
| :--- | :---: |
| Masa | 26 g |
| Wysokość całkowita (z rogami) | 74,50 mm |
| Wysokość bez rogów | 69,00 mm |
| Średnica podstawy (kołowej) | 30,10-30,20 mm |
| Średnica przewężenia (szyjki) nad podstawą | 21,00-21,15 mm |
| Maksymalna szerokość | 38,90 mm |
| Maksymalna długość (bez głowy / z głową) | 26,40 mm / 37,90 mm |

Założono chwyt obejmujący walcowe przewężenie skoczka o średnicy 21,00-21,15 mm, znajdujące się bezpośrednio nad podstawą. Rozszerzona górna część figury stanowi dodatkowe zabezpieczenie przed wysunięciem się jej w dół podczas podnoszenia. W końcówkach obu palców chwytaka zaprojektowano wklęsłe wycięcia o promieniu R = 10,60 mm (Ø21,20 mm), dopasowane do średnicy szyjki z niewielkim luzem.

| Rzeczywisty skoczek | Uproszczony model CAD (przypominający pionka) |
| :---: | :---: |
| <img src="Screenshots_and_videos/PXL_20261217_212827388.PORTRAIT.ORIGINAL.jpg" alt="Rzeczywisty pionek szachowy - skoczek" height="340"> | <img src="Screenshots_and_videos/Zrzut%20ekranu%202026-12-17%20222946.png" alt="Uproszczony model CAD skoczka" height="340"> |

### 1.2. Wybór schematu kinematycznego chwytaka

Zastosowano chwytak obrotowy zębaty o przełożeniu 1:1, w którym dwa wycinki kół zębatych są zintegrowane bezpośrednio z palcami i zazębiają się ze sobą, a napęd obrotowy podawany jest na oś lewego palca.

Najbardziej zbliżonym rozwiązaniem ze schematów przedstawionych na zajęciach jest schemat chwytaka z 4 wiersza 3 kolumny. Ze względu na wymóg zastosowania serwonapędu MG996R zazębiono oba koła zębate bezpośrednio ze sobą i podano moment serwa wprost na jeden z palców, co uprościło konstrukcję.

* **Napęd:** serwonapęd MG996R z dwuramiennym orczykiem.
* **Przeniesienie ruchu:** orczyk serwa przykręcono bezpośrednio do lewego palca, który pełni rolę członu napędzającego. Wycinek uzębienia na lewym palcu zazębia się z analogicznym wycinkiem na prawym palcu, wymuszając przeciwny ruch szczęk.
* **Dostosowanie prawego palca:** prawy palec obraca się na tulejce osadzonej na śrubie M4×25 i oddzielonej od podstawy podkładką o grubości 1,60 mm, co wyrównuje płaszczyznę pracy obu palców.
* **Konstrukcja podstawy:** podstawa pełni rolę korpusu z gniazdem na serwomechanizm, otworem na oś prawego palca, przednim ogranicznikiem oraz tylnym kątownikiem z czterema otworami montażowymi Ø4,20 mm.

---

## 2. Chwytak

### 2.1. Założenia projektowe i obliczenia analityczne

Chwytak projektowano (bez dedykowanego ramienia robota) pod kątem napędu MG996R oraz gabarytów skoczka.

* **Geometria szczęk i uzębienia:**
  * długość robocza palców od osi obrotu do czoła: 62,00 mm, grubość palców: 5,00 mm,
  * wycięcie chwytające: R = 10,60 mm (dopasowane do szyjki figury Ø21,00-21,15 mm),
  * przekładnia zębata (wycinki na obu palcach): moduł m = 2 mm, liczba zębów koła bazowego z = 15 (wycinek: 4 zęby), kąt przyporu α = 20°, średnica podziałowa d = 30 mm, średnica wierzchołkowa d<sub>a</sub> = 34 mm, średnica stóp d<sub>f</sub> = 25 mm, odległość osi a = 30 mm.
* **Luzy montażowe pod druk 3D:** otwór w prawym palcu (Ø6,40 mm) względem średnicy zewnętrznej tulejki (Ø6,00 mm) zapewnia luz 0,40 mm, a otwór tulejki (Ø4,30 mm) umożliwia swobodne przejście śruby M4.
* **Uwaga dotycząca obliczeń analitycznych:** w ramach projektu nie przeprowadzono obliczeń analitycznych siły chwytu ani momentu napędowego przed etapem modelowania CAD. Dobór geometrii wykonano pod serwonapęd MG996R, a proste oszacowanie siły przed analizą MES opisano w rozdziale 3.2.

### 2.2. Model CAD - rysunek złożeniowy i zestawienie części (BOM)

![Rysunek złożeniowy chwytaka wraz z listą części](Screenshots_and_videos/Bom_and_Isometry/izometria.jpg)

| Struktura złożenia w Autodesk Inventor | Wybrane części autorskie (podstawa, palec lewy, palec prawy) |
| :---: | :---: |
| <img src="Screenshots_and_videos/Zrzut%20ekranu%202026-12-17%20213925.png" alt="Drzewo modelu złożenia" height="360"> | <img src="Screenshots_and_videos/Parts/Zrzut%20ekranu%202026-12-17%20221009.png" alt="Podstawa" width="220"><br><img src="Screenshots_and_videos/Parts/Zrzut%20ekranu%202026-12-17%20220930.png" alt="Palec lewy" width="220"><br><img src="Screenshots_and_videos/Parts/Zrzut%20ekranu%202026-12-17%20220944.png" alt="Palec prawy" width="220"> |

#### Zestawienie części (BOM)

Poniżej przedstawiono zestawienie części wchodzących w skład chwytaka (serwonapęd i orczyk to gotowe modele importowane ze strony GrabCAD, stąd ich oznaczenia w tabeli z programu):

| Poz. | Numer części (CAD) | Ilość | Opis / funkcja w złożeniu |
| :---: | :--- | :---: | :--- |
| 1 | `Podstawa` | 1 | Korpus chwytaka (druk 3D) |
| 2 | `Palec_lewy` | 1 | Palec napędzany przez orczyk serwa (druk 3D) |
| 3 | `Palec_prawy` | 1 | Palec napędzany przez przekładnię zębatą (druk 3D) |
| 4 | `Compound` | 1 | Serwomechanizm MG996R (model importowany) |
| 5 | `arm_2pad` | 1 | Dwuramienny orczyk serwomechanizmu (model importowany) |
| 6 | `podkladka_prawa` | 1 | Podkładka dystansowa pod prawy palec (druk 3D) |
| 7 | `Tulejka_M4` | 1 | Tulejka kołnierzowa osi obrotu prawego palca (druk 3D) |
| 8 | `ISO 4762 - M3 x 12` | 4 | Śruba imbusowa M3×12 - mocowanie serwomechanizmu do podstawy |
| 9 | `ISO 7089 - 3` | 4 | Podkładka okrągła M3 pod nakrętki mocowania serwa |
| 10 | `ISO 4032 - M3` | 4 | Nakrętka sześciokątna M3 - mocowanie serwomechanizmu |
| 11 | `ISO 4762 - M4 x 25` | 1 | Śruba imbusowa M4×25 - oś obrotu prawego palca |
| 12 | `DIN 985 - M4` | 1 | Nakrętka samohamowna M4 zabezpieczająca oś prawego palca |
| 13 | `DIN 912 - M1,6 x 5` | 2 | Śruba imbusowa M1,6×5 - połączenie orczyka z lewym palcem |

---

## 3. Analiza

### 3.1. Analiza ruchu

#### Nadanie wiązań

W złożeniu zdefiniowano łącznie 30 wiązań (podstawa jest unieruchomiona jako baza układu; podgląd wszystkich okien edycji dostępny jest w [zestawie zrzutów wiązań](Screenshots_and_videos/Assembly/)).

![Lista zależności w złożeniu](Screenshots_and_videos/Assembly/Zrzut%20ekranu%202026-12-17%20215440.png)

Kluczowe wiązania odpowiadające za ruch mechanizmu i pozycjonowanie elementów:

| Wiązanie w Inventorze | Powiązane komponenty | Parametry i rola |
| :--- | :--- | :--- |
| `Kątowe:1` | Podstawa - palec lewy | Zakres ruchu lewego palca: Min = 70,00°, Maks = 90,00° (położenie spoczynkowe 70,00°), czyli skok kątowy 20°. |
| `Obrót:1` (Ruch) | Palec lewy - palec prawy | Wiązanie ruchu obrotowego, przełożenie 1 ul, kierunek przeciwbieżny (odwzorowanie zazębienia kół o z<sub>1</sub> = z<sub>2</sub> = 15). |
| `Wstawiające:4` | Palec prawy - podstawa | Osadzenie prawego palca w osi otworu podstawy z odsunięciem 1,60 mm (grubość podkładki dystansowej). |
| `Zestawiające:1-2` | Palec lewy - serwomechanizm | Osadzenie lewego palca współosiowo i płaszczyznowo na wale wyjściowym serwa. |
| `Zestawiające:3-4`, `Kątowe:2` | Orczyk - palec lewy | Sztywne powiązanie orczyka z lewym palcem (kąt 0,00°). |
| `Wstawiające:5-6` | Serwomechanizm - podstawa | Pozycjonowanie korpusu serwa w gnieździe podstawy. |
| `Wstawiające:7-8` | Podkładka, tulejka M4 - podstawa | Osadzenie podkładki i tulejki w osi prawego palca. |
| `Wstawiające:9-24` | Elementy złączne | Mocowanie śrub, podkładek i nakrętek M3, M4 oraz M1,6. |
| `Równoległe:1-3` | Skoczek - podstawa | Ustawienie modelu figury w strefie chwytu (odsunięcia: 0 mm, −48,00 mm, −29,50 mm). |

| Wiązanie `Kątowe:1` (70°-90°) | Wiązanie ruchu `Obrót:1` (przełożenie 1:1) |
| :---: | :---: |
| ![Wiązanie Kątowe:1](Screenshots_and_videos/Assembly/Zrzut%20ekranu%202026-12-17%20215708.png) | ![Wiązanie Obrót:1](Screenshots_and_videos/Assembly/Zrzut%20ekranu%202026-12-17%20215735.png) |

#### Kluczowe pozycje chwytaka

Ruch chwytaka zrealizowano w zadanym zakresie kątowym 20°. Cały przebieg ruchu widoczny jest w animacji poniżej.

| Pozycja otwarta (widok z lewej) | Pozycja zamknięta - chwyt figury |
| :---: | :---: |
| ![Chwytak otwarty - widok z lewej](Screenshots_and_videos/Positions/Zrzut%20ekranu%202026-12-17%20213859.png) | ![Chwytak zamknięty - chwyt skoczka](Screenshots_and_videos/Positions/Zrzut%20ekranu%202026-12-17%20213850.png) |

| Pozycja otwarta (widok z prawej) | Animacja zamykania chwytaka |
| :---: | :---: |
| ![Chwytak otwarty - widok z prawej](Screenshots_and_videos/Positions/Zrzut%20ekranu%202026-12-17%20213748.png) | ![Animacja zamykania chwytaka](Screenshots_and_videos/zamykanie.gif) |

### 3.2. Obliczenia MES

Analizę statyczną MES przeprowadzono w module Analiza naprężeń programu Autodesk Inventor (szczegółowe wyniki zawiera [pełny raport analizy MES](Documentation/Palec_prawy.ipt%20Raport%20analizy%20napr%C4%99%C5%BCe%C5%84%2010.12.2026.html)).

* **Wybór części krytycznej:** do analizy wybrano prawy palec, ponieważ jest to element zaciskający się wokół szyjki figury, a jednocześnie moment zamykający jest na niego przenoszony poprzez uzębienie palca lewego.
* **Materiał przyjęty w analizie:** Tworzywo sztuczne ABS: gęstość ρ = 1,06 g/cm³, granica plastyczności R<sub>e</sub> = 20 MPa, wytrzymałość na rozciąganie R<sub>m</sub> = 29,6 MPa, moduł Younga E = 2,24 GPa, współczynnik Poissona ν = 0,38. Objętość modelu: 6177,56 mm³, masa: 6,55 g.
* **Oszacowanie obciążenia i warunki brzegowe:**
  * **Dobór siły 15 N:** serwomechanizm MG996R generuje moment ok. 1,0 N·m, co daje ok. 0,5 N·m (500 N·mm) na jeden palec. Dla ramienia L = 62 − 14 = 48 mm odpowiada to sile F = 500 / 48 ≈ 10,4 N. Wartość tę zwiększono do 15,00 N, aby zapewnić bezpieczny zapas. Siłę przyłożono we wcięciu R = 10,60 mm, w miejscu, w którym chwytana figura odpycha szczękę.
  * **Podparcie osi:** otwór Ø6,40 mm podparto wiązaniem sworznia (zablokowane kierunki promieniowy i osiowy, swobodny obrót), ponieważ palec osadzony jest na tulejce i wykonuje względem niej wyłącznie ruch obrotowy.
  * **Opór na uzębieniu:** zablokowano powierzchnie boczne zębów, ponieważ podczas zaciskania chwytaka są one przytrzymywane przez zazębiony drugi palec.
  * **Siatka MES:** 1989 węzłów, 934 zakrzywione elementy czworościenne (średnia wielkość elementu: 0,05 średnicy modelu).

#### Podsumowanie wyników analizy statycznej

| Wielkość wynikowa | Wartość minimalna | Wartość maksymalna |
| :--- | :---: | :---: |
| Naprężenie zredukowane Von Misesa | 0,0025 MPa | 5,897 MPa |
| Pierwsze naprężenie główne | −0,615 MPa | 8,347 MPa |
| Trzecie naprężenie główne | −3,934 MPa | 2,080 MPa |
| Przemieszczenie całkowite | 0 mm | 0,1909 mm |
| Współczynnik bezpieczeństwa (wzgl. R<sub>e</sub> = 20 MPa) | 3,39 | 15,00 |
| Równoważne odkształcenie | 0,000001 | 0,002514 |
| Siła reakcji - `Wiązanie sworznia:1` | - | 47,01 N |
| Siła reakcji - `Wiązanie nieruchome:1` | - | 44,76 N |

| Siatka MES i warunki brzegowe | Naprężenia zredukowane Von Misesa (maks. 5,897 MPa) |
| :---: | :---: |
| ![Siatka MES i obciążenia](Screenshots_and_videos/FEM/Zrzut%20ekranu%202026-12-17%20221836.png) | ![Mapa naprężeń Von Misesa](Screenshots_and_videos/FEM/Zrzut%20ekranu%202026-12-17%20222047.png) |

| Przemieszczenie całkowite (maks. 0,1909 mm) | Współczynnik bezpieczeństwa (min. 3,39) |
| :---: | :---: |
| ![Mapa przemieszczeń](Screenshots_and_videos/FEM/Zrzut%20ekranu%202026-12-17%20222238.png) | ![Mapa współczynnika bezpieczeństwa](Screenshots_and_videos/FEM/Zrzut%20ekranu%202026-12-17%20222322.png) |

Maksymalne naprężenia zredukowane (5,897 MPa) występują w strefie przejścia ramienia palca w tarczę zębatą oraz u podstawy zębów i pozostają znacznie poniżej granicy plastyczności materiału (20 MPa). Minimalny współczynnik bezpieczeństwa wynosi 3,39, a maksymalne ugięcie na końcu palca nie przekracza 0,191 mm, co potwierdza wystarczającą wytrzymałość i sztywność części przy zadanym obciążeniu 15 N.

---

## 4. CAM

Wszystkie części konstrukcyjne chwytaka przewidziano do wykonania w technologii druku 3D (FDM), w związku z czym wariant obróbki skrawaniem CNC nie jest realizowany.

### 4.1. Przygotowanie modeli 3D do druku (Bambu Studio)

Pięć części (podstawa, palec lewy, palec prawy, tulejka M4 oraz podkładka) przygotowano do druku w jednym projekcie w programie Bambu Studio. Jako materiał do druku wybrano PLA.

| Parametr druku 3D | Wartość |
| :--- | :--- |
| Podpory | Włączone - typ drzewiasty automatyczny pod podstawę |
| Zużycie filamentu (model / podpora / łącznie) | 28,25 g (9,47 m) / 1,94 g (0,65 m) / 30,19 g (10,12 m) |
| Szacowany czas druku (model / łącznie z przygotowaniem) | 1 h 21 min / 1 h 38 min |
| Szacowany koszt filamentu | ok. 5,02 zł (według ceny ROSA3D PLA: 49,90 zł / 300 g) |

| Rozmieszczenie 5 części na stole roboczym | Pocięty zestaw wraz z podporami i wynikiem cięcia |
| :---: | :---: |
| ![Rozmieszczenie części w Bambu Studio](Screenshots_and_videos/Bambu_studio/Zrzut%20ekranu%202026-12-17%20233609.png) | ![Wynik cięcia w Bambu Studio](Screenshots_and_videos/Bambu_studio/Zrzut%20ekranu%202026-12-17%20233336.png) |

| Podsumowanie wyniku cięcia | Ustawienia procesu w slicerze | Zbliżenie podpory drzewiastej |
| :---: | :---: | :---: |
| ![Wynik cięcia - zbliżenie](Screenshots_and_videos/Bambu_studio/Zrzut%20ekranu%202026-12-17%20233343.png) | ![Ustawienia procesu](Screenshots_and_videos/Bambu_studio/Zrzut%20ekranu%202026-12-17%20233349.png) | ![Podpora drzewiasta](Screenshots_and_videos/Bambu_studio/Zrzut%20ekranu%202026-12-17%20233400.png) |

### 4.2. Wycena zlecenia wydruku 3D na platformach zewnętrznych

Pięć drukowanych części poddano wycenie na trzech platformach (wybierając najtańsze dostępne warianty):

| Platforma | Wybrana technologia / materiał | Koszt wykonania 5 części | Uwagi z wyceny |
| :--- | :--- | :---: | :--- |
| CADXpert | PA 12 (SAF / MJF) | 85,75 zł | Podstawa: 64,43 zł, palec prawy: 8,27 zł, palec lewy: 8,05 zł, tulejka M4: 2,50 zł, podkładka: 2,50 zł. |
| JLC3DP | - | - | Platforma nie pozwala na wydruk z PLA elementów o wymiarze poniżej 5 mm. |
| PCBWay | PLA (biały) | 13,70 USD | Łączny koszt 5 części: 13,70 USD. |

| Wycena CADXpert | Wycena PCBWay (PLA) |
| :---: | :---: |
| ![Wycena CADXpert](Screenshots_and_videos/Price_comparison/Zrzut%20ekranu%202026-12-17%20142414.png) | ![Wycena PCBWay](Screenshots_and_videos/Price_comparison/Zrzut%20ekranu%202026-12-17%20143417.png) |

| JLC3DP - ograniczenie gabarytowe dla PLA-C |
| :---: |
| <img src="Screenshots_and_videos/Price_comparison/Zrzut%20ekranu%202026-12-17%20142915.png" alt="JLC3DP - blokada PLA-C" width="500"> |

---

## 5. Dokumentacja

### 5.1. Rysunki złożeniowe i wykonawcze

Poniżej zestawiono rysunki wykonawcze zaprojektowanych części (rysunek złożeniowy wraz z listą części zamieszczono w rozdziale 2.2). Wersje PDF poszczególnych rysunków dostępne są pod odnośnikami: [rysunek złożeniowy](Documentation/izometria_final.pdf), [podstawa](Documentation/rysunek_podstawa.pdf), [palec lewy](Documentation/rysunek_lewy_palec.pdf), [palec prawy](Documentation/rysunek_prawy_palec.pdf), [podkładka i tulejka](Documentation/rysunek_tulejka_i_podkladka.pdf).

| Podstawa | Palec lewy |
| :---: | :---: |
| ![Rysunek wykonawczy - Podstawa](Screenshots_and_videos/Bom_and_Isometry/podstawa.jpg) | ![Rysunek wykonawczy - Palec lewy](Screenshots_and_videos/Bom_and_Isometry/Palec_lewy.jpg) |

| Palec prawy | Podkładka i tulejka |
| :---: | :---: |
| ![Rysunek wykonawczy - Palec prawy](Screenshots_and_videos/Bom_and_Isometry/Palec_prawy.jpg) | ![Rysunek wykonawczy - Podkładka i tulejka](Screenshots_and_videos/Bom_and_Isometry/tulejka_podkladka.jpg) |

### 5.2. Zestawienie kosztów

Zestawienie zakupowe elementów złącznych opracowano na podstawie cen części z Allegro (sklep Bejmet). Filament PLA, serwomechanizm MG996R oraz orczyk są zapewnione na potrzeby realizacji i nie były uwzględniane w kosztorysie zakupowym.

| Element złączny | Cena opakowania | Liczba szt. w opakowaniu | Cena jednostkowa | Ilość do projektu | Koszt bez nadmiaru | Koszt zakupu (z nadmiarem) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Śruba M3×12 DIN 912 (nierdzewna) | 4,89 zł | 10 | 0,489 zł | 4 | 1,96 zł | 4,89 zł |
| Podkładka M3 DIN 125 (nierdzewna) | 1,79 zł | 100 | 0,018 zł | 4 | 0,07 zł | 1,79 zł |
| Nakrętka M3 DIN 934 (nierdzewna) | 1,00 zł | 10 | 0,100 zł | 4 | 0,40 zł | 1,00 zł |
| Śruba M4×25 DIN 912 (nierdzewna) | 1,45 zł | 10 | 0,145 zł | 1 | 0,15 zł | 1,45 zł |
| Nakrętka samohamowna M4 DIN 985 | 1,40 zł | 20 | 0,070 zł | 1 | 0,07 zł | 1,40 zł |
| Śruba M1,6×5 DIN 912 (nierdzewna) | 1,59 zł | 10 | 0,159 zł | 2 | 0,32 zł | 1,59 zł |
| **Razem** | - | - | - | **16 szt.** | **2,96 zł** | **12,12 zł** |

#### Porównanie kosztów wykonania części drukowanych (5 części)

| Wariant wykonania części | Koszt wydruku 5 części | Uwagi |
| :---: | :---: | :---: |
| Druk własny (PLA) | ok. 5,02 zł (według ceny ROSA3D PLA) | Czas druku 1 h 38 min. |
| JLC3DP | - | Ograniczenie platformy - brak możliwości druku elementów poniżej 5 mm. |
| PCBWay (PLA) | 13,70 USD | - |
| CADXpert (PA 12) | 85,75 zł | - |
