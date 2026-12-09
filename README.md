# Clase 3
### Problema 1
Sobrecargar la función suma para que acepte tipo (float, float), donde se realiza la operación (a*b+b). -Muestre por terminal cual suma() utilizo, para cada caso, por ejemplo:
> [INFO] suma de (int, int)
> [INFO] suma de (float, float)
``` cpp
#include <iostream>
using namespace std;

double suma(int , int);
double suma(double , int);
double suma (float, float);

int main()
{
    cout << "Suma 1: " << suma(2, 3) << endl;
    cout << "Suma 2: " << suma(5.2, 1) << endl;
    cout << "Sema 3: " << suma (5.5f, 0.2f) << endl;
    
    
    return 0;
}

double suma(int a, int b){
    cout<<"[INFO] suma de (int, int)"<<endl;
    return (a+b)*2.5;
}

double suma(double a, int b){
    cout<<"[INFO] suma de (double, int)"<<endl;
    return a+b;
}
double suma(float a, float b){
    cout<<"[INFO] suma de (float, float)"<<endl;
    return a*b+b;
}
```
