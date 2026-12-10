## Zad. 1
Utwórz funkcję `complement`, która jako argument przyjmuje sekwencję DNA i zwraca sekwencję komplementarną. Jeżeli nukleotyd jest inny niż `ATGC`, przyjmij, że komplementary nukleotyd to `N`.

Input:

```python
cdna = complement("ACTG")
print(cdna)
```

Output:

```
TGAC
```

## Zad. 2
Utwórz funkcję `reverse_complement`, która jako argument przyjmuje sekwencję DNA i zwraca sekwencję odwrotnie komplementarną. Funkcja `reverse_complement` powinna w swoich instrukcjach wykorzystać funkcję `complement`.

Input:

```python
rcdna = reverse_complement("ACTG")
print(rcdna)
```

Output:

```
CAGT
```

## Zad. 3
Wykorzystując funkcję `reverse_complement` wygeneruj sekwencje odwrotnie komplementarne do sekwencji z poniższej listy. Zapisz wyniki w nowej liście.

Input:

```python
dna_lst = ["CTGACT", "GCATAGT", "TAGATTAT", "CGATGTTTA"]
```

Output:

```python
rcdna_lst = ["AGTCAG", "ACTATGC", "ATAATCTA", "TAAACATCG"]
```

## Zad. 4
Utwórz funkcję `hamming_distance`, która przyjmuje jako argumenty dwie sekwencje równej długości i oblicza między nimi *dystans Hamminga* - liczba miejsc (pozycji), na których dwie sekwencje się różnią. Załóż, że obie sekwencje mają taką samą długość.

Input:

```python
seq1 = "GAGCCTACTAACGGGAT"
seq2 = "CATCGTAATGACGGCCT"
distance = hamming_distance(seq1, seq2)
print(distance)
```

Output:

```
7
```


## Zad. 5
Zapoznaj się poniższym kodem. Następnie utwórz funkcję `lotto`, która nie przyjmuje argumentów i zwraca zbiór sześciu różnych liczb całkowitych wylosowanych z zakresu od 1 do 49 włącznie.

```python
import random

number = random.randint(1, 49)
print(number)

number = random.randint(1, 49)
print(number)
```

Output:

```python
winning_numbers = lotto()
print(winning_numbers)
# {32, 34, 5, 10, 11, 16}
```


## Zad. 6
Wytypuj własny zestaw sześciu liczb. Następnie wywołaj funkcję `lotto` milion razy i sprawdź, czy, w którymś losowaniu trafiłeś(aś) "szóstkę".


## Zad. 7 (dla chętnych)
Zmodyfikuj kod, aby prowadził losowanie dużego lotka do momentu, aż wytypowane zostaną Twoje szczęśliwe liczby. Program powinien wyświetlić numer losowania.


## Zad. 8 (dla chętnych)
Niektóre enzymy restrykcyjne rozpoznają palindromowe sekwencje DNA. Palindrom DNA to sekwencja identyczna ze swoją sekwencją odwrotnie komplementarną. Przykładową sekwencją palindromową jest `GATATC`, ponieważ jej sekwencja odwrotnie komplementarna to `GATATC`.

![palindrome](../images/palindrome.jpg)

Utwórz funkcję `restriction_sites`, która przyjmuje dwa argumenty - sekwencję DNA i długość palindromowej sekwencji, następnie w zadanej sekwencji zidentyfikuje pozycje początku i końca wszystkich palindromowych sekwencji o podanej długości. 

> Wskazówka: Niech funkcja `restriction_sites` skorzysta z już istniejącej funkcji `reverse_complement`.

Input:

```python
restriction_sites("TCAATGCATGCGGGTCTATATGCAT", size=4)
```

Output:

```python
[
  [5, 8, "TGCA"],
  [7, 10, "CATG"],
  [17, 20, "TATA"],
  [18, 21, "ATAT"],
  [21, 24, "TGCA"]
]
```