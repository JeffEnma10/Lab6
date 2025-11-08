#include <iostream>
#include <fstream>
#include <string>
using namespace std;

struct Estudiante {
    string nombre;
    int edad;
    float calificacion;
    string direccion;
};

Estudiante estudiantes[20];
int total = 0;

void ingresar() {
    cout << "Nombre: ";
    cin >> estudiantes[total].nombre;

    cout << "Edad: ";
    cin >> estudiantes[total].edad;

    cout << "Calificacion: ";
    cin >> estudiantes[total].calificacion;

    cout << "Direccion (una sola palabra): ";
    cin >> estudiantes[total].direccion;

    total++;
    cout << "Estudiante agregado!\n";
}

void mostrar() {
    cout << "\n--- LISTA DE ESTUDIANTES ---\n";
    for (int i = 0; i < total; i++) {
        cout << estudiantes[i].nombre << " - "
             << estudiantes[i].edad << " años - "
             << "Nota: " << estudiantes[i].calificacion << " - "
             << "Dir: " << estudiantes[i].direccion << endl;
    }
}

void buscar() {
    string nombreBuscado;
    cout << "Nombre a buscar: ";
    cin >> nombreBuscado;

    for (int i = 0; i < total; i++) {
        if (estudiantes[i].nombre == nombreBuscado) {
            cout << "\nEncontrado:\n";
            cout << estudiantes[i].nombre << " - "
                 << estudiantes[i].edad << " años - "
                 << "Nota: " << estudiantes[i].calificacion << " - "
                 << "Dir: " << estudiantes[i].direccion << endl;
            return;
        }
    }

    cout << "No encontrado.\n";
}

void modificar() {
    string nombreMod;
    cout << "Nombre del estudiante a modificar: ";
    cin >> nombreMod;

    for (int i = 0; i < total; i++) {
        if (estudiantes[i].nombre == nombreMod) {
            cout << "Nuevo nombre: ";
            cin >> estudiantes[i].nombre;

            cout << "Nueva edad: ";
            cin >> estudiantes[i].edad;

            cout << "Nueva calificacion: ";
            cin >> estudiantes[i].calificacion;

            cout << "Nueva direccion: ";
            cin >> estudiantes[i].direccion;

            cout << "Datos actualizados!\n";
            return;
        }
    }

    cout << "Estudiante no encontrado.\n";
}

void guardar() {
    ofstream archivo("estudiantes.txt");
    archivo << total << endl;

    for (int i = 0; i < total; i++) {
        archivo << estudiantes[i].nombre << " "
                << estudiantes[i].edad << " "
                << estudiantes[i].calificacion << " "
                << estudiantes[i].direccion << endl;
    }

    archivo.close();
}

void cargar() {
    ifstream archivo("estudiantes.txt");

    if (archivo.is_open()) {
        archivo >> total;
        for (int i = 0; i < total; i++) {
            archivo >> estudiantes[i].nombre
                    >> estudiantes[i].edad
                    >> estudiantes[i].calificacion
                    >> estudiantes[i].direccion;
        }
        archivo.close();
    }
}

int main() {
    cargar();
    int op;

    do {
        cout << "\n1. Ingresar estudiante\n";
        cout << "2. Mostrar estudiantes\n";
        cout << "3. Buscar estudiante\n";
        cout << "4. Modificar estudiante\n";
        cout << "5. Salir\n";
        cin >> op;

        if (op == 1) ingresar();
        else if (op == 2) mostrar();
        else if (op == 3) buscar();
        else if (op == 4) modificar();
        else if (op == 5) { guardar(); break; }

    } while (true);

    return 0;
}
