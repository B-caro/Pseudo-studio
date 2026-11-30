# Extended compiler and runtime acceptance

Generated: `2026-11-07T05:08:57.385658+00:00`
Result: **54/54 checks passed**.

The original A–E fixtures are unchanged. These additional programs exercise more combinations of the public language grammar.

## Environment

- OCI isolation boundary: `rootless-oci`
- Python runtime: `3.12.14`
- Node runtime: `v22.22.2`

## Valid programs in both runtimes

| Program / case | Target | Input lines | Status | Exit | Duration ms | Exact stdout | stderr | Source SHA-256 | Artifact SHA-256 |
|---|---|---|---|---:|---:|---|---|---|---|
| X01-recursion-forward-call / factorial-6 | python | `["factorial", "6"]` | completed | 0 | 169.10 | expected `Factorial de 6 = 720\n`, actual `Factorial de 6 = 720\n` | `` | `7ab62e0e70ac7c51fba47819bb28bad23cbb1eba2d2f603ce27136bed98b3e7f` | `7eda127d6af47fcad22f42e0b45adb6f4ecc1be40fb8ee73c8a0d39536369823` |
| X01-recursion-forward-call / factorial-6 | javascript | `["factorial", "6"]` | completed | 0 | 135.47 | expected `Factorial de 6 = 720\n`, actual `Factorial de 6 = 720\n` | `` | `7ab62e0e70ac7c51fba47819bb28bad23cbb1eba2d2f603ce27136bed98b3e7f` | `e33aef4b8843b33c0150ff714cce956b011e951858d202465b8e854a997e7966` |
| X01-recursion-forward-call / factorial-base-0 | python | `["factorial", "0"]` | completed | 0 | 165.96 | expected `Factorial de 0 = 1\n`, actual `Factorial de 0 = 1\n` | `` | `7ab62e0e70ac7c51fba47819bb28bad23cbb1eba2d2f603ce27136bed98b3e7f` | `7eda127d6af47fcad22f42e0b45adb6f4ecc1be40fb8ee73c8a0d39536369823` |
| X01-recursion-forward-call / factorial-base-0 | javascript | `["factorial", "0"]` | completed | 0 | 133.53 | expected `Factorial de 0 = 1\n`, actual `Factorial de 0 = 1\n` | `` | `7ab62e0e70ac7c51fba47819bb28bad23cbb1eba2d2f603ce27136bed98b3e7f` | `e33aef4b8843b33c0150ff714cce956b011e951858d202465b8e854a997e7966` |
| X01-recursion-forward-call / guard-rejects-mode | python | `["otro", "4"]` | completed | 0 | 162.27 | expected `Entrada no válida\n`, actual `Entrada no válida\n` | `` | `7ab62e0e70ac7c51fba47819bb28bad23cbb1eba2d2f603ce27136bed98b3e7f` | `7eda127d6af47fcad22f42e0b45adb6f4ecc1be40fb8ee73c8a0d39536369823` |
| X01-recursion-forward-call / guard-rejects-mode | javascript | `["otro", "4"]` | completed | 0 | 127.75 | expected `Entrada no válida\n`, actual `Entrada no válida\n` | `` | `7ab62e0e70ac7c51fba47819bb28bad23cbb1eba2d2f603ce27136bed98b3e7f` | `e33aef4b8843b33c0150ff714cce956b011e951858d202465b8e854a997e7966` |
| X02-arrays-and-loops / positive-even-count | python | `["4", "-4", "4", "-2", "10"]` | completed | 0 | 169.50 | expected `Promedio=2\nMayor=10\nPares positivos=2\n`, actual `Promedio=2\nMayor=10\nPares positivos=2\n` | `` | `20b7cb6d9dc9f10225fec06725cfa87aed6901a410d411a92be053201038b15f` | `bb75dcc0bc7aa21ae2158d9219adf1cc5d7b91e25d848c400f0bfb697fc0ca37` |
| X02-arrays-and-loops / positive-even-count | javascript | `["4", "-4", "4", "-2", "10"]` | completed | 0 | 134.83 | expected `Promedio=2\nMayor=10\nPares positivos=2\n`, actual `Promedio=2\nMayor=10\nPares positivos=2\n` | `` | `20b7cb6d9dc9f10225fec06725cfa87aed6901a410d411a92be053201038b15f` | `ae041d72ec4c7fe46d4ce0619336ffe1506b3995f829d1d4cd2d3a78de88b842` |
| X02-arrays-and-loops / negative-fractional-average | python | `["3", "-8", "-3", "-2"]` | completed | 0 | 164.26 | expected `Promedio=-4.33333333333333\nMayor=-2\nPares positivos=0\n`, actual `Promedio=-4.33333333333333\nMayor=-2\nPares positivos=0\n` | `` | `20b7cb6d9dc9f10225fec06725cfa87aed6901a410d411a92be053201038b15f` | `bb75dcc0bc7aa21ae2158d9219adf1cc5d7b91e25d848c400f0bfb697fc0ca37` |
| X02-arrays-and-loops / negative-fractional-average | javascript | `["3", "-8", "-3", "-2"]` | completed | 0 | 133.08 | expected `Promedio=-4.33333333333333\nMayor=-2\nPares positivos=0\n`, actual `Promedio=-4.33333333333333\nMayor=-2\nPares positivos=0\n` | `` | `20b7cb6d9dc9f10225fec06725cfa87aed6901a410d411a92be053201038b15f` | `ae041d72ec4c7fe46d4ce0619336ffe1506b3995f829d1d4cd2d3a78de88b842` |
| X02-step-direction-inclusive-loop / auto-descending-inclusive | python | `["5", "1"]` | completed | 0 | 171.57 | expected `Suma inclusiva=15\n`, actual `Suma inclusiva=15\n` | `` | `08ee791239751e25c06e613175719e25840393d756cb4daf148ada44179b213d` | `6e8ca59e3a42dcd02d447baae356734f15336e03277c7cf104c7a35a7862a05e` |
| X02-step-direction-inclusive-loop / auto-descending-inclusive | javascript | `["5", "1"]` | completed | 0 | 132.75 | expected `Suma inclusiva=15\n`, actual `Suma inclusiva=15\n` | `` | `08ee791239751e25c06e613175719e25840393d756cb4daf148ada44179b213d` | `47581b3e84fa2aafa05343447cc3957cf7b085dd0830b8b509630bcd084b6bab` |
| X02-step-direction-inclusive-loop / auto-ascending-inclusive | python | `["1", "5"]` | completed | 0 | 167.53 | expected `Suma inclusiva=15\n`, actual `Suma inclusiva=15\n` | `` | `08ee791239751e25c06e613175719e25840393d756cb4daf148ada44179b213d` | `6e8ca59e3a42dcd02d447baae356734f15336e03277c7cf104c7a35a7862a05e` |
| X02-step-direction-inclusive-loop / auto-ascending-inclusive | javascript | `["1", "5"]` | completed | 0 | 137.61 | expected `Suma inclusiva=15\n`, actual `Suma inclusiva=15\n` | `` | `08ee791239751e25c06e613175719e25840393d756cb4daf148ada44179b213d` | `47581b3e84fa2aafa05343447cc3957cf7b085dd0830b8b509630bcd084b6bab` |
| X02-step-direction-inclusive-loop / auto-single-iteration | python | `["3", "3"]` | completed | 0 | 167.44 | expected `Suma inclusiva=3\n`, actual `Suma inclusiva=3\n` | `` | `08ee791239751e25c06e613175719e25840393d756cb4daf148ada44179b213d` | `6e8ca59e3a42dcd02d447baae356734f15336e03277c7cf104c7a35a7862a05e` |
| X02-step-direction-inclusive-loop / auto-single-iteration | javascript | `["3", "3"]` | completed | 0 | 148.36 | expected `Suma inclusiva=3\n`, actual `Suma inclusiva=3\n` | `` | `08ee791239751e25c06e613175719e25840393d756cb4daf148ada44179b213d` | `47581b3e84fa2aafa05343447cc3957cf7b085dd0830b8b509630bcd084b6bab` |
| X03-unicode-nested-logic / unicode-and-precedence | python | `["área", "3"]` | completed | 0 | 235.12 | expected `Etiqueta: área / suma: 17\n`, actual `Etiqueta: área / suma: 17\n` | `` | `d75d0be8c1fdd21dc4fab3b0ad207041c26fc3286ec390d7ca4da8894b56ea34` | `3d246381e9d7cc63f2261c533f8f76f9a88b420a5a86c8f61da9304da1183155` |
| X03-unicode-nested-logic / unicode-and-precedence | javascript | `["área", "3"]` | completed | 0 | 142.94 | expected `Etiqueta: área / suma: 17\n`, actual `Etiqueta: área / suma: 17\n` | `` | `d75d0be8c1fdd21dc4fab3b0ad207041c26fc3286ec390d7ca4da8894b56ea34` | `c97a5aed6f101fb007ceed8ab9b8211231c66ef9ae5d803ab1ed502251763a3d` |
| X03-unicode-nested-logic / nested-loop-else-path | python | `["otro", "2"]` | completed | 0 | 164.72 | expected `Etiqueta: otro / suma: 10\n`, actual `Etiqueta: otro / suma: 10\n` | `` | `d75d0be8c1fdd21dc4fab3b0ad207041c26fc3286ec390d7ca4da8894b56ea34` | `3d246381e9d7cc63f2261c533f8f76f9a88b420a5a86c8f61da9304da1183155` |
| X03-unicode-nested-logic / nested-loop-else-path | javascript | `["otro", "2"]` | completed | 0 | 133.19 | expected `Etiqueta: otro / suma: 10\n`, actual `Etiqueta: otro / suma: 10\n` | `` | `d75d0be8c1fdd21dc4fab3b0ad207041c26fc3286ec390d7ca4da8894b56ea34` | `c97a5aed6f101fb007ceed8ab9b8211231c66ef9ae5d803ab1ed502251763a3d` |
| X04-strings-functions-scopes / string-and-even-result | python | `["Ada", "5"]` | completed | 0 | 164.15 | expected `Hola, Ada\nMitad=7\n`, actual `Hola, Ada\nMitad=7\n` | `` | `a10437b6260dff988466937880d53a9f36bb608bfc414d5d52422d0c768f0569` | `f34fbdf91420031e41ba5eb16fad7f71503a160b0f36371e2c03d72ae907ca6d` |
| X04-strings-functions-scopes / string-and-even-result | javascript | `["Ada", "5"]` | completed | 0 | 139.26 | expected `Hola, Ada\nMitad=7\n`, actual `Hola, Ada\nMitad=7\n` | `` | `a10437b6260dff988466937880d53a9f36bb608bfc414d5d52422d0c768f0569` | `21becd8dd2c6b0168f760fbcc0765819d88df0333a774bf02f80b89271101411` |
| X04-strings-functions-scopes / empty-string-and-odd-result | python | `["", "4"]` | completed | 0 | 171.02 | expected `Hola, invitado\nResultado=11\n`, actual `Hola, invitado\nResultado=11\n` | `` | `a10437b6260dff988466937880d53a9f36bb608bfc414d5d52422d0c768f0569` | `f34fbdf91420031e41ba5eb16fad7f71503a160b0f36371e2c03d72ae907ca6d` |
| X04-strings-functions-scopes / empty-string-and-odd-result | javascript | `["", "4"]` | completed | 0 | 130.21 | expected `Hola, invitado\nResultado=11\n`, actual `Hola, invitado\nResultado=11\n` | `` | `a10437b6260dff988466937880d53a9f36bb608bfc414d5d52422d0c768f0569` | `21becd8dd2c6b0168f760fbcc0765819d88df0333a774bf02f80b89271101411` |
| X05-sort-search-array-function / sort-and-find-final-value | python | `["5", "4", "1", "3", "5", "2", "5"]` | completed | 0 | 173.04 | expected `Ordenados:\n1\n2\n3\n4\n5\nPosición=5\n`, actual `Ordenados:\n1\n2\n3\n4\n5\nPosición=5\n` | `` | `8ee67075c207b7dd61a7965808873934d61478d0f728a54565ab44c768c45757` | `ee154c2069bc0b5ac0f4e483a9e549b3696cbbc5cd2c698f50425e54c5f2d5b8` |
| X05-sort-search-array-function / sort-and-find-final-value | javascript | `["5", "4", "1", "3", "5", "2", "5"]` | completed | 0 | 138.05 | expected `Ordenados:\n1\n2\n3\n4\n5\nPosición=5\n`, actual `Ordenados:\n1\n2\n3\n4\n5\nPosición=5\n` | `` | `8ee67075c207b7dd61a7965808873934d61478d0f728a54565ab44c768c45757` | `1a2d7b51c7ef61bf0426fcac953e161bd87d90aced485ef1ac0f4d029afd137a` |
| X05-sort-search-array-function / sort-duplicates-and-missing-value | python | `["4", "-1", "7", "0", "7", "3"]` | completed | 0 | 165.66 | expected `Ordenados:\n-1\n0\n7\n7\nPosición=0\n`, actual `Ordenados:\n-1\n0\n7\n7\nPosición=0\n` | `` | `8ee67075c207b7dd61a7965808873934d61478d0f728a54565ab44c768c45757` | `ee154c2069bc0b5ac0f4e483a9e549b3696cbbc5cd2c698f50425e54c5f2d5b8` |
| X05-sort-search-array-function / sort-duplicates-and-missing-value | javascript | `["4", "-1", "7", "0", "7", "3"]` | completed | 0 | 129.04 | expected `Ordenados:\n-1\n0\n7\n7\nPosición=0\n`, actual `Ordenados:\n-1\n0\n7\n7\nPosición=0\n` | `` | `8ee67075c207b7dd61a7965808873934d61478d0f728a54565ab44c768c45757` | `1a2d7b51c7ef61bf0426fcac953e161bd87d90aced485ef1ac0f4d029afd137a` |

## Invalid source diagnostics

| Case | Passed | Expected diagnostic code/stage/span | Actual diagnostics |
|---|---:|---|---|
| N01-missing-terminator | True | `[{"code": "PS-SIN-05", "stage": "syntax", "line": 4, "column": 1}, {"code": "PS-SIN-01", "stage": "syntax", "line": 5, "column": 1}]` | `[{"code": "PS-SIN-05", "stage": "syntax", "line": 4, "column": 1}, {"code": "PS-SIN-01", "stage": "syntax", "line": 5, "column": 1}]` |
| N02-undefined-identifier | True | `[{"code": "PS-SEM-01", "stage": "semantic", "line": 2, "column": 10}]` | `[{"code": "PS-SEM-01", "stage": "semantic", "line": 2, "column": 10}]` |
| N03-invalid-condition-type | True | `[{"code": "PS-SEM-03", "stage": "semantic", "line": 2, "column": 4}]` | `[{"code": "PS-SEM-03", "stage": "semantic", "line": 2, "column": 4}]` |
| N04-constant-division-by-zero | True | `[{"code": "PS-SEM-12", "stage": "semantic", "line": 2, "column": 18}]` | `[{"code": "PS-SEM-12", "stage": "semantic", "line": 2, "column": 18}]` |
| N05-uninitialized-branch-variable | True | `[{"code": "PS-SEM-02", "stage": "semantic", "line": 5, "column": 10}]` | `[{"code": "PS-SEM-02", "stage": "semantic", "line": 5, "column": 10}]` |
| N06-string-function-wrong-argument-type | True | `[{"code": "PS-SEM-03", "stage": "semantic", "line": 3, "column": 10}]` | `[{"code": "PS-SEM-03", "stage": "semantic", "line": 3, "column": 10}]` |

## Controlled runtime failures

| Case | Target | Inputs | Expected error | Actual status / exit / error | Diagnostic line | Duration ms | Source SHA-256 | Artifact SHA-256 |
|---|---|---|---|---|---:|---:|---|---|
| R01-division-by-zero | python | `["0"]` | PS-EJE-08 | runtime_error / 70 / `PS-EJE-08` | 3 | 162.06 | `1dbcbba4e396abb2d5ec17a0bb0ec9a4c00eca14e084b418a5b56a1cc0cb5b43` | `afc82a5926f107573f30fe4f3f321fad830c9d088ab3ad27a17be2c5fbd72101` |
| R01-division-by-zero | javascript | `["0"]` | PS-EJE-08 | runtime_error / 70 / `PS-EJE-08` | 3 | 148.21 | `1dbcbba4e396abb2d5ec17a0bb0ec9a4c00eca14e084b418a5b56a1cc0cb5b43` | `30c07496683e51c4c63182223e5cc25451f3848c0bff20db7887a0b81b7a4221` |
| R02-array-bounds | python | `["3"]` | PS-EJE-06 | runtime_error / 70 / `PS-EJE-06` | 4 | 166.87 | `6970a878275fdd962bcd3f8cd201c14928c23b08d1f1c4eb3e37968c79521e66` | `93a14dc0aeec902222397fc299971f70f5ae21b4fea7c748f1a34eff76f345ba` |
| R02-array-bounds | javascript | `["3"]` | PS-EJE-06 | runtime_error / 70 / `PS-EJE-06` | 4 | 143.10 | `6970a878275fdd962bcd3f8cd201c14928c23b08d1f1c4eb3e37968c79521e66` | `fb60539a06442efadd45a2a4ba4ffd87b77899768c0d3ab998d6b7211c5399ed` |
| R03-uninitialized-array-value | python | `[]` | PS-EJE-07 | runtime_error / 70 / `PS-EJE-07` | 3 | 163.86 | `53a886a06ab43839910e91b1114c8d298e19a17729835f65fb0651fba0fa9242` | `82fa4ecd0cd0dcc57722929171f3fa84f68ff0b5da75500f6ce4e04b13b23ba0` |
| R03-uninitialized-array-value | javascript | `[]` | PS-EJE-07 | runtime_error / 70 / `PS-EJE-07` | 3 | 189.45 | `53a886a06ab43839910e91b1114c8d298e19a17729835f65fb0651fba0fa9242` | `78d666fc7e4bb71e2f5083327d3404b79d143acf8f1257a88f71ec57905834e0` |
| R04-zero-dynamic-dimension | python | `["0"]` | PS-EJE-05 | runtime_error / 70 / `PS-EJE-05` | 3 | 166.13 | `d3b2cb0c607ab6712dd428d6b846cf9c362e3ef0ed2e821faf360b285cb39b05` | `d7db567dc0d8141659c97f104450c59b899992dca7cb1c749336a9677573807e` |
| R04-zero-dynamic-dimension | javascript | `["0"]` | PS-EJE-05 | runtime_error / 70 / `PS-EJE-05` | 3 | 134.83 | `d3b2cb0c607ab6712dd428d6b846cf9c362e3ef0ed2e821faf360b285cb39b05` | `93e7d4438b035ef69d0ec7a7542dee3a648e682fa0e55eeb822bbf215da3eb29` |
| R06-negative-dynamic-dimension | python | `["-1"]` | PS-EJE-05 | runtime_error / 70 / `PS-EJE-05` | 3 | 221.50 | `d3b2cb0c607ab6712dd428d6b846cf9c362e3ef0ed2e821faf360b285cb39b05` | `d7db567dc0d8141659c97f104450c59b899992dca7cb1c749336a9677573807e` |
| R06-negative-dynamic-dimension | javascript | `["-1"]` | PS-EJE-05 | runtime_error / 70 / `PS-EJE-05` | 3 | 122.79 | `d3b2cb0c607ab6712dd428d6b846cf9c362e3ef0ed2e821faf360b285cb39b05` | `93e7d4438b035ef69d0ec7a7542dee3a648e682fa0e55eeb822bbf215da3eb29` |
| R05-invalid-numeric-input | python | `["abc"]` | PS-EJE-02 | runtime_error / 70 / `PS-EJE-02` | 2 | 163.90 | `ebd67d2079eb7704d2a76438a39ff9325d2c780bc8b7cebd0db8fce2d97acb6a` | `e34cfbf741bfb3e189d382657f37db4677744989cadb76487cf0da3039af78f9` |
| R05-invalid-numeric-input | javascript | `["abc"]` | PS-EJE-02 | runtime_error / 70 / `PS-EJE-02` | 2 | 136.26 | `ebd67d2079eb7704d2a76438a39ff9325d2c780bc8b7cebd0db8fce2d97acb6a` | `f5948c28e46f8b6fab83e42a98f3713f811fbf8a5fd146de4e82ba395903d844` |
| R07-nonfinite-operation | python | `[]` | PS-EJE-03 | runtime_error / 70 / `PS-EJE-03` | 3 | 172.69 | `7994cfac83c2530563f0a6922822c978704bdcc385726546ac8516183c4b7fd4` | `5c58cd9c1574ba6fae6b7e4846c1a728ac135717a6b53ded5047677018bd85b3` |
| R07-nonfinite-operation | javascript | `[]` | PS-EJE-03 | runtime_error / 70 / `PS-EJE-03` | 3 | 129.60 | `7994cfac83c2530563f0a6922822c978704bdcc385726546ac8516183c4b7fd4` | `d2e40330f1418805bce9c4ad4e6fcbaf531ed1faec5cce40c228baaa9a18db3e` |

## Coverage summary

- Valid executions: 28/28.
- Invalid programs diagnosed at expected spans: 6/6.
- Runtime errors normalized across Python and Node: 14/14.
- Features covered: forward and recursive functions, return aliases, parameter typing, strings and Unicode, nested conditionals and loops, precedence, booleans, modulo, negative and fractional arithmetic, dynamic arrays, 1-based bounds, uninitialized values, malformed input, and located diagnostics.
