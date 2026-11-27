# Manual del Programador — Sistema Proyecto v1.0.0

**Actividad 5 · LPR 5.º 3.ª A-B · Autor: Alexis Maier**

## 1. Propósito

Documentar cómo está modelada en C++ la entidad `EntidadProyecto` y cómo se manipulan sus miembros
a través de un puntero con el operador flecha (`->`).

## 2. Requisitos

- Compilador `g++` (MinGW-w64 / MSYS2) con soporte de C++11 o superior.
- Windows 10/11 con PowerShell, o cualquier terminal.

## 3. Estructura de datos

```
struct EntidadProyecto {
   int id;            // identificador numérico
   char nombre[50];   // nombre o descripción (cadena de hasta 49 caracteres)
   float metrica;     // lectura de sensor, consumo, avance, etc.
};
```

Un `struct` agrupa variables de distintos tipos (heterogeneidad) en bloques contiguos de memoria bajo
una misma entidad lógica. Esto evita declarar `id1`, `nombre1`, `metrica1`, `id2`, ... sueltas.

## 4. Funciones

- `void cargarDatos(EntidadProyecto* ptr)`: recibe la dirección de la estructura, pide cada dato por
  teclado y lo guarda con `ptr->id`, `cin.getline(ptr->nombre, 50)` y `ptr->metrica`.
- `main()`: crea `miEntidad` en el stack, llama a `cargarDatos(&miEntidad)` y muestra los datos
  verificados junto con su dirección hexadecimal en la RAM (`&miEntidad`).

## 5. Operador flecha y pasaje por referencia

- `ptr->id` equivale a `(*ptr).id`: desreferencia el puntero y accede al campo.
- Con un puntero no se puede usar `ptr.id`, porque el punto solo funciona sobre objetos, no sobre direcciones.
- Pasar `&miEntidad` envía solo la dirección (8 bytes en 64 bits) y modifica el original; pasar el struct
  por valor copiaría los 60 bytes de la estructura en cada llamada.

## 6. Buffer de entrada

Después de `cin >> ptr->id` queda un salto de línea (`\n`) en el buffer. Si no se usa `cin.ignore()`,
el siguiente `getline` lo lee como una línea vacía y se saltea el ingreso del nombre.

## 7. Compilación y ejecución

```
g++ src/main.cpp -o src/sistemaproyecto.exe
.\src\sistemaproyecto.exe
```

## 8. Control de versiones

Versión del documento: v1.0.0 (baseline). Código y capturas en la rama `modelado-datos-struct`.

## 9. Control de versiones y changelog

| Versión | Fecha | Cambio principal |
|---|---|---|
| v1.0.0 | 2026-11-18 | Versión baseline: struct, cargarDatos, impresión de dirección y manual. |

La carpeta de trabajo se versionó en la rama `modelado-datos-struct`; el repositorio actual conserva ese historial en `main`.

## 10. Arquitectura del sistema y entorno de desarrollo

- **Lenguaje:** C++11 o superior.
- **Compilador:** GCC (g++) verificado con `g++ --version`; las versiones MinGW-w64 / MSYS2 son compatibles.
- **IDE / editor:** Visual Studio Code con la extensión C/C++, o Visual Studio Community.
- **Terminal:** PowerShell en Windows 10/11 (también funciona en cmd o bash).
- **Arquitectura:** una sola unidad de compilación (`src/main.cpp`) con el `struct`, la función `cargarDatos(EntidadProyecto* ptr)` y `main()`.

Árbol de directorios:

```
modelado-datos-struct/
├── .gitignore
├── LICENSE
├── README.md
├── capturas/
├── docs/
│   ├── InformeEEST1_LPR2026_ACT05_G03_v1.0.0.pdf
│   └── manuales/
│       ├── manual_programador_v1.0.0.md
│       └── manual_programador_v1.0.0.pdf
└── src/
    └── main.cpp
```

## 11. Descripción línea por línea de cargarDatos

**Propósito:** cargar los tres campos de la entidad desde teclado, escribiendo directamente en la estructura original.

**Firma:** `void cargarDatos(EntidadProyecto* ptr)`

| Parte del código | Mecánica |
|---|---|
| `cout << "ID: "; cin >> ptr->id;` | Lee el entero y lo guarda en el campo `id` del struct apuntado. |
| `cin.ignore(...)` | Descarta el salto de línea que quedó en el buffer después de `cin >>`, para que `getline` no lea una línea vacía. |
| `cout << "Nombre: "; cin.getline(ptr->nombre, 50);` | Lee hasta 49 caracteres incluyendo espacios y los guarda en el array `nombre`. |
| `cout << "Métrica: "; cin >> ptr->metrica;` | Lee el valor float y lo guarda en `metrica`. |

## 12. Diagnóstico de errores frecuentes

1. **`g++ no se reconoce como comando`:** el compilador no está en el `PATH`. Instalar MinGW-w64/MSYS2 y agregar la carpeta `bin` (por ejemplo `C:\msys64\mingw64\bin`) a la variable de entorno `PATH`, luego reiniciar la terminal.
2. **Error de llave faltante (`expected '}'`):** revisar el cierre del `struct` y de cada función; cada `{` debe tener su `}` antes de la siguiente declaración.
3. **`getline` se saltea el nombre:** significa que no se llamó a `cin.ignore()` después de `cin >> ptr->id`; el `\n` pendiente se consume como línea vacía.

## 13. Referencias

- Kernighan, B. W. & Ritchie, D. M. (1988). *The C Programming Language* (2.ª ed.). Prentice Hall.
- Stroustrup, B. (2013). *The C++ Programming Language* (4.ª ed.). Addison-Wesley.
- cplusplus.com. *Pointers and structures*. https://cplusplus.com/doc/tutorial/structures/
