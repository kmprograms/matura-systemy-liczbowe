[Polski](README.md) · **English**

---

# Matura exam in computer science, extended level - number systems: conversions between bases 2, 8, 10 and 16

> ### 🎬 Video walkthrough
> You can find a full step-by-step explanation of this topic on my YouTube channel:
> **[Watch the video on YouTube](https://youtu.be/422pzeshu3I)**
>
> In the video I convert numbers from the decimal system to binary, octal, hexadecimal and ternary. Then I convert numbers to decimal using the sum of products and Horner's method. Finally, I do quick conversions between bases 2, 8 and 16 by grouping bits. I also show an HTML app where you can practise these conversions.

---

## Description

Theory material for the Polish matura exam in computer science at the extended level. Number systems are an important topic that often appears in matura exam papers.

The repository contains notes with the calculations from the video and an interactive HTML app for practising conversions. In the app you write out each step in table fields, and the page checks every field separately.

Methods covered:

- division with remainder, i.e. converting from decimal to a system with a different base
- sum of products of digits and position weights, i.e. converting to decimal
- Horner's method, i.e. converting to decimal without calculating powers
- grouping bits, i.e. quick conversions between binary, octal and hexadecimal

Division with remainder works the same way for other bases, for example ternary or base 5. Such systems also sometimes come up in the matura exam.

## Requirements

- An up-to-date web browser with JavaScript enabled
- No installation and no external libraries. The JavaScript code and CSS styles are written directly in the HTML file
- An internet connection is needed only to load fonts from Google Fonts. Without it, the page uses system fonts
- Any text editor is enough to view the notes. A monospaced font works best, because the calculations are aligned in columns

## Getting started

Clone the repository and go to its directory:

```bash
git clone https://github.com/kmprograms/matura-systemy-liczbowe "systemy liczbowe"
cd "systemy liczbowe"
```

Open the `systemy-liczbowe-konwersje.html` file in your browser, for example by double-clicking it or dragging it into a browser window. The page runs directly from disk, without a server.

You can open the `notatki.txt` file in any text editor.

## Project structure

| File | Description |
| --- | --- |
| `notatki.txt` | Notes from the video: step-by-step conversions for the numbers 44, 2026, 10100 and FF3, position weights shown on the number 123, and a table of bit groups for values from 0 to 15 |
| `systemy-liczbowe-konwersje.html` | Interactive trainer for conversions between bases 2, 8, 10 and 16, with method descriptions, examples and reference tables |

## Topics and solution methods

The notes are written in Polish. `r.` stands for "reszta", the remainder of the division, and `dec`, `bin`, `oct` and `hex` are short names for the decimal, binary, octal and hexadecimal systems. The word "czyli" means "that is", and "trójkowy" means "ternary".

### Positional system

In a system with base `p`, a number is written with digits from 0 to `p - 1`. In binary these are only 0 and 1, in octal the digits from 0 to 7, and in decimal from 0 to 9. Hexadecimal has no digits for the values from 10 to 15, so we write them as letters: A = 10, B = 11, C = 12, D = 13, E = 14, F = 15.

Each digit has a weight that depends on its position. Positions are counted from the right, starting at zero. Position `k` has the weight `p` to the power of `k`. You already know this mechanism from the decimal system:

```
W systemie dziesiętnym masz liczbę np. 123.

  100        10         1
10 ^ 2    10 ^ 1    10 ^ 0
   1         2          3

1 * 100 + 2 * 10 + 3 * 1 = 100 + 20 + 3 = 123
```

### From decimal to another system: division with remainder

1. Divide the number by the base of the target system. Write down the integer part of the result and the remainder.
2. Divide the integer part from the previous row by the same base again.
3. Stop when the integer part is 0.
4. The result is the remainders read from bottom to top.

The remainder is always smaller than the base, so each remainder is one digit of the result. In hexadecimal, remainders from 10 to 15 are written as the letters A to F.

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

The same method works for the ternary system:

```
dec -> trójkowy

44 : 3 = 14 r. 2
14 : 3 =  4 r. 2
 4 : 3 =  1 r. 1
 1 : 3 =  0 r. 1

44 -> 1122
```

### From another system to decimal: sum of products

Assign each digit the weight of its position, i.e. the next power of the system's base. Then multiply each digit by its weight and add up the products. You can skip the products with zero. Before multiplying, convert the hexadecimal digits A to F into the values 10 to 15.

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

### From another system to decimal: Horner's method

Horner's method gives the same result as the sum of products, but you do not need to remember the successive powers. Start with a result of 0. For each digit, going from the left, multiply the current result by the base of the system and add that digit. The last result is the number in decimal.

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

The intermediate results for 101100 are 1, 2, 5, 11, 22 and 44. These are the same numbers that appear as successive dividends in division with remainder, only in reverse order.

For the matura exam it is worth knowing both methods, the sum of products and Horner's method. Depending on the situation, you choose the one that is more convenient and faster for you.

### Between bases 2, 8 and 16: grouping bits

Eight is 2 to the power of three, so one octal digit corresponds to exactly 3 bits. Sixteen is 2 to the power of four, so one hexadecimal digit is exactly 4 bits. It is enough to memorise the bit groups for the values from 0 to 15 or to be able to work them out quickly with the sum of products.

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

To convert from binary to octal or hexadecimal, split the bits into groups of 3 or 4, counting from the right. If the leftmost group is missing bits, pad it with zeros on the left. Zeros added on the left do not change the value of the number. Convert each group into one digit.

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

To convert from octal or hexadecimal to binary, convert each digit separately into 3 or 4 bits, including leading zeros. Then join the groups into one number.

```
hex -> FF3
          F    F    3
       1111  1111  0011
bin -> 111111110011
```

To convert between octal and hexadecimal, go through binary. First convert the octal digits into bits, then split the bits into groups of 4.

## Practice app

The `systemy-liczbowe-konwersje.html` file has two parts. The exercises are at the top, and a short theory section with examples is below them.

In the exercise part:

- you choose the source and target system from bases 2, 8, 10 and 16
- you choose the method. From base 10 you use division with remainder. To base 10 you use the sum of products or Horner's method. Between bases 2, 8 and 16 you use bit grouping or go through base 10
- you draw a random number from one of three ranges: 16 to 255, 256 to 4095 or 4096 to 65535 (values in base 10)
- you can also enter your own number in the source system, from 1 to 1048575, i.e. up to FFFFF in base 16
- you type the results into the fields and click "Sprawdź" (Check). Correct fields get a ✓ mark, and incorrect ones get a ✗ mark
- the "Pokaż rozwiązanie" (Show solution) button fills in all fields, and "Wyczyść" (Clear) lets you start over
- the Enter key moves to the next field, and in the last field it runs the check

Multi-step conversions are split into stages. Converting from base 8 to 16 by grouping bits means first converting the octal digits into bits and then grouping the bits by 4. Going through base 10 means the sum of products or Horner's method, followed by division with remainder. The next stage appears after the previous one is completed correctly or after clicking "Pokaż rozwiązanie" (Show solution).

Below the exercises you will find a description of each method with ready-made examples for the numbers 44 and 2026. There is also a table of digits from 0 to 15 in four systems and a table of powers of 2, 8 and 16, i.e. the weights of successive positions.

In the video I use the app to convert the number 141 to binary by dividing by 2 and get 10001101.

## Results

Conversions covered in the video and written down in the notes:

| Number | From base | To base | Result | Method |
| --- | --- | --- | --- | --- |
| 44 | 10 | 2 | 101100 | division with remainder |
| 44 | 10 | 8 | 54 | division with remainder |
| 2026 | 10 | 16 | 7EA | division with remainder |
| 44 | 10 | 3 | 1122 | division with remainder |
| 101100 | 2 | 10 | 44 | sum of products, Horner's method |
| 54 | 8 | 10 | 44 | sum of products |
| 7EA | 16 | 10 | 2026 | sum of products, Horner's method |
| 101100 | 2 | 8 | 54 | grouping bits |
| 10100 | 2 | 8 | 24 | grouping bits |
| 101100 | 2 | 16 | 2C | grouping bits |
| FF3 | 16 | 2 | 111111110011 | grouping bits |
| 141 | 10 | 2 | 10001101 | division with remainder (in the app) |

The conversions agree in both directions. The number 44 converted to binary gives 101100, and 101100 converted back to decimal gives 44.

## Implementation notes

The app is a single HTML file. The styles and JavaScript are written inside it, so you can download the file on its own and open it without installing anything.

Every field is checked separately. In division with remainder, the dividend in the next row is the quotient entered one row above. New rows appear as long as the entered quotient is greater than zero. In Horner's method, the calculation in a given row uses the result entered one row above. As a result, a single mistake does not cause all the following fields to be marked as incorrect.

When checking, letter case and spaces do not matter, and leading zeros in the result are accepted.

Tasks with base 16 have extra fields. Division with remainder has a "Cyfra" (Digit) column where you write the remainder as a hexadecimal digit. The sum of products has a "Wartość cyfry" (Digit value) row where you enter the value of the letter, for example 10 for A.

When grouping bits, the zeros added on the left of the first group are shown in grey.

The page adjusts its colours to the light or dark theme set in the operating system.

The app supports bases 2, 8, 10 and 16. Conversions to other systems, for example ternary, are done with the same division with remainder method, as shown in the notes.

I cover the implementation of these conversions in Python and C++ in the next video.