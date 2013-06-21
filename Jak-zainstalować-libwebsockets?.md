Właściwą metodą jest pobranie najnowszych źródeł ze strony libwebsockets.org, ale w tej chwili tamten serwer odrzuca połączenia. Dlatego jest metoda tymczasowa:

> $ wget http://www.mimuw.edu.pl/~amn/libwebsockets.tgz >
.
> $ tar xvfz libwebsockets.tgz >
.
> $ cd libwebsockets >
.
> $ sudo apt-get install libssl-dev >
.
> $ ./configure >
.
> $ make >
.
> $ sudo make install >
.
> $ sudo ldconfig >