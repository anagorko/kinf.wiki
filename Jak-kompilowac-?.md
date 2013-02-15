$ g++ nazwapliku.cpp -o nazwa_pliku_po_skompilowaniu -I/opt/local/include/ -L/opt/local/lib -lallegro -lallegro_main -lallegro_primitives


Czyli np. 

$ g++ balls.cpp -o balls -I/opt/local/include/ -L/opt/local/lib -lallegro -lallegro_main -lallegro_primitives


Aby go potem uruchomić:

$ ./nazwa_pliku

np.

$ ./balls