# 1. Evidencia de que OpenSpec
$ openspec --version
```text
1.4.1
```
$ ls -R openspec/
```text
openspec/:
changes/  config.yaml  specs/

openspec/changes:
archive/

openspec/changes/archive:

openspec/specs:

```
# 2. Plantilla de la Parte A
*Micro-tarea:* 
Mostrar informacion filtrada apartir de un csv
## *Pilar 1 — Herramienta:* 
 ¿Cuál eliges?
CLI Claude-code

 ¿Por qué esta y no otra?
Practicidad y confianza, de hecho para una tarea sencilla el resultado es similar con otros copilots.

## *Pilar 2 — Contexto:* 
 ¿Qué información estás aportando? (lenguaje, framework, restricciones, ejemplos…)
- Leguaje (Python)
- Uso o no de librerias o frameworks
- Restricciones de fuente de archivo
- Columnas relevantes a tener en cuenta
- Esquema de pruebas unitarias

 ¿Hay algo del contexto que has decidido omitir conscientemente?

El nivel de ambstracción es algo para seguir practicando, dude al colocar las columnas de referencia. No coloque detalles del estandard de codigo (pep8, lindet, etc). No agregue detalles del control de versiones en git.
## *Pilar 3 — Prompt:* ¿Cómo lo estructuras? (estilo, formato de salida, ejemplos…)
Estilo de codigo, formato del archivo de entrada y salida, criterios de aceptación, estructura del proyecto, ejemplos de datos de filtros.

 Pega aquí el prompt final que vas a lanzar.

## *Generar script Python para filtrar apartamentos*
## Objetivos
Genera una solución en Python 3.10+ que:
- Lea `apartamentos_bogota.csv` usando únicamente `csv`.
- Filtre por:
  - `antiguedad` (string)
  - `estrato` (int)
- Use variables configurables:

`filtro_antiguedad = None`

`filtro_estrato = None`

- Si un filtro es `None`, no aplicarlo.
- Reemplace valores vacíos por `"NA"`.
- Imprima resultados en JSON.
- La columna `antiguedad` contiene valores similares a:
menor a 1 año
1 a 8 años
9 a 15 años
16 a 30 años
más de 30 años

- La columna `estrato` contiene valores enteros:
1
2
3
4
5
6

## Restricciones
- Solo librería estándar.
- No usar `pandas`, `numpy` ni dependencias externas.
- No modificar el CSV original.
- Usar nombres `snake_case`.

## Entregables

```text
proyecto/
├── apartamentos_bogota.csv
├── main.py
└── test_main.py
```

Generar código completo para ambos archivos.

## Testing
Usar únicamente `unittest`.

Validar:
1. Filtro por antiguedad.
2. Filtro por estrato.
3. Ambos filtros.
4. Sin filtros.
5. Archivo inexistente.
6. Columna inexistente.
7. Resultado vacío.

Las pruebas deben ejecutarse con:
`python -m unittest test_main.py`

## Salida esperada
- Mostrar registros encontrados en JSON.
- Si no hay resultados:
`No se encontraron registros que cumplan los filtros.`
- Si no hay filtros:
`Mostrando todos los registros.`

## Aclaraciones
Si existe alguna ambigüedad, pregunta antes de generar la solución; de lo contrario, genera el código completo.

## *Resultado:* ¿Funcionó a la primera o tuviste que iterar?
Tuve que hacer una iteración para mejorar el llamado del archivo csv.
## Una mejora que harías si volvieras a hacerlo.
Podría agregar/mejorar el manejo de los errores, incluir requisitos no funcionales, etc.

# 3. Observaciones OPSX
- Es un framework sencillo, interativo e incremental.
- Me llama la atención el Archive, para mantener el historial, la trazabilidad y la base de conocimiento del proyecto. Además, el modelo la puede usar.
- Me parece interesante que HITL se pueda aplicar en cada Action del OPSX.
- Frente a otros frameworks de trabajo, ¿es más adecuado para new features o proyectos existentes? ¿Qué tanto escala en proyectos grandes?