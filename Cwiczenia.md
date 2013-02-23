## Podstawy C++

### Wyrażenia

#### Operacje na bitach

Oblicz wartości wyrażeń:

1. ~0b101110 = 0b…….……. = …………… (dziesiętnie) = 0x……………….

2. 0b101110 & 0b00001111 = …………………..

3. 0b101110 | 0b00001111 = ……………………

4. 
  53 >> 1 = ……………………..

  53 >> 2 = ……………………..

  53 << 1 = ……………………..

  53 << 3 = ……………………..

  53 >> 6 = ……………………..

5. Niech n będzie typu char. Kiedy n >> 7 jest równe 1? Kiedy jest równe 0? Czy może przyjąć inne wartości?

6. Zastanów się, co robi z bitami w bajcie odjęcie od niego jedynki. Zacznij od analizy przykładów:

0b1011000 – 1 = ……………….……,    0b0b101100 – 1 = ……………………..

Czy w układzie binarnym działa odejmowanie pisemne? Jak?

7. Niech 

     a = 0b00111100. Oblicz a | (a >> 1) = 0b……………………….

     b = 0b01000010. Oblicz b | (b >> 1) = 0b……………………….

     c = 0b01000000. Oblicz c | (c >> 1) = 0b……………………….

     d = 0b00111100. Oblicz d | (d >> 1) = 0b……………………….

     e = 0b00000010. Oblicz e | (e >> 1) = 0b……………………….

     f = 0b01000010. Oblicz f | (f >> 1) = 0b……………………….

     g = 0b00111100. Oblicz g | (g >> 1) = 0b……………………….


### Zmienne

### Instrukcje warunkowe

1. Wczytaj temperaturę powietrza i napisz, czy na dworze jest mróz.

2. Spytaj użytkownika o wiek i wypisz, czy jest pełnoletni.

3. Wczytaj dwie liczby i wypisz najpierw mniejszą, a potem większą z nich.

4. Adaś, Bartek, i Cezary zastanawiają się, czy w sumie mają więcej niż 21 lat, czy mniej. Pomóż im odpowiedzieć na to pytanie.

5. Bajtuś bawi się trzema patyczkami w ten sposób, że chce ułożyć z nich

  a) trójkąt,

  b) trójkąt równoboczny,

  c) trójkąt równoramienny,

  d) trójkąt prostokątny.

  Sprawdź, czy mu się to uda. Wczytaj trzy liczby, odpowiadające długościom patyczków, i wypisz, czy można zbudować z nich a) trójkąt, b) trójkąt równoboczny, c) trójkąt równoramienny, d) trójkąt prostokątny.

6. Zbadaj, jaka jest ostatnia cyfra liczby 3^N. (Liczbę N - wczytujemy ze standardowego wejścia.)

7. Wczytaj liczbę i wypisz, czy jest podzielna przez 7 czy nie.

8. Bajtuś z tatą wybrali się na całodniową wyprawę górskim szlakiem. O godzinie 12 wysłali sms-a do mamy, na jakiej wysokości nad poziomem morza się znajdują. Podobnie zrobili o godzinie 18. Napisz, czy wieczorem weszli pod górkę, czy zeszli w dół w stosunku do wysokości z południa.

9. Bajtuś stara się zdrowo odżywiać i je posiłki o regularnych porach dnia: śniadanie o 6 rano, obiad w południe i kolację o 18. Wczytaj godzinę (0, 1, 2, ..., 22, 23) i napisz, czy Bajtuś wtedy je, czy nie.

10. Rodzeństwo Bajtuś i Bajtotka mają dyżur wynoszenia śmieci. Bajtuś - jako starszy brat - wynosi śmieci we wszystkie nieparzyste dni miesiąca, a Bajtotka - w parzyste. Wczytaj dzień miesiąca i napisz, które z dzieci tego dnia ma dyżur wynoszenia śmieci.

### Pętle

### Napisy

### Tablice

#### Inicjalizacja

Na podstawie http://zso6.awardspace.com/tablice.doc

Napisz program wypełniający tablicę n liczb t[0] ... t[n-1] wartościami:

a) od 0 do n-1

b) od 7 do n+6

c) ciągiem 4, 8, 12, 16, ...

d) ciągiem 1, 2, 4, 8, 16, ...

e) 4,5,6,....,n+3

#### Kostki

Wczytaj ciąg wyników rzutu kostką z klawiatury. Ciąg zakończony jest liczbą 0. Wypisz na ekranie ile razy wypadło jedno oczko, ile razy dwa oczka itd.

Zmodyfikuj program tak, by wyświetlił wykres słupkowy obrazujący ile razy wypadł każdy z wyników.

a) Wyświetl słupki poziomo.

b*) Wyświetl słupki pionowo.

#### Na wspak

Napisz program, który odczytuje 20 liczb a następnie wyświetla je w odwrotnej kolejności.

```
1 7 5 4 3 2 1 5 6 8 9 1 2 1 7 8 5 3 2 2

2 2 3 5 8 7 1 2 1 9 8 6 5 1 2 3 4 5 7 1
```

#### Parzyste przodem

Napisz program, który odczytuje 20 liczb, po czym wyświetla je w zmienionej kolejności: najpierw parzyste, potem nieparzyste.

```
1 7 5 4 3 2 1 5 6 8 9 1 2 1 7 8 5 3 2 2

4 2 6 8 2 8 2 2 1 7 5 3 1 5 9 1 1 7 5 3
```

#### Pancake Glutton

Napisz program, który pyta użytkownika o liczbę naleśników zjedzonych przez każdą z dziesięciu osób a następnie wyświetla, kto zjadł najwięcej. Jeżeli tych osób jest kilka, wyświetlane są numery wszystkich z nich.

```
Ile zjadła osoba nr 1? 4

Ile zjadła osoba nr 2? 3

Ile zjadła osoba nr 3? 5

Ile zjadła osoba nr 4? 2

Ile zjadła osoba nr 5? 1

Ile zjadła osoba nr 6? 5

Ile zjadła osoba nr 7? 5

Ile zjadła osoba nr 8? 0

Ile zjadła osoba nr 9? 2

Ile zjadła osoba nr 10? 5

Najwięcej naleśników zjadły osoby nr 3, 6, 7, 10.
```

#### Na przemian

http://main.edu.pl/pl/user.phtml?op=showtask&task=nap&con=PAS

#### Sumy częściowe

http://main.edu.pl/pl/user.phtml?op=showtask&task=scz&con=PAS

### Ćwiczenia - tablice dwuwymiarowe

Na podstawie http://www.cs.uic.edu/~jbell/CourseNotes/CPlus/ArrayExercises.pdf

```
int t[5][5] = { { 1, 0, 0, 0, 0 }, { 0, 1, 0, 0 ,0 }, { 0, 0, 1, 0, 0 }, { 0, 0, 0, 1, 0}, { 0, 0, 0, 0, 1} };

for (int i = 0; i < 5; i++) {
    for (int j = 0; j < 5; j++) {
        cout << t[i][j] << " ";
    }
    cout << "\n";
}
```

#### Ćwiczenie 1

Napisz program, który wyzeruje zawartość tablicy t. Musisz użyć pętli a nie statycznej inicjalizacji pokazanej wyżej.

#### Ćwiczenie 2

Napisz program, który wypełni tablicę t elementami

```
1 0 0 0 0
0 2 0 0 0
0 0 4 0 0
0 0 0 9 0
0 0 0 0 25
```

Do wypełnienia musisz użyć pętli a nie statycznej inicjalizacji pokazanej wyżej.

#### Ćwiczenie 3

Jak w ćwiczeniu 2, ale powinieneś uzyskać wartości

```
0 0 0 0 5
0 0 0 10 0
0 0 20 0 0
0 40 0 0 0
80 0 0 0 0
```

#### Ćwiczenie 4

Jak w ćwiczeniu 2, ale powinieneś uzyskać wartości

```
1 2 3 4 5
6 7 8 9 10
11 12 13 14 15
16 17 18 19 20
21 22 23 24 25
```

## Funkcje

1. Napisz funkcję obliczającą średnią arytmetyczną dwóch liczb.

  Prototyp funkcji:
  ```c++
  double avg(double a, double b);
  ```

2. Napisz funkcję obliczającą mniejszą z dwóch danych liczb.

  Prototyp funkcji:
  ```c++
  int min(int a, int b);
  ```

3. Napisz funkcję obliczającą n-ty wyraz ciągu Fibonacciego.

  Prototyp funkcji:
  ```c++
  int fibonacci(int n);
  ```

4. Napisz funkcję odwracającą napis.

  Prototyp funkcji:
  ```c++
  string reverse(string s);
  ```

5. Napisz funkcję robiącą to samo, ale w miejscu.

  Prototyp funkcji:
  ```c++
  void reverse(string &s);
  ```

6. Napisz funkcję zamieniającą wartości zmiennych typu char miejscami.

  Prototyp funkcji:
  ```c++
  void swap(char &a, char &b);
  ```

  Następnie przepisz funkcję z ćwiczenia 5 tak, by korzystała z funkcji swap.

7. Napisz funkcję sprawdzającą, czy dana liczba jest kwadratem liczby całkowitej.

  Prototyp funkcji:
  ```c++
  bool is_square(int n);
  ```

8. Napisz funkcję sprawdzającą, czy dana liczba jest liczbą pierwszą.

  Prototyp funkcji:
  ```c++
  bool is_prime(int n);
  ```

### Napisy

### Złożone typy danych