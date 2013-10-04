## 04.10.2013: Operacje na dużych liczbach.

### Grupa zaawansowana.

Po omówieniu rozwiązania zadania Sumujący Jaś rozwiążemy zadania

1. Trudność dodawania

2. Ziarnko do Ziarnka

3. Bonifacy

4. Kafelki

5. Budżet domowy

6. Odgadywanie liczby III

### Grupa średnio zaawansowana

Każdy rozwiązuje minimum 10% z zadań z Laboratorium OIG, grupa początkująca.

### Grupa początkująca

Zadania z karty pracy *totem*.

## 21.06.2013: Temat dodatkowy: komunikacja sieciowa.

Dziś tematem jest komunikacja programów przez sieć. Po [[instalacji biblioteki websockets|https://github.com/anagorko/kinf/wiki/Jak-pobrać-websockets]]  omówimy schemat działania architektury klient-serwer. Następnie omówimy kod programów

[[https://github.com/anagorko/kinf/blob/master/network/websockets/client.cpp]]

[[https://github.com/anagorko/kinf/blob/master/network/websockets/chat.cpp]]

[[https://github.com/anagorko/kinf/blob/master/allegro5/paint/paint.cpp]]

Waszym zadaniem jest utworzenie sieciowej wersji swojego ulubionego projektu, w oparciu o powyższe przykłady.

## 14.06.2013: Wycieczki gimnazjalne.

## 07.06.2013: Kopce (stogi)

Poznamy dziś nową strukturę danych nazywaną kopcem lub stogiem (są to tłumaczenia angielskiego terminu *heap*). Kopiec służy do przechowywania liczb. Pozwala na

1. Szybkie wstawianie dodatkowych liczb.

2. Szybkie odnajdywanie liczby najmniejszej.

3. Szybkie usuwanie wybranej liczby (np. tej najmniejszej).

Co to znaczy *szybkie*? Koszt każdej z powyższych operacji jest proporcjonalny do logarytmu rozmiaru kopca. Logarytm (dwójkowy) to (w przybliżeniu) liczba cyfr liczby w zapisie dwójkowym. Przykładowo logarytm dwójkowy z liczby 4 to 2, z liczby 8 to 3 a z liczby 1024 to 10.

*Ćwiczenie.* Oblicz logarytm dwójkowy z liczb 537 i 65536.

Logarytm z miliona równy jest około 20. Wstawienie, usunięcie elementu do kopca o milionie elementów zajmuje tylko 20 operacji. Znalezienie najmniejszego elementu to tylko jedna operacja. Gdyby nasze dane nie były w żaden sposób uporządkowane musielibyśmy przeszukać całą tablicę, wykonując 1000000 operacji. To istotna różnica!

Budowę kopca omówimy na tablicy. Tu tylko dla utrwalenia zapisuję niezmiennik kopca:

```c++
t[i] < t[2*i] && t[i] < t[2*i+1]
```

Elementy kopca numerujemy od '1'. Lewy i prawy syn elementu 'i' ma numer '2*i' i '2*i+1', zaś ojciec elementu o numerze 'i' ma numer 'i/2' (dzielenie całkowite, z zaokrągleniem w dół).

*Zadanie.* Zaimplementuj kopiec w programie wczytującym liczbę 'n' a następnie n liczb i wyświetlającym najmniejszą z nich.

*Zadanie.* Jak wyżej, ale program powinien wypisać wszystkie liczby od najmniejszej do największej (czyli je posortować!).

Zmierz czas działania tak napisanego programu sortującego i porównaj go z czasem działania sortowania bąbelkowego i przez wybór.

### 31.05.2013: Dzień wolny (Uroczystość Najświętszego Ciała i Krwi Pańskiej)

## 24.05.2013: Potyczki algorytmiczne.

W najbliższy wtorek zaczynają się [[potyczki algorytmiczne|http://potyczki.mimuw.edu.pl]]. Z regulaminu:

>Uczniowie szkół ponadgimnazjalnych, gimnazjów i szkół podstawowych mogą przystąpić do konkursu w dwu- lub >trzyosobowej drużynie. Przepisy dotyczące uczestników konkursu odnoszą się do wszystkich członków drużyn.

Zachęcam do rejestracji i zmierzenia się z zadaniami. Dziś omówimy dwa zadania z potyczek z zeszłych lat

1. [[Bandżo|http://main.edu.pl/pl/archive/pa/2012/ban]]

2. [[Przekątne|http://main.edu.pl/pl/archive/pa/2008/prz]]

i spróbujemy zaimplementować rozwiązania.

Zapraszam też na jutrzejsze [["Warsztaty myślenia problemowego"|http://klublidera.edu.pl]], które odbędą się na Wydziale Matematyki, Informatyki i Mechaniki UW o godz. 10 w sali 3180.

[[plakat_a3.jpg]]

### 10.05.2013, 17.05.2013: Kółko nie odbyło się.

### 03.05.2013: Uroczystość Najświętszej Maryi Panny Królowej Polski

## 26.04.2013: Sortowanie kubełkowe

Kto nie napisał sortowania bąbelkowego lub przez wybieranie **zgłasza się**! (Poza Biedronkami.)

### Testowanie szybkości algorytmu

1. Zapoznaj się z [[artykułem o losowaniu liczb|liczby losowe]] i wykonaj ćwiczenia.

2. W katalogu `podstawy/losowanie` znajdziesz program `generator.cpp`. Służy on do generowania długich ciągów liczb losowych. Przykład użycia:

>$ cd podstawy/losowanie

>$ g++ generator.cpp -o generator

>$ ./generator 1000

  Ostatnie polecenie generuje ciąg 1000 liczb z przedziału od zera do miliarda.

3. Zmodyfikuj swoje algorytmy sortowania tak, by sortowały `n` liczb, gdzie `n` jest liczbą podaną jako pierwsza na wejściu.

4. Za pomocą generatora ciągów losowych będziesz mógł przetestować swoje algorytmy sortowania. Przejdź do swojego podkatalogu w katalogu `zajecia`, skompiluj sortowanie bąbelkowe

>$ g++ bubble_sort.cpp -o bubble_sort

i wykonaj polecenie

>$ time ../../podstawy/losowanie/generator 10 | ./bubble_sort

Po wykonaniu tego polecenia powinien zostać wyświetlony ciąg dziesięciu posortowanych liczb a następnie czas wykonania programu.

Sprawdź działanie instrukcji

>$ time ../../podstawy/losowanie/generator 100 | ./bubble_sort

>$ time ../../podstawy/losowanie/generator 1000 | ./bubble_sort

>$ time ../../podstawy/losowanie/generator 10000 | ./bubble_sort

Przy coraz większych danych wyjściowych istotny stanie się czas wypisywania wyniku na terminalu. Wyświetlanie można wyłączyć wpisując

>$ time ../../podstawy/losowanie/generator 100 | ./bubble_sort > /dev/null

>$ time ../../podstawy/losowanie/generator 1000 | ./bubble_sort > /dev/null

>$ time ../../podstawy/losowanie/generator 10000 | ./bubble_sort > /dev/null

Jakie są Twoje czasy? Jakie czasy osiąga selection_sort? **Sprawdź!**

### Sortowanie kubełkowe

Algorytm omówimy na zajęciach. Do jego testowania i porównania z np. sortowaniem bąbelkowym użyjesz ciągu generowanego poleceniem

>$ ../../podstawy/losowanie/generator 100000 1000000

Ciąg ten zawiera 100000 liczb z przedziału od 0 do 999999.

### Biedronki

Dzisiaj waszym celem będzie zaprojektowanie witrażu i napisanie programu, który go wyświetla. Dwie inspiracje:

[[poly1.jpg]] [[poly2.jpg]]

Zacznijcie od aktualizacji repozytorium

>$ cd kinf/

>$ git pull

Sprawdzenia, czy ustawiony jest prawidłowy adres email

>$ git config user.email

Przejścia do katalogu `allegro5/primitives`

>$ cd allegro5/primitives

Skompilowania przykładowego programu

>$ make

I uruchomienia go

>$ ./primitives

(wychodzi się klawiszem Escape). Następnie skopiujcie ten program do swojego katalogu.

>$ cd ../../zajecia/nazwatwojegokatalogu

>$ cp ../../allegro5/primitives/primitves.cpp .

(klawisz Tab może być przydatny. Dlaczego?)

I zacznijcie czytać kod.

>$ gedit primitives.cpp &

Po zrozumieniu kodu (omówimy go też wspólnie) zaprojektujcie własny witraż i napiszcie program, który go wyświetla.
Opis wszystkich dostępnych funkcji [[znajdziecie tutaj|http://allegro5kurs.blogspot.com/2012/10/lekcja-105-allegro5-kurs-prymitywy.html]]. **Powodzenia!**

## 19.04.2013: Uzupełnianie zaległości

Krótki przegląd [[tabeli wyników|http://anagorko.github.com/kinf/hall_of_fame.html]] pokazuje, że dziś i przez najbliższy tydzień zajmować się będziemy **uzupełnianiem zaległości**.

Tytułowe sortowanie kubełkowe i sortowanie napisów przeniesione niniejszym zostaje o **x** kółek, gdzie **x** to liczba tygodni, które spędzimy łatając dziury w wykonanych zadaniach.

Dziś zaczniemy od zaliczeń - każdy robi dokładny przegląd swoich programów i zaznacza długopisem w tabeli zadania rozwiązane bądź zgłoszone do oceny.

Proszę zerknąć do [[listy tematów|tematy]], które trzeba zgłębić, by zostać początkującym adeptem informatyki!

Biedronki zaczynają od [[ćwiczeń z git-a|az linux git]], potem [[zmienne i wyrażenia|az zmienne]].

## 12.04.2013: Sortowanie bąbelkowe i przez wybieranie

Niedokońcapoważne prezentacje:

[[Sortowanie bąbelkowe|http://youtu.be/lyZQPjUT5B4]] (bubble sort)

[[Sortowanie przez wybieranie|http://youtu.be/Ns4TPTC8whw]] (selection sort)

[[Sortowanie bąbelkowe vs sortowanie szybkie|http://youtu.be/aXXWXz5rF64]] (quick sort)

Dziś na zajęciach postaramy się wykonać [[ćwiczenia z sortowania|sortowanie cwiczenia]].
Przypominam o zaległych zadaniach z zeszłych zajęć.

### Zadanie domowe

Napisz program, który wypisuje na ekranie kolejne wiersze [[trójkąta Pascala|http://pl.wikipedia.org/wiki/Trójkąt_Pascala]] oraz zrób pozostałe 
[[ćwiczenia z sortowania|sortowanie cwiczenia]].

[[pascal.gif]]

Przykładowy wynik działania programu:
```c++
1
1 1
1 2 1
1 3 3 1
1 4 6 4 1
1 5 10 10 5 1
1 6 15 20 15 6 1
1 7 21 35 35 21 7 1
```

### Grupa przedszkolna

Temat [[pętle|az petle]], do zrobienia są wszystkie ćwiczenia.

## 05.04.2013: Piła, haft i mrówka Langtona

1. Omówimy działanie programu z katalogu allegro5/plansza2d/

2. Na rozgrzewkę zadania Postać piły i [[Haft|https://zadania.oig.edu.pl/OIG/contest_rounds/view/4205763]] z II etapu OIG.

3. Następnie zajmiemy się projektem Mrówka Langtona.

  [[Dokąd idzie mrówka Langtona?|http://www.youtube.com/watch?v=nF7AGa7CV8s]]

### Grupa przedszkolna

1. Starszaki - [[ pętle | https://github.com/anagorko/kinf/blob/master/podstawy/petle/petle_1.pdf?raw=true]]

2. Młodsi - uczymy się korzystać z github-a, poruszać w terminalu, kompilować i uruchamiać najprostsze programy a następnie [[piszemy pierwsze programy|az io]]

## 22.03.2013: Dzień przed Olimpiadą

Już jutro II etap OIG. Z tego względu powalczymy dziś z zadaniami olimpijskimi. Grupa przedszkolna zajmuje się [[ćwiczeniami z instrukcji warunkowej|cwiczenia instrukcja warunkowa]].

Grupa początkująca walczy z zadaniami

1. [[Figura|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3883593]]

2. [[Pieczątki|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3910113]]

3. [[Sumy|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3910113]]

4. [[Liczebniki|liczebniki]]

Z grupą zaawansowaną omówimy zadania z zeszłego tygodnia i zadania z konkursu

[[SKN 130302 / G4|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3883593]]

(potraktujcie go jako trening). Rozwiązania zadań tradycyjnie umieszczamy w repozytorium. Powodzenia!

## 15.03.2013: Gra w życie

### Grupa początkująca

Na rozgrzewkę zrobimy zadanie [[choinka|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3581061]]. Rozwiązanie wysyłacie do oceny na stronę OIG oraz zamieszczacie w repozytorium, **15 minut powinno wystarczyć**.

Następnie projekt [[gra w życie|game of life]] (do kontynuacji w domu). **Uwaga**: przed przystąpieniem do tego projektu musisz mieć skończone [[zadanie wzory (patterns.cpp)|zadanie wzory]].

**Do domu**: [[even Fibonacci numbers|Cwiczenia petle]], [[figury szachowe|https://zadania.oig.edu.pl/OIG/contest_rounds/view/2095131]], [[zapałki|https://zadania.oig.edu.pl/OIG/contest_rounds/view/2095131]], [[czas wycieczki|https://zadania.oig.edu.pl/OIG/contest_rounds/view/2203921]].

### Grupa zaawansowana

Trening - [[archiwum zadań 2012/2013 / SKN / SKN 130119 G4|http://zadania.oig.edu.pl/OIG/contest_rounds/view/3740173]]. Powinniście dać sobie radę **ze wszystkimi zadaniami** w 60 minut.
Pod koniec zajęć omówimy rozwiązania.

  **Już za tydzień II etap [[Olimpiady Informatycznej|http://oig.edu.pl/2013/02/07/informacje-dotyczace-zawodow-ii-etapu/]]**.

  Wyniki [[konkursu sprzed tygodnia|http://kinf1.sioportal.dasie.mimuw.edu.pl]] pozostawiam bez komentarza:

  [[kinf1.png]]


  **Zadania domowe:**

  1. (sobota) zadania [[piramida liczbowa|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3740093]],
     [[szachownica|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3666783]] oraz [[odejmowanie|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3506791]].

  2. (poniedziałek) [[drzewo|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3740093]],
  [[gra w czynniki|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3401121]].

  3. (wtorek) [[imieninowy zbiór|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3581061]] - napisz algorytm brute-force, sprawdzający wszystkie przypadki. Za pomocą [[operacji na bitach|cwiczenia operacje na bitach]] i odpowiedniego kodowania danych można szybko sprawdzić, czy w konkretnym zbiorze liczb wszystkie pary są względnie pierwsze.

  4. (środa) [[prezenty|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3581061]]

  5. (czwartek) [[lampki|https://zadania.oig.edu.pl/OIG/contest_rounds/view/3444271]]

  Rozwiązania proszę weryfikować w serwisie OIG oraz zamieszczać w repozytorium.

## 08.03.2013: Wzory

1. Grupa zaawansowana: [[konkurs|http://kinf1.sioportal.dasie.mimuw.edu.pl]]. **Do domu** pozostałe [[ćwiczenia z funkcji|cwiczenia funkcje]], [[slogany|slogany.cpp]] i [[zaległości|http://anagorko.github.com/kinf/hall_of_fame.html]].

2. Grupa początkująca: [[zadanie wzory]]. **Do domu** [[multiplies of 3 and 5|Cwiczenia petle]] oraz [[kwadraty i sześciany|kwsz.cpp]] i [[zaległości|http://anagorko.github.com/kinf/hall_of_fame.html]].

## 01.03.2013: Algorytm Euklidesa

1. Grupa zaawansowana: po uzupełnieniu zaległości zabieramy się za [[algorytm Euklidesa]] (ćwiczenia proszę wykonać na kartce). Następnie zapoznamy się ze [[strukturami|temat funkcje]].

  **Zadania domowe**: [[przyciski.cpp|http://main.edu.pl/pl/archive/oig/6/prz]], [[pieczatki.cpp|http://main.edu.pl/pl/archive/oig/6/pie]] (wskazówki do zadań znajdziesz w [[kąciku olimpijskim|kacik olimpijski]]).

2. Grupa początkująca: uzupełniamy [[zaległości|http://anagorko.github.com/kinf/hall_of_fame.html]]. Jeżeli masz zaliczone lub właśnie zaliczyłeś zaległe zadania, to pomóż innym (zwłaszcza w obsłudze git-a).

  **Zadania domowe** (do "nadgryzienia" na zajęciach): [[Choinka2|http://main.edu.pl/pl/user.phtml?op=showtask&task=cho2&con=PAS]] (choinka2.cpp), [[Kasztany|http://main.edu.pl/pl/user.phtml?op=showtask&task=kas&con=PAS]] (kasztany.cpp). Rozwiązania zadań należy umieścić w plikach choinka2.cpp i kasztany.cpp w swoim katalogu oraz wysłać do oceny w serwisie main. 

## 22.02.2013: Tablice dwuwymiarowe / funkcje

1. Grupa zaawansowana: funkcje i [[ćwiczenia 1-5 z funkcji|Cwiczenia#Funkcje]] oraz [[Kącik Olimpijski|Kacik Olimpijski]].

2. Grupa początkująca: jeżeli nie umieściłeś jeszcze w repozytorium swojego rozwiązania zadania [[WERSALIKI]], zrób to teraz (w katalogu **zajecia/(Twój login)/**).

  Pomocą służy strona [[jak używać git-a?|jak uzywac git-a?]] z naszego wiki.

3. Rozwiążemy zadanie [[uʍop ǝpısdn|upside down]].

  Kod źródłowy rozwiązania umieść w repozytorium w odpowiednim katalogu.

4. Zadanie [[dysleksja|http://main.edu.pl/pl/archive/pa/2007/dys]] z konkursu "Potyczki Algorytmiczne".

5. Jeżeli sprawnie uwiniemy się z powyższymi zadaniami, to pokażę Wam zastosowanie tablic dwuwymiarowych (**Allegro 5**) - zadanie [[arena|Zadanie: arena (arena.cpp)]].

## 15.02.2013: Tablice - napisy

1. Code review: https://github.com/anagorko/kinf/blob/master/allegro4/sokoban/sokoban.cpp.

2. Zaglądamy do [[Księgi kucharskiej|ksiega kucharska]] i odpowiadamy na nagromadzone tam pytania. W szczególności na to, [[gdzie zapisywać rozwiązania zadań|Gdzie zapisywac rozwiazania?]].

3. Grupa zaawansowana zabiera się za [[Kącik Olimpijski|Kacik Olimpijski]].

4. Z grupą początkującą rozwiązujemy zadanie [[WERSALIKI]] (na tablicy), następnie w parach implementujecie ostatnie z rozwiązań (tablice translacji).

## 01.02.2013: Tablice - wprowadzenie

[[Tablice]]

Ćwiczenia z [[tablic jednowymiarowych|tablice jednowymiarowe]].

### Do domu

Ćwiczenia **Inicjalizacja**, **Na wspak**, **Parzyste przodem**  z [[tablic jednowymiarowych|tablice jednowymiarowe]].