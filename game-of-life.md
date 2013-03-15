# Conway's Game of Life

Zasady [[gry w życie|http://if.pw.edu.pl/~sala/conway.php]] wszyscy znacie. Waszym zadaniem jest napisanie symulatora dla tej gry.

**Uwaga**: przeczytaj instrukcje uważnie i **do końca**, zanim zaczniesz pytać.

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

kompilują program (z pliku `life.cpp`) i uruchamiają go. Sprawdź **teraz**, czy to działa. Jeżeli nie, [[sprawdź instalację allegro5|https://github.com/anagorko/kinf/blob/master/allegro5/README.md]].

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

1. Plansza pamiętana jest w tablicy `grid[sz][wy]`. Do wykonania jednego kroku w grze musisz mieć drugą planszę, na której ustawisz nową pozycję **(dlaczego?)**. Zadeklaruj ją - nazwij ją `next_step`.

2. Do decyzji, czy w tablicy `next_step` na pozycji `[x][y]` ma znaleźć się komórka, musisz wiedzieć, czy w tablicy `grid` na miejscu `[x][y]` była komórka i ilu miała sąsiadów. Do tego celu wykorzystasz funkcję `zlicz_sasiadow(x,y)`, która zwraca liczbę sąsiadów komórki o współrzędnych `[x][y]`. Ta funkcja zadeklarowana jest nad funkcją `single_step`. Zaimplementuj ją teraz.

3. Implementując funkcję `zlicz_sasiadow` zauważysz pewnie, że inaczej liczy się sąsiadów komórek będących na brzegu planszy - te komórki mają mniej sąsiadujących pól. Nie jest to jednak wygodne. Proponuję użyć funkcji pomocniczej `zlicz_pole(x,y)`, zwracającej `1` jeżeli pole o współrzędnych `[x][y]` jest na planszy i zawiera komórkę, a `0` w przeciwnym przypadku.

  Przykładowe wywołanie funkcji `zlicz_pole`:

  ```c++
  ile_sasiadow_w_pionie = zlicz_pole(x,y-1) + zlicz_pole(x,y+1);
  ```

4. W funkcji `single_step` powinieneś w pętli (zagnieżdżonej, przebiegającej `x` od `0` do `sz-1` i `y` od `0` do `wy-1`) sprawdzać zawartość komórki w tablicy `grid`, sprawdzać liczbę sąsiadów i na tej podstawie ustawiać odpowiednią wartość w tablicy `next_step[x][y]`. Przyjmujemy, że `0` to puste pole a `1` to żywa komórka.

5. Na końcu musisz skopiować zawartość tablicy next_step do tablicy grid - potrzebne będą kolejne zagnieżdżone pętle.

6. Powodzenia. Jeżeli utkniesz - pytaj.

## Projekt dodatkowy

Zaimplementuj inne zestawy reguł niż reguły Conway'a, wg informacji ze strony [[Roberta Nowotniaka|http://robert.nowotniak.com/pl/artificial-intelligence/GameOfLife/]] - np. Replicator lub High Life.
