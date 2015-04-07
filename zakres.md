# Zakres materiału

## Środowisko

### Linia komend

  - struktura katalogów ([[1|http://pl.wikibooks.org/wiki/Linux/System_plików/Drzewo_katalogów]])
  - [[podstawowe komendy|http://www.gabo.hi.pl/linux/polecenia.htm]], poruszanie się po drzewie katalogów
  - edytor tekstu
  - przekierowanie strumieni we/wy

### GIT

  - klonowanie i aktualizacja repozytorium
  - add i commit
  - checkout
  - rm, mv

### Kod źródłowy

  - [[styl|https://www.kernel.org/doc/Documentation/CodingStyle]]
  - komentarze, doxygen

## Podstawy programowania

### Zmienne

  - typy proste, rzutowanie (konwersja)
  - deklaracja zmiennej i stałej, inicjalizacja
  - podstawienia
  - przesłanianie
  - typ int: zakres (short, long, long long), przepełnienie ([[1|https://www.ima.umn.edu/~arnold/disasters/ariane.html]]) znak, konwersja, układ szesnastkowy i dwójkowy
  - typ char: stałe, kody ASCII, arytmetyka na znakach
  - typ float: dokładność, double, cecha i mantysa, błędy zaokrągleń ([[1|http://stackoverflow.com/questions/3730019/why-not-use-double-or-float-to-represent-currency]],
[[2|https://www.ima.umn.edu/~arnold/disasters/patriot.html]])
  - wyrażenia, operatory +, -, *, /

### Bity

  - układ dwójkowy, przepełnienie i reprezentacja liczb ujemnych 
    ([[binary arithmetic|http://www.allaboutcircuits.com/vol_4/chpt_2/1.html]])
  - operatory 
   [[~|http://mikrokontrolery.blogspot.com/2011/02/kurs-jezyka-c-operator-bitowy-not.html]],
   [[&#124;|http://mikrokontrolery.blogspot.com/2011/02/kurs-jezyka-c-operator-bitowy-or.html]], 
   [[&|http://mikrokontrolery.blogspot.com/2011/02/kurs-jezyka-c-operator-bitowy-and.html]], 
   [[^|http://mikrokontrolery.blogspot.com/2011/02/kurs-jezyka-c-operator-bitowy-xor.html]], 
   [[&lt;&lt;|http://mikrokontrolery.blogspot.com/2011/02/kurs-jezyka-c-przesun-bity-lewo.html]], 
   [[>>|http://mikrokontrolery.blogspot.com/2011/02/kurs-jezyka-c-przesun-bity-prawo.html]]
   (uwaga: osobny odnośnik dla każdego operatora). 
   Inne źródło: [[wikibooks|http://pl.wikibooks.org/wiki/C/Operatory#Operacje_bitowe]]
  - zapis liczb w różnych systemach pozycyjnych (podstawy 2, 8, 10, 16) w C
  - algorytmy konwersji pomiędzy systemami
  - [[operacje na bitach|https://graphics.stanford.edu/~seander/bithacks.html]]
    (w szczególności [[popcount|https://chessprogramming.wikispaces.com/Population+Count]])

### IO

  - strumienie wejścia i wyjścia
  - formatowanie strumienia wyjściowego
  - zapis / odczyt z pliku

### Instrukcja warunkowa

  - typ bool: operatory !, &&, ||
  - operatory ==, !=, >, <, <=, >=

### Pętle

  - pętla while, dozór
  - pętla for
  - pętla do .. until
  - automat skończony

### Tablice

  - deklaracja
  - inicjalizacja
  - tablice dwuwymiarowe

### Wskaźniki

  - adres, referencja i dereferencja
  - malloc/free
  - new/delete
  - arytmetyka na wskaźnikach, sizeof

### Funkcje

  - deklaracja i definicja
  - lista argumentów, wartości domyślne
  - wartość zwracana
  - zmienne lokalne, stos, sterta
  - rekurencja, rekurencja vs iteracja

### Typy złożone

  - typy wyliczeniowe
  - struktury; deklaracja, metody i operatory
  - unie

### Klasy

  - paradygmat programowania obiektowego
  - konstruktor i destruktor
  - dziedziczenie, metody wirtualne i abstrakcyjne

### Biblioteka standardowa C++

#### Napisy

  - klasa string i jej metody
  - char[]

#### Vector

  - vector

### Kompilacja

  - Makefile
  - cmake
  - podział programu, pliki nagłówkowe

### Programowanie obiektowe

  - klasy, konstruktory i destruktory
  - dziedziczenie, polimorfizm
  - przeciążanie operatorów

### Technikalia C/C++

  - trigrafy
  - makra preprocesora
  - szablony

## Algorytmika

### Złożoność obliczeniowa

  - operacja dominująca
  - log n, n, n log n, n^2, n^k, 2^n ([[ściągawka|http://bigocheatsheet.com]])

### Wyszukiwanie binarne

>>Although the basic idea of binary search is comparatively straightforward, the details can be 
>>surprisingly tricky… — Donald Knuth
>
>When Jon Bentley assigned it as a problem in a course for professional programmers, he found that an
>astounding ninety percent failed to code a binary search correctly after several hours of working on it,
>and another study shows that accurate code for it is only found in five out of twenty textbooks.
>Furthermore, Bentley's own implementation of binary search, published in his 1986 book Programming
>Pearls, contains an error that remained undetected for over twenty years. ([[za wikipedią|http://en.wikipedia.org/wiki/Binary_search_algorithm#Implementation_issues]])

  - algorytm i jego złożoność
  - wyszukiwanie interpolacyjne
  - C: bsearch, STL: binary_search, lower_bound, upper_bound