# Sistema Proyecto – Actividad 5: Modelado de Datos con struct y Punteros (LPR 2026)

Modelado de un **sensor del prototipo del Proyecto Integrador Anual** con un `struct` de C++. Los datos se cargan en una función que recibe la dirección de la estructura y usa el operador flecha (`->`).

**E.E.S.T. N.° 1 "Eduardo Ader" – Vicente López** · Laboratorio de Programación 5° 3° · Prof. Mansilla Muñoz York E.

## Estudiante

Ian Quiroga – 5.º 3.ª

Cuenta de GitHub: [pachusUwu](https://github.com/pachusUwu) · Nombre visible: **IanQuiroga**

Repositorio en GitLab: https://gitlab.com/pachusUwu/sistemaproyecto.git

## Modelo

```cpp
struct EntidadProyecto {
    int   id;
    char  nombre[50];
    float metrica;
};
void cargarDatos(EntidadProyecto* ptr);   // ptr->id, ptr->nombre, ptr->metrica
```

## Compilar y ejecutar

Todos los comandos se escriben en la terminal integrada de Visual Studio Code (**Ctrl + Ñ**), con la carpeta `sistemaproyecto` abierta en VS Code. No se usa CMD, PowerShell ni MSYS2 por fuera de VS Code.

```powershell
g++ src/main.cpp -o src/sistemaproyecto.exe
.\src\sistemaproyecto.exe
```

## Ramas

- `main` – versiones estables
- `development` – desarrollo diario; se integra a `main` con merge.

## Documentación

- [Informe APA v7](docs/InformeEEST1_LPR2026_ACT05_QuirogaIan_v1.0.0.pdf)
- [Manual del programador (md)](docs/manuales/manual_programador_v1.0.0.md) · [pdf](docs/manuales/manual_programador_v1.0.0.pdf)
