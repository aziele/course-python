## Zad. 1
Plik [UP000005640_9606_human.fasta](../data/UP000005640_9606_human.fasta) zawiera sekwencje białkowe wszystkich genów człowieka.

Sekwencje mają format FASTA. W tym formacie, każdy rekord sekwencji rozpoczyna się pojedynczą linią nagłówka ze znakiem `>`. Pierwszy fragment nagłówka, przed pierwszą spacją, jest identyfikatorem białka. W kolejnych wierszach znajduje się sekwencja, która może być podzielona na kilka linii.

Napisz program `lab08.py`, który wczyta dane do słownika. Kluczami powinny być identyfikatory białek bez znaku `>`, a wartościami - pełne sekwencje.

Wyświetl liczbę wczytanych białek.

Wynik:

```
Proteins        : 20,652
```


## Zad. 2
Rozszerz program `lab08.py`, aby obliczał łączną, średnią, minimalną i maksymalną długość sekwencji białkowych. Średnią długość wyświetl z dokładnością do jednego miejsca po przecinku.

Wynik:

```
Proteins        : 20,652
Amino acids     : 11,455,143
Protein length
  min           : 2
  mean          : 554.7
  max           : 34,350
```


## Zad. 3
Rozszerz program `lab08.py`, aby obliczał liczbę wystąpień i procentowy udział każdego aminokwasu we wszystkich sekwencjach łącznie.

Przyjmij następujący zestaw 20 standardowych symboli aminokwasów:

```python
amino_acids = "ACDEFGHIKLMNPQRSTVWY"
```

Symbole spoza tego zestawu zlicz wspólnie w kategorii `other`. Procentowy udział oblicz względem łącznej długości wszystkich sekwencji, uwzględniając również symbole niestandardowe.

Pod podsumowaniem z poprzedniego zadania wyświetl wyniki w kolejności alfabetycznej, a kategorię other na końcu. Procenty wyświetl z dokładnością do trzech miejsc po przecinku.

```
Proteins        : 20,652
Amino acids     : 11,455,143
Protein length
  min           : 2
  mean          : 554.7
  max           : 34,350
Composition
  A             : 803,415    (7.014%)
  C             : 263,387    (2.299%)
  D             : 541,975    (4.731%)
  E             : 813,866    (7.105%)
  F             : 417,595    (3.645%)
  G             : 752,832    (6.572%)
  H             : 300,667    (2.625%)
  I             : 495,905    (4.329%)
  K             : 655,619    (5.723%)
  L             : 1,141,058  (9.961%)
  M             : 243,807    (2.128%)
  N             : 409,902    (3.578%)
  P             : 724,143    (6.322%)
  Q             : 546,047    (4.767%)
  R             : 645,981    (5.639%)
  S             : 957,810    (8.361%)
  T             : 615,912    (5.377%)
  V             : 681,751    (5.951%)
  W             : 138,850    (1.212%)
  Y             : 304,519    (2.658%)
  other         : 102        (0.001%)
```

## Zad. 4
Rozszerz program `lab08.py`, aby dla każdego białka zapisywał do pliku `protein_stats.tsv` jego identyfikator, długość oraz liczbę i procentowy udział symboli spoza zestawu 20 standardowych aminokwasów.

Procentowy udział oblicz względem długości danego białka i zapisz z dokładnością do trzech miejsc po przecinku. Kolumny rozdziel znakiem tabulacji (`\t`). W pierwszym wierszu umieść nazwy kolumn.


Przykładowa zawartość pliku `protein_stats.tsv`:

```
protein_id  length  other_count other_percent
sp|P49908|SEPP1_HUMAN 381 10  2.625
sp|Q92813|IOD2_HUMAN  273 2 0.733
sp|Q9NZV5|SELN_HUMAN  590 2 0.339
sp|O60613|SEP15_HUMAN 165 1 0.606
...
```


## Zad. 5 (dla chętnych)
Rozszerz program `lab08.py`, aby w pliku `protein_stats.tsv` zapisywał również opis każdego białka w dodatkowej kolumnie `protein_description`.

Za opis przyjmij cały tekst nagłówka FASTA znajdujący się po pierwszej spacji. Identyfikator białka powinien nadal znajdować się w osobnej kolumnie.


## Zad. 6 (dla chętnych)
Rozszerz program `lab08.py`, aby znajdował grupy białek o identycznych sekwencjach. Identyfikatory białek z każdej grupy zawierającej co najmniej dwa rekordy zapisz w osobnym wierszu pliku `identical_sequences.txt`, rozdzielając je spacjami.

Wyświetl również liczbę unikalnych sekwencji w całym zbiorze.

```
Unique sequences: 20,578
```

Przykładowa zawartość wynikowego pliku `identical_sequences.txt` (kolejność wierszy nie ma znaczenia).

```
sp|B3EWG5|FM25C_HUMAN sp|B3EWG6|FM25G_HUMAN sp|B3EWG3|FM25A_HUMAN
sp|P0DPH9|CX05B_HUMAN sp|A0A1B0GTR3|CX05A_HUMAN
sp|P0DMU8|CT455_HUMAN sp|P0DMV0|CT457_HUMAN sp|P0DMU7|CT456_HUMAN
sp|B7ZW38|HNRC3_HUMAN sp|P0DMR1|HNRC4_HUMAN
sp|H3BUK9|POTB2_HUMAN sp|A0A0A6YYL3|POTEB_HUMAN
...
```



