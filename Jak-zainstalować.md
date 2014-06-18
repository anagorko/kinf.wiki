Na podstawie: http://git.libwebsockets.org/cgi-bin/cgit/libwebsockets/tree/README.build

> $ git clone git://git.libwebsockets.org/libwebsockets

> $ cd libwebsockets

> $ mkdir build

> $ cd build

w tym momencie, jeżeli nie posiadasz biblioteki OpenSSL, powinieneś ją doinstalować:

> $ sudo apt-get install libssl-dev

i kontynuujemy instalację websockets...

> $ cmake .. -DCMAKE_INSTALL_PREFIX:PATH=/usr

> $ make

> $ sudo make install

> $ sudo ldconfig