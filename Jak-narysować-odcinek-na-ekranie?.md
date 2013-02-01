```c++
#include<allegro.h>
int main()
{ 
allegro_init();
install_keyboard();
set_color_depth(24);
set_gfx_mode( GFX_AUTODETECT, xs, ys, 0, 0);
line( screen, 10, 50, 110, 150, makecol( 225, 0, 225 ) );
}END_OF_MAIN();
```