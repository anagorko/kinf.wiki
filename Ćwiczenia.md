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

### Pętle

### Napisy

### Tablice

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

#### Ćwiczenia - tablice dwuwymiarowe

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

### Funkcje

### Złożone typy danych