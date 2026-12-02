# Voltio - Lenguaje de Dominio Especifico para Circuitos Electricos

Voltio es un DSL disenado para el calculo, verificacion dimensional y dimensionamiento de circuitos electricos e instalaciones energeticas. Posee tipos nativos con magnitudes fisicas (`voltaje<V>`, `corriente<A>`, `potencia<W|KW>`, `resistencia<OHM>`, `energia<KWH>`, `tiempo<H|S>`) que permiten al compilador validar la Ley de Ohm, la Ley de Potencia y el consumo energetico en tiempo de compilacion, simplificando el codigo hacia **LLVM IR** nativo.

Proyecto del curso Teoria de Compiladores (1ACC0218), UPC, ciclo 2026-2.

## VIDEO DEMO

https://github.com/user-attachments/assets/42e4988f-67b7-42a4-bb61-44e2500decfa

Link Youtube: https://youtu.be/V7zlCoRz0Qk

## Estado del Proyecto (Hito 2 / Hito 3)
- Gramatica en forma estandar BNF pura (`grammar/Voltio.g4`, 110 producciones sin `?`, `*`, `+` ni subreglas agrupadas).
- Analizador lexico y sintactico en ANTLR4 (`src/generated/`).
- 28 derivaciones mas a la izquierda verificadas sin ambiguedad (`docs/anexo_derivaciones.md`).
- Analizador semantico completo con tabla de simbolos por ambitos y 13 errores formales (`SEM-01` a `SEM-13`).
- Generacion de codigo intermedio **LLVM IR** completo (variables globales/locales, `regla`, `si`, `mientras`, `para`, `mod`, `+=`/`-=`, `mostrar`/`leer`) ejecutable con `lli`, `clang` o MCJIT (`--ejecutar`).
- Suite de pruebas automatizadas con `unittest` cubriendo las 4 fases (LEX, SIN, SEM y ejecucion LLVM IR).

## Estructura del Proyecto
```text
Voltio/
├── grammar/Voltio.g4           # Gramatica formal BNF pura (ANTLR4)
├── src/
│   ├── generated/              # Lexer, Parser y Visitor generados por ANTLR4
│   ├── errores.py              # Manejo de errores LEX, SIN, SEM y GEN
│   ├── ast_voltio.py           # Definicion de tipos fisicos y nodos AST
│   ├── constructor_ast.py      # Construccion del AST desde Parse Tree
│   ├── semantico.py            # Tabla de simbolos y 13 errores semanticos
│   ├── generador_llvm.py       # Generador de codigo intermedio LLVM IR
│   └── voltio.py               # Driver CLI del compilador
├── scripts/                    # Verificador BNF y generador de derivaciones
├── tests/                      # Suite unittest (4 fases + 13 errores SEM)
├── ejemplos/                   # Ejemplos E2E (.vo y .ll)
└── docs/                       # Anexo de 28 derivaciones formales
```

## Requisitos
- Python 3.10+
- `antlr4-python3-runtime` (4.13.1 o 4.13.2)
- `llvmlite`
- LLVM (`lli`) y `clang` (opcional, para ejecucion/compilacion nativa en Linux)

## Comandos Principales
- Verificar gramatica BNF pura: `python3 scripts/verificar_gramatica.py`
- Generar y validar 28 derivaciones: `python3 scripts/derivaciones.py`
- Ejecutar suite completa de pruebas: `python3 -m unittest discover -s tests -v`
- Compilar a LLVM IR y ejecutar via JIT:
  - `python3 src/voltio.py ejemplos/dimensionamiento.vo --llvm --ejecutar`
  - `python3 src/voltio.py ejemplos/circuito_residencial.vo --llvm --ejecutar`
- Ejecutar en Linux con LLVM (`lli`) o binario nativo (`clang`):
  - `lli ejemplos/circuito_residencial.ll`
  - `clang ejemplos/circuito_residencial.ll -o circuito && ./circuito`
- Probar deteccion de errores semanticos:
  - `python3 src/voltio.py ejemplos/errores_demo.vo`
