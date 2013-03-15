# Jak zainstalować Ubuntu?

Najlepiej poprosić o pomoc starszego kolegę. Poniżej opisuję kroki do wykonania po [[przeprowadzeniu standardowej instalacji|http://pl.wikibooks.org/wiki/Ubuntu/Instalacja_systemu]].

1. Po pierwsze aktualizujemy listę pakietów

  ```
  $ sudo apt-get update
  ```

  i instalujemy wszystkie aktualizacje

  ```
  $ sudo apt-get upgrade
  ```

2. Następnie instalujemy pakiety `g++` i `git`:

  ```
  $ sudo apt-get install g++ git
  ```

3. Kolejny krok to utworzenie kopii repozytorium:

  ```
  $ git clone https://github.com/anagorko/kinf.git
  $ cd kinf
  $ git config user.email "adres.email@example.com"
  ```

  W ostatniej komendzie podajecie adres email, którego używaliście przy rejestracji na github.com.

4. A potem - instalacja allegro 5, wg [[instrukcji znajdującej się u dołu strony|https://github.com/anagorko/kinf/tree/master/allegro5]].