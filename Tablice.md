# Tablice

```c++
int pierwsze[] = { 2, 3, 5, 7, 11, 13, 17, 19, 23, 29 };

for (unsigned int i = 0; i < sizeof(pierwsze) / sizeof(int); i++) {
    cout << pierwsze[i] << " ";
}
```

## Rozgrzewka

Wyjaśnij działanie następującego programu

```c++
#include <iostream>
using namespace std;

int main()
{
	double odleglosc[] = {44.14, 720.52, 96.08, 468.78, 6.28};

	cout << "Druga odleglosc = " << odleglosc[1] << endl;
	cout << "Piata odleglosc = " << odleglosc[4] << endl;

        cout << "Wszystkie odleglosci: " << endl;
        for (int i = 0; i < 5; i++) {
            cout << "Odleglosc nr " << i << " " << odleglosc[i] << endl;
        }

        cout << "Najwieksza odleglosc: ";
        double n = 0;
        for (int i = 0; i < 5; i++) {
            if (odleglosc[i] > n) { n = odleglosc[i]; }
        }
        cout << n << endl;

	return 0;
}
```

Program znajdziesz w pliku podstawy/tablice/przyklad.cpp. Skompiluj go i uruchom. Czy tego się spodziewałeś?

W pliku przyklad.cpp we wskazanym miejscu dopisz kod zamieniający miejscami zawartość drugiego i piątego elementu tablicy.

## Ćwiczenia - tablice jednowymiarowe

### Na wspak

Napisz program, który odczytuje 20 liczb a następnie wyświetla je w odwrotnej kolejności.

> 1 7 5 4 3 2 1 5 6 8 9 1 2 1 7 8 5 3 2 2

> 2 2 3 5 8 7 1 2 1 9 8 6 5 1 2 3 4 5 7 1

### Parzyste przodem

Napisz program, który odczytuje 20 liczb, po czym wyświetla je w zmienionej kolejności: najpierw parzyste,
  potem nieparzyste.

> 1 7 5 4 3 2 1 5 6 8 9 1 2 1 7 8 5 3 2 2

> 4 2 6 8 2 8 2 2 1 7 5 3 1 5 9 1 1 7 5 3

### Pancake Glutton

Napisz program, który pyta użytkownika o liczbę naleśników zjedzonych przez każdą z dziesięciu osób a następnie wyświetla, kto zjadł najwięcej. Jeżeli tych osób jest kilka, wyświetlane są numery wszystkich z nich.

> Ile zjadła osoba nr 1? 4

> Ile zjadła osoba nr 2? 3

> Ile zjadła osoba nr 3? 5

> Ile zjadła osoba nr 4? 2

> Ile zjadła osoba nr 5? 1

> Ile zjadła osoba nr 6? 5

> Ile zjadła osoba nr 7? 5

> Ile zjadła osoba nr 8? 0

> Ile zjadła osoba nr 9? 2

> Ile zjadła osoba nr 10? 5

> Najwięcej naleśników zjadły osoby nr 3, 6, 7, 10.

### Na przemian

http://main.edu.pl/pl/user.phtml?op=showtask&task=nap&con=PAS

### Sumy częściowe 

http://main.edu.pl/pl/user.phtml?op=showtask&task=scz&con=PAS

### Dla władających językami

Na podstawie http://www.eit.ihk-edu.dk/subjects/cpp/oracle.html

Napisz program, który wybiera losowo po jednej frazie z poniższych kategorii, w kolejności G - A - S - V - G - A - S. Przydatne może być odwiedzenie strony [[Jak losować?]].

**Category G**

my, our common, the party's, my family's, our children's, my fellow Europeans', the government's, the industry's, the consumers', the immigrants', the only truly

**Category A**

improved, responsible, peacekeeping, free, pro-life, politically correct, integrated, federal, progressive, anti-crime, drug-addicted, gradual, democratic, genetically engineered, racial

**Category S**

freedom, national security, abuse, opportunity, tax cut, congress, task force, Europe, decision, dialogue, future, community, answer, environment, set of family-values, legislation, discrimination

**Category V**

benefits, improves, decreases, supports, is built on, is the best guarantee for, creates an opportunity for, forms, is necessary for, will be established to combat

## Ćwiczenia - tablice dwuwymiarowe

Na podstawie http://www.cs.uic.edu/~jbell/CourseNotes/CPlus/ArrayExercises.pdf

```c++

int t[5][5] = { { 1, 0, 0, 0, 0 }, { 0, 1, 0, 0 ,0 }, { 0, 0, 1, 0, 0 }, { 0, 0, 0, 1, 0}, { 0, 0, 0, 0, 1} };

for (int i = 0; i < 5; i++) {
    for (int j = 0; j < 5; j++) {
        cout << t[i][j] << " ";
    }
    cout << "\n";
}
```

### Ćwiczenie 1

Napisz program, który wyzeruje zawartość tablicy t.
Musisz użyć pętli a nie statycznej inicjalizacji pokazanej wyżej.

### Ćwiczenie 2

Napisz program, który wypełni tablicę t elementami

```c++
1 0 0 0 0
0 2 0 0 0
0 0 4 0 0
0 0 0 9 0
0 0 0 0 25
```

Do wypełnienia musisz użyć pętli a nie statycznej inicjalizacji pokazanej wyżej.

### Ćwiczenie 3

Jak w ćwiczeniu 2, ale powinieneś uzyskać wartości

```c++
0 0 0 0 5
0 0 0 10 0
0 0 20 0 0
0 40 0 0 0
80 0 0 0 0
```

### Ćwiczenie 4

Jak w ćwiczeniu 2, ale powinieneś uzyskać wartości

```c++
1 2 3 4 5
6 7 8 9 10
11 12 13 14 15
16 17 18 19 20
21 22 23 24 25
```

## Ćwiczenia - kubełki

### Modulo

http://main.edu.pl/pl/user.phtml?op=showtask&task=modu&con=PAS