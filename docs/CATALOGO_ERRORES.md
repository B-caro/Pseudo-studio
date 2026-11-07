# Catálogo de errores y excepciones — Pseudo / Studio

Todos los diagnósticos del compilador usan un código propio con el prefijo `PS` y un bloque por fase. El código identifica el error de forma estable en la API, la interfaz, la exportación `.txt` y las pruebas; el mensaje y la sugerencia se redactan en español para cada ocurrencia.

Formato: `PS-<BLOQUE>-<NN>`, donde el bloque es `LEX` (análisis léxico), `SIN` (análisis sintáctico), `SEM` (análisis semántico), `GEN` (generación) o `EJE` (ejecución).

## Errores de análisis

| Código | Nombre | Fase | Se produce cuando |
|---|---|---|---|
| `PS-LEX-01` | Carácter fuera de la gramática | léxica | Aparece un carácter que no pertenece a ningún token admitido. |
| `PS-LEX-02` | Número no finito | léxica | El literal numérico no puede representarse como decimal finito. |
| `PS-LEX-03` | Escape inválido | léxica | Dentro de una cadena se usa una secuencia de escape no documentada. |
| `PS-LEX-04` | Cadena sin cierre | léxica | Falta la comilla doble final en la misma línea. |
| `PS-SIN-01` | Token inesperado | sintáctica | El token encontrado no inicia ni continúa una sentencia válida. |
| `PS-SIN-02` | Asignación esperada | sintáctica | Tras un nombre se esperaba `=` o una llamada a función. |
| `PS-SIN-03` | Expresión esperada | sintáctica | Falta el valor u operando de una expresión. |
| `PS-SIN-04` | Fin de sentencia esperado | sintáctica | Hay más de una sentencia en la misma línea o falta el salto de línea. |
| `PS-SIN-05` | Bloque sin cierre | sintáctica | Falta el terminador del bloque abierto (`FinSi`, `FinPara`, `FinMientras` o `FinFuncion`). |
| `PS-SEM-01` | Identificador no definido | semántica | Se lee una variable que no existe en el ámbito actual ni en los superiores. |
| `PS-SEM-02` | Variable no inicializada | semántica | Se lee una variable o posición de arreglo antes de asignarle un valor. |
| `PS-SEM-03` | Tipo incompatible | semántica | Se combinan o asignan número, texto, booleano y arreglo sin compatibilidad. |
| `PS-SEM-04` | Función no definida | semántica | Se llama una función que no fue declarada. |
| `PS-SEM-05` | Aridad incorrecta | semántica | La llamada pasa una cantidad de argumentos distinta de la declarada. |
| `PS-SEM-06` | Función duplicada | semántica | Dos definiciones comparten el mismo nombre de función. |
| `PS-SEM-07` | Retorno fuera de función | semántica | `Retornar` aparece en el programa principal. |
| `PS-SEM-08` | Asignación a función | semántica | El nombre de una función se usa como variable de asignación. |
| `PS-SEM-09` | Valor esperado | semántica | El nombre de la función se usa sin paréntesis ni argumentos. |
| `PS-SEM-10` | Dimensión inválida | semántica | `Dimension` recibe un tamaño que no es un entero positivo y seguro. |
| `PS-SEM-11` | Paso inválido | semántica | Un `Para` declara paso cero de forma constante. |
| `PS-SEM-12` | División constante entre cero | semántica | El divisor es un valor constante igual a cero. |
| `PS-GEN-01` | Generación bloqueada | generación | Se intenta generar código desde un AST con diagnósticos o hacia un destino desconocido. |

## Errores de ejecución

| Código | Nombre | Se produce cuando |
|---|---|---|
| `PS-EJE-01` | Falta de entrada | El programa lee y no quedan datos en la entrada estándar. |
| `PS-EJE-02` | Entrada numérica inválida | El dato leído no es un número decimal finito. |
| `PS-EJE-03` | Resultado no finito | Una operación produce `NaN` o infinito. |
| `PS-EJE-04` | Entero no seguro | Un índice o tamaño excede el rango entero seguro. |
| `PS-EJE-05` | Dimensión inválida | `Dimension` recibe en ejecución un tamaño menor o igual a cero. |
| `PS-EJE-06` | Índice fuera de rango | Se accede a una posición fuera de `1..n`. |
| `PS-EJE-07` | Elemento sin inicializar | Se lee una posición de arreglo que aún no tiene valor. |
| `PS-EJE-08` | División entre cero | El divisor vale cero durante la ejecución. |
| `PS-EJE-09` | Paso cero | Un `Para` calcula paso cero en ejecución. |
| `PS-EJE-10` | Error interno del runtime | Una excepción no controlada del programa traducido. |
| `PS-EJE-11` | Error de ejecución | El proceso termina con fallo sin un código específico. |
| `PS-EJE-12` | Tiempo agotado | La ejecución supera el límite de tiempo de cálculo. |
| `PS-EJE-13` | Memoria agotada | El contenedor alcanza el límite de memoria. |
| `PS-EJE-14` | Ejecución cancelada | El usuario o la desconexión cancelan la sesión. |
| `PS-EJE-15` | Salida excesiva | La salida supera el límite configurado. |
| `PS-EJE-16` | Sandbox no disponible | El runner OCI no está verificado o no responde. |
| `PS-EJE-17` | Límite de concurrencia | Se intenta ejecutar más sesiones de las permitidas. |
| `PS-EJE-18` | Runner no disponible | El canal interactivo no puede iniciar la ejecución. |
| `PS-EJE-19` | Ejecución no activa | Se intenta cancelar una ejecución que ya terminó o no existe. |
| `PS-EJE-20` | Sesión cerrada | Se envía entrada a una sesión interactiva terminada. |
| `PS-EJE-21` | Identificador de ejecución inválido | El `run_id` no cumple el formato permitido. |

## Excepciones internas

| Excepción | Módulo | Uso |
|---|---|---|
| `PseudoParseFailure` | `backend/compiler/parser.py` | Señal interna de recuperación sintáctica; no se expone en la API. |
| `PseudoGenerationError` | `backend/generators/codegen.py` | Generación pedida sin AST validado o con destino desconocido. |
| `PseudoRunnerUnavailable` | `backend/runtime/runner.py` | Sandbox OCI no verificado o daemon no disponible. |
| `PseudoRunnerBusy` | `backend/runtime/runner.py` | Cuota de ejecuciones concurrentes agotada. |
| `PseudoProjectNotFound` | `backend/projects/store.py` | Proyecto inexistente en SQLite. |
| `PseudoProjectConflict` | `backend/projects/store.py` | Conflicto de versión al guardar un proyecto. |
| `__ps_PseudoError` | código generado (Python/JavaScript) | Excepción controlada del programa traducido; se serializa como `PSEUDO_RUNTIME_ERROR` en stderr. |

## Dónde se comprueban

- `backend/tests/test_lexer.py`, `test_parser.py`, `test_semantic.py` y `test_language_conformance.py` fijan código, fase y span de cada familia.
- `backend/tests/test_extended_cases.py` y `examples/extended/cases.json` cubren los negativos y los fallos de ejecución en ambos destinos.
- `docs/NEGATIVE_TEST_MATRIX.md` relaciona los casos N-01..N-12 con su código y su prueba.
- La interfaz muestra `código · fase`, el mensaje y la sugerencia; la exportación `diagnostics-txt` conserva el mismo código.
