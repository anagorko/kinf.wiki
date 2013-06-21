Właściwą metodą jest pobranie najnowszych źródeł ze strony libwebsockets.org, ale w tej chwili tamten serwer odrzuca połączenia. Dlatego jest metoda tymczasowa:

> $ wget http://www.mimuw.edu.pl/~amn/libwebsockets.tgz >
następnie:
> $ tar xvfz libwebsockets.tgz 
następnie:
> $ cd libwebsockets
następnie:
> $ sudo apt-get install libssl-dev
następnie:
> $ ./configure
następnie:
> $ make
następnie:
> $ sudo make install
następnie:
> $ sudo ldconfig