# Conway's Game of Life

Zasady [[gry w życie|http://if.pw.edu.pl/~sala/conway.php]] wszyscy znacie. Waszym zadaniem jest napisanie symulatora dla tej gry.

## Przygotowanie

Jak zawsze zacznij od aktualizacji repozytorium i sprawdzenia konfiguracji email-a w git-cie.

```
$ cd kinf/
$ git pull
$ git config user.email
```

Ostatnia komenda powinna wyświetlić email, który podałeś rejestrując się na github.com. Jeżeli tak nie jest, [[zaktualizuj ten adres|Jak mozna sklonowac repozytorium?]].

Do katalogu `kinf/zajecia/<github login>` skopiuj pliki z katalogu `kinf/allegro5/life` (gdzie `<github login>` to Twój login z github.com - `zajecia/<github login>` to katalog, w którym zamieszczasz rozwiązania zadań z kółka). Nalepiej jest to zrobić z linii komend.

```
$ cd kinf/zajecia/<github login>
$ cp ../../allegro5/life/* .
```

Od tej chwili komenda `make` (dzięki skopiowanemu plikowi `Makefile`) będzie kompilowała plik `life.cpp` dając plik wynikowy `life`, który możecie uruchomić z linii komend. Tzn. komendy

```
$ make
$ ./life
```

kompilują program (z pliku `life.cpp`) i uruchamiają go. Sprawdź *teraz*, czy to działa. Jeżeli nie, [[sprawdź instalację allegro5|https://github.com/anagorko/kinf/blob/master/allegro5/README.md]].

Otwórz plik `life.cpp` w programie `gedit` i zacznij implementację gry w życie.

```
$ gedit life.cpp
```

## Zadanie

Pamiętaj, by często kompilować i testować swój program (`make` i `./life`). Bardzo ważna jest bieżąca kontrola - inaczej nie będziesz w stanie wytropić źródła błędów. A te na pewno się znajdą...

Program zapisany w pliku `life.cpp` nie ma zaimplementowanych funkcji obsługujących naciśnięcia przycisków `Glider` i `Step`.

### Przycisk `Glider`

Naciśnięcie przycisku `Glider` powoduje wywołanie (jednokrotne) funkcji

```c++
void glider()
{
}
```

która nie została zaimplementowana w programie. Twoim zadaniem jest taka implementacja tej funkcji, by naciśnięcie przycisku czyściło planszę i umieszczało szybowiec w lewym górnym rogu planszy. Jak może pamiętasz, szbowiec to następujący układ komórek:

[[emblem.png]]

Implementacja tej funkcji powinna być podobna do implementacji funkcji `kwiatek()` z zadania patterns.

### Przycisk `Step`

Po naciśnięciu przycisku `Step` wywoływana jest funkcja

```c++
void single_step()
{
}
```

Jej zadaniem jest wykonanie jednej tury gry w życie na planszy. Możesz rzucić się na to zadanie sam, jeżeli jednak nie czujesz się pewnie, proponuję pracę wg następującego planu:

1. Plansza pamiętana jest w tablicy `grid[sz][wy]`. Do wykonania jednego kroku w grze musisz mieć drugą planszę, na której ustawisz nową pozycję (**dlaczego?**). Zadeklaruj ją - nazwij ją `next_step`.

2.
