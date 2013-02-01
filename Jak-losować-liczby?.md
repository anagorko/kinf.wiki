```c++
#include <time.h>
#include <stdlib.h>
#include <unistd.h>

random() % 333
```

  losuje liczbę od 0 do 332. Zmień 333 na inną wartość, by uzyskać inny przedział. Jeżeli chcesz, żeby losowane liczby były inne przy każdym uruchomieniu programu, wpisz na początku funkcji main instrukcję

```c++
srandom(time(NULL)+getpid())
```

  

