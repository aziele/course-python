## Zad. 1
Plik [UP000005640_9606_human.fasta](../data/UP000005640_9606_human.fasta) zawiera sekwencje białkowe wszystkich genów człowieka.

Sekwencje mają format FASTA. W tym formacie, każdy rekord sekwencji rozpoczyna się pojedynczą linią nagłówka ze znakiem `>`. Pierwszy fragment nagłówka, przed pierwszą spacją, jest identyfikatorem białka. W kolejnych wierszach znajduje się sekwencja, która może być podzielona na kilka linii.

Napisz program `lab08.py`, który wczyta dane do słownika. Kluczami powinny być identyfikatory białek bez znaku `>`, a wartościami - pełne sekwencje.

Wyświetl liczbę wczytanych białek.

Wynik:

```
Proteins        : ?
```


## Zad. 2
Rozszerz program `lab08.py`, aby obliczał sumaryczną liczbę wszystkich aminokwasów.

Wynik:

```
Proteins        : ?
Amino acids     : ?
```

## Zad. 3
Rozszerz program `lab08.py`, aby obliczał średnią, minimalną i maksymalną długość sekwencji białkowych. Średnią długość wyświetl z dokładnością do jednego miejsca po przecinku.

```
Proteins        : ?
Amino acids     : ?
Protein length
  min           : ?
  mean          : ?
  max           : ?
```


## Zad. 4
Rozszerz program `lab08.py`, aby obliczał liczbę wystąpień i procentowy udział każdego aminokwasu we wszystkich sekwencjach łącznie.

Przyjmij następujący zestaw 20 standardowych symboli aminokwasów:

```python
AMINO_ACIDS = "ACDEFGHIKLMNPQRSTVWY"
```

Symbole spoza tego zestawu zlicz wspólnie w kategorii `other`. Procentowy udział oblicz względem łącznej długości wszystkich sekwencji, uwzględniając również symbole niestandardowe.

Pod podsumowaniem z poprzedniego zadania wyświetl wyniki w kolejności alfabetycznej, a kategorię other na końcu. Procenty wyświetl z dokładnością do trzech miejsc po przecinku.

```
Proteins        : ?
Amino acids     : ?
Protein length
  min           : ?
  mean          : ?
  max           : ?
Composition
  A             : 803,415    (7.014%)
  C             : 263,387    (2.299%)
  ...
  other         : ?          (?%)
```

## Zad. 5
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


## Zad. 6 (dla chętnych)
Rozszerz program `lab08.py`, aby w pliku `protein_stats.tsv` zapisywał również opis każdego białka w dodatkowej kolumnie `protein_description`.

Za opis przyjmij cały tekst nagłówka FASTA znajdujący się po pierwszej spacji. Identyfikator białka powinien nadal znajdować się w osobnej kolumnie.


## Zad. 7 (dla chętnych)
Rozszerz program `lab08.py`, aby znajdował grupy białek o identycznych sekwencjach. Identyfikatory białek z każdej grupy zawierającej co najmniej dwa rekordy zapisz w osobnym wierszu pliku `identical_sequences.txt`, rozdzielając je spacjami.

Wyświetl również liczbę unikalnych sekwencji w całym zbiorze.

```
Unique sequences: ?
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
