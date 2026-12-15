**Polski** · [English](README.en.md)

---

# Matura z informatyki, poziom rozszerzony - systemy liczbowe: konwersje między systemami 2, 8, 10 i 16

> ### 🎬 Wideo z omówieniem
> Pełne omówienie tego zagadnienia krok po kroku znajdziesz na moim kanale YouTube:
> **[Link do filmu na YouTube](https://youtu.be/422pzeshu3I)**
>
> Na filmie pokazuję zamianę liczb z systemu dziesiętnego na dwójkowy, ósemkowy, szesnastkowy i trójkowy. Potem zamieniam liczby na system dziesiętny sumą iloczynów i schematem Hornera. Na końcu robię szybkie konwersje między systemami 2, 8 i 16 przez grupowanie bitów. Pokazuję też aplikację HTML, w której możesz ćwiczyć te konwersje.

---

## Opis

Materiał teoretyczny do matury z informatyki na poziomie rozszerzonym. Systemy liczbowe to ważne zagadnienie, które często pojawia się w arkuszach maturalnych.

Repozytorium zawiera notatki z obliczeniami z nagrania oraz interaktywną aplikację HTML do ćwiczenia konwersji. W aplikacji rozpisujesz kolejne kroki w polach tabeli, a strona sprawdza każde pole osobno.

Omówione metody:

- dzielenie z resztą, czyli zamiana z systemu dziesiętnego na system o innej podstawie
- suma iloczynów cyfr i wag pozycji, czyli zamiana na system dziesiętny
- schemat Hornera, czyli zamiana na system dziesiętny bez liczenia potęg
- grupowanie bitów, czyli szybkie przejścia między systemami dwójkowym, ósemkowym i szesnastkowym

Dzielenie z resztą działa tak samo dla innych podstaw, np. dla systemu trójkowego albo piątkowego. O takie systemy też zdarza się pytać na maturze.

## Wymagania

- Aktualna przeglądarka internetowa z włączonym JavaScriptem
- Brak instalacji i zewnętrznych bibliotek. Kod JavaScript i style CSS są zapisane bezpośrednio w pliku HTML
- Połączenie z internetem jest potrzebne tylko do wczytania fontów z Google Fonts. Bez niego strona używa fontów systemowych
- Do przeglądania notatek wystarczy dowolny edytor tekstu. Najlepiej z czcionką o stałej szerokości, bo obliczenia są wyrównane w kolumnach

## Uruchomienie

Sklonuj repozytorium i przejdź do jego katalogu:

```bash
git clone https://github.com/kmprograms/matura-systemy-liczbowe "systemy liczbowe"
cd "systemy liczbowe"
```

Otwórz plik `systemy-liczbowe-konwersje.html` w przeglądarce, np. dwukrotnym kliknięciem albo przeciągając go do okna przeglądarki. Strona działa bezpośrednio z dysku, bez serwera.

Plik `notatki.txt` otworzysz w dowolnym edytorze tekstu.

## Struktura projektu

| Plik | Opis |
| --- | --- |
| `notatki.txt` | Notatki z nagrania: konwersje krok po kroku dla liczb 44, 2026, 10100 i FF3, wagi pozycji na przykładzie liczby 123 oraz tabela grup bitów dla wartości od 0 do 15 |
| `systemy-liczbowe-konwersje.html` | Interaktywny trener konwersji między systemami 2, 8, 10 i 16 z opisem metod, przykładami i tabelami pomocniczymi |

## Zagadnienia i sposób rozwiązania

W notatkach `r.` oznacza resztę z dzielenia, a `dec`, `bin`, `oct` i `hex` to skróty systemów dziesiętnego, dwójkowego, ósemkowego i szesnastkowego.

### System pozycyjny

W systemie o podstawie `p` liczbę zapisujemy cyframi od 0 do `p - 1`. W systemie dwójkowym są to tylko 0 i 1, w ósemkowym cyfry od 0 do 7, a w dziesiętnym od 0 do 9. W systemie szesnastkowym brakuje cyfr dla wartości od 10 do 15, dlatego zapisujemy je literami: A = 10, B = 11, C = 12, D = 13, E = 14, F = 15.

Każda cyfra ma wagę zależną od pozycji. Pozycje liczymy od prawej strony, zaczynając od zera. Pozycja `k` ma wagę `p` do potęgi `k`. Ten sam mechanizm znasz z systemu dziesiętnego:

```
W systemie dziesiętnym masz liczbę np. 123.

  100        10         1
10 ^ 2    10 ^ 1    10 ^ 0
   1         2          3

1 * 100 + 2 * 10 + 3 * 1 = 100 + 20 + 3 = 123
```

### Z systemu dziesiętnego na inny: dzielenie z resztą

1. Dzielisz liczbę przez podstawę systemu docelowego. Zapisujesz część całkowitą wyniku i resztę.
2. Część całkowitą z poprzedniego wiersza znowu dzielisz przez tę samą podstawę.
3. Kończysz, gdy część całkowita wynosi 0.
4. Wynik to reszty czytane od dołu do góry.

Reszta jest zawsze mniejsza od podstawy, więc każda reszta to jedna cyfra wyniku. W systemie szesnastkowym reszty od 10 do 15 zapisujesz literami od A do F.

```
dec -> bin

44 : 2 = 22 r. 0
22 : 2 = 11 r. 0
11 : 2 =  5 r. 1
 5 : 2 =  2 r. 1
 2 : 2 =  1 r. 0
 1 : 2 =  0 r. 1

44 -> 101100
```

```
dec -> oct

44 : 8 = 5 r. 4
 5 : 8 = 0 r. 5

44 -> 54
```

```
dec -> hex

2026 : 16 = 126 r. 10, czyli A
 126 : 16 =   7 r. 14, czyli E
   7 : 16 =   0 r.  7

2026 -> 7EA
```

Ta sama metoda działa dla systemu trójkowego:

```
dec -> trójkowy

44 : 3 = 14 r. 2
14 : 3 =  4 r. 2
 4 : 3 =  1 r. 1
 1 : 3 =  0 r. 1

44 -> 1122
```

### Z innego systemu na dziesiętny: suma iloczynów

Każdej cyfrze przypisujesz wagę jej pozycji, czyli kolejną potęgę podstawy systemu. Potem mnożysz każdą cyfrę przez jej wagę i sumujesz iloczyny. Iloczyny z zerem możesz pominąć. Cyfry szesnastkowe od A do F przed mnożeniem zamieniasz na wartości od 10 do 15.

```
bin -> dec

101100

32  16   8   4   2   1
 1   0   1   1   0   0

1 * 32 + 0 * 16 + 1 * 8 + 1 * 4 + 0 * 2 + 0 * 1
32 + 8 + 4 = 44
```

```
oct -> dec

54

8   1
5   4

5 * 8 + 4 * 1 = 40 + 4 = 44
```

```
hex -> dec

7EA

256   16   1
  7    E   A

7 * 256 + 14 * 16 + 10 * 1 = 1792 + 224 + 10 = 2026
```

### Z innego systemu na dziesiętny: schemat Hornera

Schemat Hornera daje ten sam wynik co suma iloczynów, ale nie wymaga pamiętania kolejnych potęg. Zaczynasz od wyniku 0. Dla każdej cyfry, idąc od lewej, mnożysz dotychczasowy wynik przez podstawę systemu i dodajesz tę cyfrę. Ostatni wynik to liczba w systemie dziesiętnym.

```
101100

1   0 * 2 + 1 = 1
0   1 * 2 + 0 = 2
1   2 * 2 + 1 = 5
1   5 * 2 + 1 = 11
0  11 * 2 + 0 = 22
0  22 * 2 + 0 = 44
```

```
7EA

7    0 * 16 + 7  =    7
E    7 * 16 + 14 =  126
A  126 * 16 + 10 = 2026
```

Wyniki pośrednie dla 101100 to 1, 2, 5, 11, 22 i 44. To te same liczby, które w dzieleniu z resztą są kolejnymi dzielnymi, tylko w odwrotnej kolejności.

Na maturze warto znać obie metody, sumę iloczynów i schemat Hornera. W zależności od sytuacji wybierasz tę, która jest dla ciebie wygodniejsza i szybsza.

### Między systemami 2, 8 i 16: grupowanie bitów

Osiem to 2 do potęgi trzeciej, dlatego jedna cyfra ósemkowa odpowiada dokładnie 3 bitom. Szesnaście to 2 do potęgi czwartej, więc jedna cyfra szesnastkowa to dokładnie 4 bity. Wystarczy zapamiętać grupy bitów dla wartości od 0 do 15 albo umieć je szybko wyliczyć sumą iloczynów.

```
        3 bity      Cyfra ósemkowa      4 bity      Cyfra szesnastkowa
 0         000                   0        0000      0
 1         001                   1        0001      1
 2         010                   2        0010      2
 3         011                   3        0011      3
 4         100                   4        0100      4
 5         101                   5        0101      5
 6         110                   6        0110      6
 7         111                   7        0111      7
 8           -                   -        1000      8
 9           -                   -        1001      9
10           -                   -        1010      A
11           -                   -        1011      B
12           -                   -        1100      C
13           -                   -        1101      D
14           -                   -        1110      E
15           -                   -        1111      F
```

Z systemu dwójkowego na ósemkowy albo szesnastkowy dzielisz bity na grupy po 3 albo po 4, licząc od prawej strony. Jeżeli w pierwszej grupie z lewej brakuje bitów, uzupełniasz ją zerami z lewej. Zera dopisane z lewej nie zmieniają wartości liczby. Każdą grupę zamieniasz na jedną cyfrę.

```
bin -> 101100
       101 100
         5   4
oct -> 54


bin -> 10100
       010 100
         2   4
oct -> 24
```

```
bin -> 101100
       0010 1100
          2    C
hex -> 2C
```

Z systemu ósemkowego albo szesnastkowego na dwójkowy zamieniasz każdą cyfrę osobno na 3 albo 4 bity, razem z zerami wiodącymi. Potem łączysz grupy w jedną liczbę.

```
hex -> FF3
          F    F    3
       1111  1111  0011
bin -> 111111110011
```

Między systemami ósemkowym i szesnastkowym przechodzisz przez system dwójkowy. Najpierw zamieniasz cyfry ósemkowe na bity, a potem dzielisz bity na grupy po 4.

## Aplikacja do ćwiczeń

Plik `systemy-liczbowe-konwersje.html` składa się z dwóch części. Na górze są ćwiczenia, a pod nimi krótka teoria z przykładami.

W części z ćwiczeniami:

- wybierasz system źródłowy i docelowy spośród systemów 2, 8, 10 i 16
- wybierasz metodę. Z systemu 10 liczysz dzieleniem z resztą. Na system 10 liczysz sumą iloczynów albo schematem Hornera. Między systemami 2, 8 i 16 korzystasz z grupowania bitów albo przechodzisz przez system 10
- losujesz liczbę z jednego z trzech zakresów: od 16 do 255, od 256 do 4095 albo od 4096 do 65535 (wartości w systemie 10)
- możesz też wpisać własną liczbę w systemie źródłowym, od 1 do 1048575, czyli do FFFFF w systemie 16
- wpisujesz wyniki w pola i klikasz "Sprawdź". Poprawne pola dostają znak ✓, a błędne znak ✗
- przycisk "Pokaż rozwiązanie" wypełnia wszystkie pola, a "Wyczyść" pozwala zacząć od nowa
- klawisz Enter przenosi do następnego pola, a w ostatnim polu uruchamia sprawdzenie

Konwersje złożone są podzielone na etapy. Przejście z systemu 8 na 16 przez grupowanie bitów to najpierw zamiana cyfr ósemkowych na bity, a potem grupowanie bitów po 4. Przejście przez system 10 to suma iloczynów albo schemat Hornera, a potem dzielenie z resztą. Kolejny etap pojawia się po poprawnym wykonaniu poprzedniego albo po kliknięciu "Pokaż rozwiązanie".

Pod ćwiczeniami znajdziesz opis każdej metody z gotowymi przykładami dla liczb 44 i 2026. Są tam też tabela cyfr od 0 do 15 w czterech systemach oraz tabela potęg liczb 2, 8 i 16, czyli wag kolejnych pozycji.

Na nagraniu zamieniam w aplikacji liczbę 141 na system dwójkowy dzieleniem przez 2 i otrzymuję 10001101.

## Wyniki

Konwersje omówione na nagraniu i zapisane w notatkach:

| Liczba | Z systemu | Na system | Wynik | Metoda |
| --- | --- | --- | --- | --- |
| 44 | 10 | 2 | 101100 | dzielenie z resztą |
| 44 | 10 | 8 | 54 | dzielenie z resztą |
| 2026 | 10 | 16 | 7EA | dzielenie z resztą |
| 44 | 10 | 3 | 1122 | dzielenie z resztą |
| 101100 | 2 | 10 | 44 | suma iloczynów, schemat Hornera |
| 54 | 8 | 10 | 44 | suma iloczynów |
| 7EA | 16 | 10 | 2026 | suma iloczynów, schemat Hornera |
| 101100 | 2 | 8 | 54 | grupowanie bitów |
| 10100 | 2 | 8 | 24 | grupowanie bitów |
| 101100 | 2 | 16 | 2C | grupowanie bitów |
| FF3 | 16 | 2 | 111111110011 | grupowanie bitów |
| 141 | 10 | 2 | 10001101 | dzielenie z resztą (w aplikacji) |

Wyniki konwersji w obie strony się zgadzają. Liczba 44 zamieniona na system dwójkowy daje 101100, a 101100 zamienione z powrotem na system dziesiętny daje 44.

## Uwagi implementacyjne

Aplikacja to jeden plik HTML. Style i JavaScript są zapisane w środku, więc plik możesz pobrać osobno i otworzyć bez instalacji.

Każde pole jest sprawdzane osobno. W dzieleniu z resztą dzielna w kolejnym wierszu to iloraz wpisany wiersz wyżej. Nowe wiersze pojawiają się, dopóki wpisany iloraz jest większy od zera. W schemacie Hornera obliczenie w danym wierszu korzysta z wyniku wpisanego wiersz wyżej. Dzięki temu jeden błąd nie powoduje oznaczenia wszystkich kolejnych pól jako błędnych.

Przy sprawdzaniu wielkość liter i spacje nie mają znaczenia, a zera wiodące w wyniku są akceptowane.

W zadaniach z systemem 16 dochodzą dodatkowe pola. W dzieleniu z resztą jest kolumna "Cyfra", w której zapisujesz resztę jako cyfrę szesnastkową. W sumie iloczynów jest wiersz "Wartość cyfry", w którym wpisujesz wartość litery, np. 10 dla A.

Przy grupowaniu bitów zera dopisane z lewej do pierwszej grupy są wyróżnione szarym kolorem.

Strona dopasowuje kolory do jasnego albo ciemnego motywu ustawionego w systemie.

Aplikacja obsługuje systemy 2, 8, 10 i 16. Konwersje na inne systemy, np. trójkowy, wykonujesz tą samą metodą dzielenia z resztą, tak jak w notatkach.

Implementację tych konwersji w językach Python i C++ omawiam w kolejnym nagraniu.