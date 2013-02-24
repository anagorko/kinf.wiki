# Ćwiczenia: podstawy C++

## Wyrażenia

1. [[Operacje na bitach|cwiczenia operacje na bitach]].

## Zmienne

## Instrukcje warunkowe

1. [[Instrukcja warunkowa|cwiczenia instrukcja warunkowa]]

## Pętle

## Napisy

## Tablice

1. [[Tablice jednowymiarowe]]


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