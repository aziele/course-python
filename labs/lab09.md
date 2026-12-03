## Zad. 1
Napisz program `common_aa.py`, który poprosi użytkownika o wpisanie dwóch sekwencji białkowych i wyświetli w porządku alfabetycznym wszystkie wspólne symbole aminokwasów, każdy tylko raz.

```
Enter 1st protein sequence: MKSTGYWTRSFVCDH
Enter 2nd protein sequence: MGTYWSSQEG
```

Wynik:

```
['G', 'M', 'S', 'T', 'W', 'Y']
```


## Zad. 2
W trzech plikach [cancer1.txt](../data/cancer1.txt), [cancer2.txt](../data/cancer2.txt) i [control.txt](../data/control.txt) znajdują się nazwy genów, które wykazują podwyższony poziom ekspresji, odpowiednio, u pacjentów z nowotworem skóry, białaczki i ludzi zdrowych.

Utwórz program `common_genes.py`, który znajdzie geny występujące w obu plikach `cancer1.txt` i `cancer2.txt`, ale niewystępujące w pliku `control.txt`. Zapisz ich nazwy w kolejności alfabetycznej do pliku `cancer_common.txt`, po jednym genie w wierszu.

Input:

```
cancer1.txt     cancer2.txt       control.txt
-----             -----             -----
gene1             gene3             gene1
gene2             gene4             gene3
gene3             gene2             gene5
```

Output:

```
cancer_common.txt
-----
gene2
```


## Zad. 3
Czy angielski wyraz może jednocześnie wyglądać jak sekwencja białkowa?

Napisz program `protein_words.py`, który wczyta plik [english_words.txt](../data/english_words.txt) i znajdzie wszystkie wyrazy składające się wyłącznie z liter będących standardowymi symbolami aminokwasów:

```python
AMINO_ACIDS = "ACDEFGHIKLMNPQRSTVWY"
```

Uwzględnij wyrazy mające co najmniej 5 liter.

Zapisz znalezione wyrazy w kolejności alfabetycznej do pliku `protein_words.txt`, po jednym w wierszu. Wyświetl ich liczbę oraz najdłuższy znaleziony wyraz. Jeżeli kilka wyrazów ma taką samą maksymalną długość, wyświetl je wszystkie.


## Zad. 4
Napisz program `count_lines.py`, który poprosi użytkownika o nazwę pliku i wyświetli liczbę jego niepustych wierszy.

Jeżeli plik nie istnieje, program powinien wyświetlić komunikat `File not found. Try again.` i ponownie poprosić o nazwę. Program kończy działanie po poprawnym odczytaniu pliku i wyświetleniu wyniku.

Wiersze zawierające wyłącznie białe znaki traktuj jako puste.