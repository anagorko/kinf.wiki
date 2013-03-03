# Jak robić wcięcia?

Staramy trzymać się [[standardu określonego dla źródeł linuxa|https://www.kernel.org/doc/Documentation/CodingStyle]].

Jedne przykład wyjaśni więcej niż tysiąc słów.

```c++
#include<iostream>
using namespace std;

int main()
{
         int a, b;

         cin >> a >> b;

         if (a < 0 || b < 0) {
                 cout << "Podaj liczby nieujemne." << endl;
                 return -1;
         }

         while (a > 0 && b > 0) {
                   if (a > b) {
                           a = a % b;
                   } else {
                           b = b % a;
                   }
         }

         cout << (a > 0 ? a : b) << endl;

         return 0;
}
```

Wcięcia robimy przy każdym nawiasie otwierającym { i kończymy przy każdym nawiasie zamykającym }. Nawiasy otwierające po deklaracji funkcji piszemy w nowym wierszu, w przeciwnym przypadku - na końcu. Nawiasy zamykające piszemy w nowym wierszu.
