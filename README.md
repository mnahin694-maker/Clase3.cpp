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
###Problema 2
- Cree una función que sobrecargue un operador, el cual pueda determinar si dos estructuras ‘Vector’ son iguales.
- Cree una función externa void compareVector(Vector*, Vector*)que reciba parámetros por referencia para realizar la comparación. A su vez, que muestre por terminal los vectores que se comparan y el resultado.
```cpp
#include <iostream>

using namespace std;

struct Vector{
    int x, y;
};

    // Sobrecarga de operador
    Vector operator+(Vector a, Vector b){
        Vector resultado;

        resultado.x = a.x + b.x;
        resultado.y = a.y + b.y;
        return resultado;
    }
    bool operator==(Vector a, Vector b){
        if((a.x==b.x)&&(a.y==b.y)){
            return true;
        }
        else {
            return false;
        }
    }

void compareVector(Vector* a, Vector* b){
    cout<<"Sean los vectores: "<<endl;
    cout<<"Vector a: {"<<a->x<<", "<<a->y<<"}"<<endl;
    cout<<"Vector b: {"<<b->x<<", "<<b->y<<"}"<<endl;
    if (*a==*b){
        cout<<"Son iguales"<<endl;
    }
    else {
        cout<<"Son distintos"<<endl;
    }
}



int main(){
    Vector a={2,3};
    Vector b={1,3};

    Vector c = a + b;
    cout <<"Resultado de suma: " << c.x << "; " << c.y << endl;
    compareVector(&a, &b);

    return 0;
}
```
### Problema 3 
- Agregar sobrecarga de operador para multiplicar un vector por un escalar (un literal), sin importar el orden. A su vez, el producto escalar entre vectores
``` cpp
#include <iostream>

using namespace std;

struct Vector{
    int x, y;
};

// Sobrecarga de operador con funcion externa
Vector operator*(int e, Vector &a){
    Vector resultado;
    resultado.x = e*a.x;
    resultado.y = e*a.y;
    return resultado;
}

Vector operator*(Vector &a, int e){
    return a * e;
}

Vector operator*(Vector&a, Vector&b){
    Vector resultado1;
    resultado1.x = a.x * b.x;
    resultado1.y = a.y * b.y;
    return resultado1;
}

int main(){
    Vector a = {1,2};
    Vector b = {4,5};
    Vector c = 2*b;
    Vector d = a * b;
    cout<<"Vector c: "<< c.x <<", "<<c.y<<endl;
    cout<<"Vector d: "<< d.x <<", "<<d.y<<endl;
    return 0;
}
```
### Problema 4 
- Modifique el ejemplo para poder mostrar un vector con versores fundamentales. Tenga en cuenta todos los casos para poder mostrar adecuadamente, de ser nulo indíquelo textual, solo utilizando cout << v << endl;
  ``` cpp
  #include <iostream>
using namespace std;

struct Vector{
    int x, y;
};
// Sobrecarga de operador con funcion externa
Vector operator+(Vector &a, Vector &b){
    Vector resultado;

    resultado.x = a.x + b.x;
    resultado.y = a.y + b.y;
    return resultado;
}
ostream& operator<<(ostream &miCout, const Vector &rta){
    if((rta.x!=0)&&(rta.y!=0)){
        miCout << rta.x << "i + " << rta.y << "j";
    }
    else{
     if((rta.x!=0)&&(rta.y==0)){
        miCout << rta.x << "i";
    }
    else{
        
     if ((rta.x==0)&&(rta.y!=0)){
        miCout << rta.y << "j";
    }
    else {
        miCout << "Vector nulo";
    }
    }
}
 return miCout;
}
int main(){
    Vector a={2,-5};
    Vector b={-2,5};

    Vector c = a + b;
    cout << "Resultado de suma: " << c << endl;

    return 0;
}
```
### Problema 5
- En base al ejemplo de operador <<, sobre cargue operador >> para que al utilizar cin>> se solicite al usuario componentes en x e y de Vector a y Vector b
``` cpp
#include <iostream>
using namespace std;

struct Vector{
    int x, y;
};
istream& operator>>(istream&Micin, Vector&v){
    cout<<"Ingrese componente en x: ";
    Micin>> v.x;
    cout<<"Ingrese componente en y: ";
    Micin>> v.y;
    return Micin;
}
// Sobrecarga de operador con funcion externa
Vector operator+(Vector &a, Vector &b){
    Vector resultado;

    resultado.x = a.x + b.x;
    resultado.y = a.y + b.y;
    return resultado;
}
ostream& operator<<(ostream &miCout, const Vector &rta){
    miCout <<"(" << rta.x << ", " << rta.y << ")";
    return miCout;
}
int main(){
    Vector a, b;
    cout<<"Ingrese vector A: "<<endl;
    cin >> a;
    cout<<"Ingrese vector B: "<<endl;
    cin >> b;

    Vector c = a + b;
    cout << "Resultado de suma: " << c << endl;

    return 0;
}
```
###Problema 6
- Defina la estructura Paciente con los campos: char nombre[50], int edad, float altura Cree un menú para cargar estos datos de ‘n’ pacientes. ‘n’ es un entero que debe ingresar por terminal. Muestre todos los Pacientes y libere la memoria adecuadamente.

  ``` cpp
  #include <iostream>
using namespace std;
struct Paciente{
    char nombre[50];
    int edad;
    float altura;
};

int main(){
    Paciente* pacientes;
    int n;
    cout<<"Ingrese numeros de pacientes: ";
    cin >> n; 
    pacientes = new Paciente[n];
    for (int i=0; i<n; i++){
        cout<<"Numero del paciente: "<< i+1 <<endl;
        cout<<"Nombre: ";
        cin>> pacientes[i].nombre;
        cout << "Edad: ";
        cin>>pacientes[i].edad;
        cout << "Altura: ";
        cin>>pacientes[i].altura;
    }
    cout<<"Lista"<<endl;
    for (int i=0; i<n; i++){
        cout<<"Numero del paciente:"<< i+1<<endl;
        cout<<"Nombre: "<< pacientes[i].nombre<<endl;
        cout<<"Edad: "<< pacientes[i].edad<<endl;
        cout<<"Altura: "<< pacientes[i].altura<<endl;
    }

    delete[] pacientes;
    pacientes = nullptr;

    return 0;
}
```
###Problema 7
- Modifique el campo nombre de estructuras4.cpp utilizando operador ->
``` cpp
#include <iostream>
#include <string>
using namespace std;

struct Curso{
    string nombre;
    int edad;
    float promedio;
};

int main()
{
    Curso estudiante = {"Carlos", 23, 8.8f};
    Curso *ptr = &estudiante;
    ptr -> nombre = "Felipe";
    ptr->edad = 25;
    ptr->promedio = 9.5f;

    cout << "Modifico con -> :" << endl;
    cout << "Nombre: " << estudiante.nombre << endl;
    cout << "Edad: " << estudiante.edad << endl;
    cout << "Promedio: " << estudiante.promedio << endl;

    return 0;
}
```

