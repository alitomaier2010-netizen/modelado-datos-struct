# Sistema Proyecto — Modelado de datos con struct y punteros

**Actividad 5 — Modelado de datos con estructuras (struct) y punteros** · Laboratorio de Programación · 5.º 3.ª A-B · E.E.S.T. N.º 1 «Eduardo Ader»

Modelo en C++ de una entidad del mundo real (por ejemplo un sensor o módulo de hardware) mediante un
`struct EntidadProyecto { int id; char nombre[50]; float metrica; }`. Los datos se cargan en una función
que recibe la **dirección** de la estructura (`EntidadProyecto*`) y accede a sus miembros con el
**operador flecha** (`->`), evitando copias en la RAM.

- Estudiante: **Alexis Maier**
- Integrantes del grupo: Alexis Maier (individual)

## Datos institucionales

- **Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López
- **Curso:** 5.º 3.ª A-B
- **Materia:** Laboratorio de Programación (LPR)
- **Profesor:** Prof. York
- **Actividad:** 5 — Modelado de datos con struct y punteros

## Presentación de la Actividad

Modelo en C++ de una entidad mediante struct EntidadProyecto, cargada por una función que recibe su dirección y accede a los campos con el operador flecha.

## Integrantes y roles

| Integrante | Rol / tarea asignada | Aporte individual |
|---|---|---|
| Alexis Maier | Modelado del struct, pasaje por referencia, manuales, pruebas e informe | [modelado-datos-struct](https://github.com/alitomaier2010-netizen/modelado-datos-struct) |

## Requisitos e instalación

1. **Git** instalado para clonar el repositorio.
2. **Editor de código** (VS Code con extensiones de C/C++, o Visual Studio Community).
3. **Compilador g++** (MinGW-w64 / MSYS2) agregado al `PATH` del sistema.
4. Clonar y situarse en el directorio:

```bash
git clone https://github.com/alitomaier2010-netizen/modelado-datos-struct.git
cd modelado-datos-struct
```

## Estructura

```
sistemaproyecto/
├── .gitignore
├── LICENSE
├── README.md
├── capturas/
│   └── ejecucion_struct.png
├── docs/
│   ├── InformeEEST1_LPR2026_ACT05_G03_v1.0.0.pdf
│   └── manuales/
│       ├── manual_programador_v1.0.0.md
│       └── manual_programador_v1.0.0.pdf
└── src/
    └── main.cpp
```

## Compilar y ejecutar (PowerShell)

```
g++ src/main.cpp -o src/sistemaproyecto.exe
.\src\sistemaproyecto.exe
```
