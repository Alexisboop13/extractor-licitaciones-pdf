# Extractor de licitaciones en PDF

Mini proyecto en Python que convierte la tabla de un PDF de licitación en datos limpios y consultables con SQL.

## Qué hace
1. **Extrae** la tabla del PDF con `pdfplumber`.
2. **Limpia** los datos con `pandas`:
   - Quita filas duplicadas.
   - Unifica unidades (`pieza` → `Pieza`).
   - Convierte texto a número (`1,200` → `1200`, `$ 95.50 MXN` → `95.5`).
   - Detecta campos vacíos para revisión (no los inventa).
3. **Guarda** el resultado en una base SQLite y lo consulta con SQL.

## Resultado
- 10 filas en el PDF → 9 conceptos limpios.
- 2 campos vacíos detectados (1 clave y 1 cantidad), marcados para revisión.

## Tecnologías
Python · pdfplumber · pandas · SQLite · Google Colab

## Archivos
- `extractor_licitaciones.ipynb`: el cuaderno con todo el proceso.
- `licitacion_ejemplo.pdf`: licitación ficticia con errores a propósito.

> Los datos son ficticios y solo sirven para practicar.
