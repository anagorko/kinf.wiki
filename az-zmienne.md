# Zmienne

## Podstawienia

Określ, jakie wartości będą miały zmienne a,b,c po wykonaniu każdego z poniższych programów. Uwaga: programy wykonaj na kartce!

### Program 1

```c++
int a, b, c; a = 1;
b = 2;
c = a + b;
```

### Program 2

```c++
int a = 1,b = 2,c; c = a * b;
```

### Program 3

```c++
int a,b, c = 0; a = 1; b = 2; a = b;
b = a;
```

### Program 4

```c++
int a,b,c;
a = 1; b = 2; c = 3; a = b; b = c; c = a;
```
### Program 5

```c++
int a,b,c;
a = 1;
b = a + 1;
c = b + a;
a = b*b;
c = a - b;
b = (a + c) * 3 - 2;
```

## Czytanie i wypisywanie wartości zmiennej

Zapisz, skompiluj i przetestuj poniższe programy.

(ile_masz_lat.cpp)
```c++
int l;
cout << "Ile masz lat?";
cin >> l;
cout << "Masz " << l << " lat";
```

(jak_masz_na_imie.cpp)
```c++
string s;
cout << "Jak masz na imię?";
cin >> s;
cout << "Cześć " << s << "!";
```

## Wyrażenia

Do konstruowania wyrażeń używamy nawiasów i symboli +, -, *, / (dodawanie, odejmowanie, mnożenie, dzielenie)

(srednia1.cpp)
```c++
int a, b;
cout << "Podaj pierwszą liczbę: ";
cin >> a;
cout << "Podaj drugą liczbę: ";
cin >> b;
cout << "Średnia tych liczb to " << ((a+b)/2);
```

Wykonaj powyższy program dla liczb `2`, `6`. Czy dla liczb `1` i `6` program wykonał się prawidłowo?

Porównaj jego działanie z działaniem programu

(srednia2.cpp)
```c++
float a, b;
cout << "Podaj pierwszą liczbę: ";
cin >> a;
cout << "Podaj drugą liczbę: ";
cin >> b;
cout << "Średnia tych liczb to " << ((a+b)/2);
```
## Ćwiczenia

1. Oceny Konrada z matematyki to 3, 4, 2, 5, 3, 4. Napisz program obliczający jego średnią ocen. (konrad.cpp)

2. Napisz program pytający użytkownika o długość boku kwadratu a następnie wyświetlający jego pole i obwód. (kwadrat.cpp)

3. Napisz program obliczający pole i obwód koła. (kolo.cpp)
([[ocena w serwisie MAIN|http://main.edu.pl/pl/user.phtml?op=showtask&task=kol&con=PAS]])

4. Napisz program obliczający objętość i pole powierzchni prostopadłościanu. ([[ocena w serwisie MAIN|http://main.edu.pl/pl/user.phtml?op=showtask&task=pro&con=PAS]])

5. [[Read/Write 1|http://main.edu.pl/pl/user.phtml?op=showtask&task=rw1&con=PAS]]

6. [[Czekoladki|http://main.edu.pl/pl/user.phtml?op=showtask&task=cze&con=PAS]]
