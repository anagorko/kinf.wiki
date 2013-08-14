  Standardowa procedura to zapisanie danych w pliku a potem przekierowanie wejścia programu.

  Załóżmy, że Twój program oblicza sumę liczb a i b, odczytując je z klawiatury. Znudziło Ci się po raz kolejny wpisywać

2 2

  Utworzyłeś w edytorze (nano lub gedit) plik o nazwie dane_wejsciowe.txt, o zawartości "2 2". Kompilujesz swój program do a.out i uruchamiasz go instrukcją

cat dane_wejsciowe.txt | ./a.out

  Pierwsza instrukcja (przed |) to instrukcja wypisująca zawartość pliku na standardowe wyjście. Znak | łączy standardowe wyjście pierwszego programu ze standardowym wejściem drugiego programu. W ten sposób Twój program na wejściu odczytuje dane z pliku dane_wejsciowe.txt