```c++
int a = 2;
for( int i = 0; i < n - 1 ; i ++){
    a = a * a;
    a = a % 10;
}
cout<< a;
```