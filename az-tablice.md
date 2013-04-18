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

W pliku przyklad.cpp we wskazanym miejscu dopisz kod zamieniający miejscami zawartość drugiego i piątego elementu tablicy. Zmodyfikowany plik zapisz w katalogu zajecia/(Twój login)/.

## Ćwiczenia

1. [[Tablice jednowymiarowe|tablice jednowymiarowe]]

2. [[Tablice dwuwymiarowe|tablice dwuwymiarowe]]
