# Temat: funkcje

Utworzymy strukturę danych reprezentującą liczby wymierne i napiszemy funkcje mnożące, dodające i odwracające te liczby.

Liczbę wymierną reprezentować będziemy za pomocą następującej struktury

```c++
typedef struct wymierna
{
    int l; // licznik
    int m; // mianownik
};
```

## Sygnatura i deklaracja funkcji

Sygnaturą funkcji nazywamy specyfikację mówiącą jakie argumenty (jakiego typu) funkcja pobiera i jakie warości zwraca. Deklaracja
  funkcji to instrukcja informująca kompilator, jaka jest sygnatura. W naszym programie deklarujemy następujące funkcje.

```c++
wymierna iloczyn(wymierna p, wymierna q);
wymierna suma(wymierna p, wymierna q);

wymierna odwrotna(wymierna p);
void odwroc(wymierna &p);
```

Dwie pierwsze funkcje jako argumenty pobierają **wartości** dwóch zmiennych typu _wymierna_ i zwracają jedną wartość typu _wymierna_. 

Funkcje _odwrotna_ i _odwroc_ służą do obliczania odwrotności liczby. Różnią się jednak sposobem, w jaki to robią. Funkcja _odwrotna_ działa podobnie do funkcji _iloczyn_ i _suma_: pobiera wartość zmiennej przekazaną w parametrze _p_ i zwraca wartość liczby odwrotnej. Funkcja _odwroc_ działa inaczej: pobiera _referencję_ do **zmiennej** _p_ i zmienia _wartość zmiennej p_ na przeciwną.

Różnicę ilustruje sposób użycia tych dwóch funkcji:
```c++
wymierna p;
p.l = 1; p.m = 2;

wymierna q = odwrotna(p);

odwroc(q);

if (p == q) {
  cout << "TAK";
} else {
  cout << "NIE";
}
```

Zmienna _p_ w powyższym przykładzie inicjowana jest tak, by zawierała liczbę 1/2.

**Ćwiczenie.** Czy powyższy programy wypisze TAK, czy NIE? Jakie będą wartości zmiennych _p_ i _q_ przy jego zakończeniu?

Uwaga. Inicjalizację zmiennej _p_ można napisać krócej:
```c++
wymierna p = { 1, 2 };
```

## Definicja funkcji

Nadszedł teraz czas, by _zaimplementować_ zadeklarowane wyżej funkcje. Algorytm, który mają one wykonywać jest prosty i znamy go jeszcze ze szkoły podstawowej. Tym niemniej przed implementacją dobrze jest odpowiedzieć sobie na pytania:

1. Czy żądamy, by ułamki w strukturze _wymierna_ były pamiętane w postaci skróconej?

2. W jaki sposób reprezentujemy zero?

3. Czy dopuszczamy, by mianownik był równy zero?

4. Co to jest 0/0?

5. Jak reprezentujemy liczby ujemne? Ujemny licznik? Ujemny mianownik? Czy dopuszczamy, by licznik i mianownik był ujemny?

Nie można udzielić jednoznacznej odpowiedzi na te pytania - każde rozwiązanie ma i wady i zalety. To, jakich odpowiedzi udzielimy, jest kwestią wyboru. Byle wybierać konsekwentnie!

W poniższej implementacji zgodnie z regułą KISS odpowiemy tak:

1. Nie. Skracanie ułamków jest czasochłonne i nie w każdej sytuacji potrzebne. Uważam, że lepiej napisać jest do skracania osobną funkcję, wywoływaną wedle potrzeby.

2. Ułamek, którego licznik jest równy zero reprezentuje zero.

3. Dopuszczamy, choć nie nadajemy temu przypadkowi żadnej semantyki. I tak nie mamy możliwości zabronienia inicjalizacji mianownika wartością 0. Mielibyśmy taką możliwość, gdybyśmy użyli klas.

4. Patrz punkt 2.

5. Wszystko nam jedno.

Implementacja funkcji mnożącej liczby wymierne _p_ i _q_.

```c++
wymierna iloczyn(wymierna p, wymierna q)
{
    wymierna r;

    r.l = p.l * q.l;
    r.m = p.m * q.m;

    return r;
}
```

**Ćwiczenie.** Zaimplementuj w podobny sposób pozostałe funkcje. Rozwiązanie umieść w pliku wymierne.cpp w swoim katalogu. Funkcja main() powinna wyglądać tak

```c++
int main()
{
	wymierna p = { 1, 2 };
 	wymierna q = { 1, 3 };
     
  	wymierna a = suma(suma(p,q), iloczyn(p,q)); // obliczamy 1/2 + 1/3 + 1/2*1/3
  
  	cout << a.l << "/" << a.m << endl;

  	wymierna dwa = { 2, 1 };
  	
  	a = iloczyn(dwa, odwrotna(suma(odwrotna(p), odwrotna(q)))); // obliczamy średnią harmoniczną p i q
  
  	cout << a.l << "/" << a.m << endl;
         
  	return 0;
}
```

## Zadanie

Napisz funkcję sprowadzającą daną liczbę do postaci ułamka nieskracalnego. Prototyp funkcji:

```c++
wymierna skroc(wymierna p);
```

Napisz też funkcję wyświetlającą liczbę na ekranie w postaci l/m. Prototyp funkcji:

```c++
void wypisz(wymierna p);
```

Przetestuj tę funkcję wykonując instrukcje

```c++
wymierna p = {1,2};
wymierna q = {1,3};

wypisz(skroc(suma(suma(p,q), iloczyn(p,q))));
```

## Ćwiczenia

1. [[Funkcje|cwiczenia funkcje]]
