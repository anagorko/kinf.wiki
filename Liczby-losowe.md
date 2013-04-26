# Liczby losowe

Zobacz też [[stronę z podręcznika (man page)|http://www.linux.pl/man/index.php?command=random]] linuxa.

```c++
#include <stdlib.h>

long int random(void);

void srandom(unsigned int seed);
```

Funkcja `random()` generująca liczby losowe znajduje się w bibliotece `stdlib`. Zastąpiła ona tradycyjnie używaną funkcję `rand()`, która generowała ciąg losowy o gorszych parametrach. Wywołanie funkcji `random()` zwraca pojedynczą liczbę losową z przedziału 0 .. RAND_MAX. RAND_MAX to stała zależna od systemu operacyjnego.

**Ćwiczenie**. Sprawdź jaka jest wartość RAND_MAX w Twoim systemie:

```c++
#include <stdlib.h>
#include <iostream>
using namespace std;

int main()
{
    cout << "Wartosc RAND_MAX wynosi " << RAND_MAX << endl;
    return 0;
}
```

Jak losować mniejsze liczby, np. od 1 do 6? Wystarczy losować modulo (dobrze, by liczba, modulo którą losujemy
jest dzielnikiem RAND_MAX+1):

```c++
    cout << "Wyniki dziesięciokrotnego rzutu kostką: ";
    for (int i = 0; i < 10; i++) {
        cout << (random() % 6 + 1) << " ";
    }
    cout << endl;
```

(Kod tego programu znajdziesz w katalogu `podstawy/losowanie`. Skompiluj i uruchom go!)

**Ćwiczenie**. Jaka jest różnica pomiędzy `random() % 6 + 1` i `random() % 7`?

**Ćwiczenie**. Napisz program generujący ciąg dwudziestu rzutów monetą. Wyniki powinny być w formie 'O' (orzeł) i 'R' (reszka).

**Ćwiczenie**. Uruchom program generujący ciąg dziesięciu rzutów kostką kilkukrotnie. Co zauważyłeś?

Ciąg liczb zwracany przez funkcję `random` nie jest losowy (jest deterministyczny), choć ma wszelkie cechy takiego ciągu. Jego wartości zależą od wartości początkowej (seed), którą możesz nadać na początku działania programu. Jeżeli tego nie zrobisz, to ciąg będzie zawsze taki sam.

W jaki sposób wylosować wartość początkową? Bez używania funkcji random? Można to zrobić np. wykorzystując jako wartość początkową aktualną wartość zegara systemowego. Można zrobić to tak:

```C++
srandom(time(NULL));
```

Uwaga: czasami chcemy, by ciąg losowy był zawsze taki sam - jeżeli zależy nam na powtarzalności wyników generowanych przez program.

Program do generowania różnych ciągów rzutów kostką wygląda teraz tak:

```c++
#include<stdlib.h>
#include<iostream>
using namespace std;

int main()
{
    srandom(time(NULL));
    
    cout << "Wyniki dziesięciokrotnego rzutu kostką: ";
    for (int i = 0; i < 10; i++) {
        cout << (random() % 6 + 1) << " ";
    }
    cout << endl;
    return 0;
}
```

Uruchom go. Kilka razy. Co zauważyłeś? Ciąg wyników z mojego komputera:

```
Wyniki dziesięciokrotnego rzutu kostką: 2 3 2 4 5 6 3 3 4 6 
Wyniki dziesięciokrotnego rzutu kostką: 5 4 1 6 3 5 1 2 6 2 
Wyniki dziesięciokrotnego rzutu kostką: 5 4 1 6 3 5 1 2 6 2 
Wyniki dziesięciokrotnego rzutu kostką: 5 4 1 6 3 5 1 2 6 2 
Wyniki dziesięciokrotnego rzutu kostką: 4 5 3 5 3 3 2 5 2 4 
Wyniki dziesięciokrotnego rzutu kostką: 4 5 3 5 3 3 2 5 2 4 
Wyniki dziesięciokrotnego rzutu kostką: 5 4 1 5 6 2 4 5 2 3 
Wyniki dziesięciokrotnego rzutu kostką: 5 4 1 5 6 2 4 5 2 3 
```

Ciąg zmienia się, ale nie zawsze. Jest tak, bo wartość funkcji time() zmienia się raz na sekundę. Szybkie uruchamianie programu raz po raz może skutkować generowaniem tych samych ciągów. Dlatego zazwyczaj do wartości funkcji `time()` dodaje się wartość funkcji `getpid()`, która zwiększana jest o jeden przy każdym kolejnym uruchomionym programie. Ostatecznie inicjalizacja generatora liczb losowych będzie wyglądać tak:

```
    srandom(time(NULL)+getpid());
```

