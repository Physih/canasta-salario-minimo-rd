# Canasta familiar vs. salario mínimo en República Dominicana

Análisis exploratorio de cuánto cubre un salario mínimo del costo de la canasta familiar, con datos públicos del Banco Central y del Comité Nacional de Salarios.

**Estado:** completo (datos hasta noviembre de 2026).

## Pregunta

¿Qué porcentaje del costo de la canasta de los quintiles 1, 2 y 3 cubre el salario mínimo de las empresas grandes y pequeñas del sector privado no sectorizado, y cómo cambió esa cobertura entre 2018 y 2026?

    cobertura (%) = salario mínimo mensual / costo mensual de la canasta × 100

## Resultados 
**En noviembre de 2026, el salario mínimo de empresa grande equivale al 99.6% del costo de la canasta del quintil 1, y el de empresa pequeña, al 61.2%.** Desde enero de 2018 la cobertura aumentó en las seis combinaciones analizadas, pero ninguno de los dos salarios cubrió la canasta de los quintiles 2 y 3 en ningún mes.
![Cobertura con el salario de empresa grande](figures/cobertura_grande.png)
![Cobertura con el salario de empresa pequeña](figures/cobertura_pequena.png)

## Supuestos

- El hogar tiene un solo ingreso, equivalente a un salario mínimo. Muchos hogares tienen más de uno.
- Se usa el salario mínimo legal bruto, sin descuentos ni ingresos adicionales.
- Los quintiles agrupan hogares; no equivalen a clases sociales.

## Datos

| Archivo | Contenido | Fuente |
|---|---|---|
| `data/raw/Costo_Canasta_quintiles_base_2019-2020.xlsx` | Costo de la canasta por quintil, 2018-2026 | Banco Central |
| `data/raw/salario_minimo.csv` | Salario mínimo por categoría y fecha de vigencia | Transcrito de las resoluciones del CNS |

Los enlaces y fechas de descarga están en `data/fuentes.md`.

## Limitaciones

- **Periodo.** El análisis empieza en 2018 porque la serie anterior del Banco Central usa otra canasta y ordena los hogares por gasto, no por ingreso.
- **Reclasificación de empresas (2021).** La Resolución 01/2021 cambió los criterios de tamaño y creó la categoría de microempresa. "Pequeña" no designa al mismo grupo antes y después de julio de 2021.
- - **Datos retropolados.** Los costos de enero de 2018 a septiembre de 2020 son estimaciones del Banco Central, calculadas con las variaciones de los quintiles de gasto de la base anterior. La serie por quintiles de ingreso inicia en octubre de 2020.
- **Qué mide la canasta.** Refleja el gasto de los hogares en la ENGIH 2018, actualizado con el IPC. No es una línea de pobreza ni un presupuesto mínimo.

## Cómo reproducirlo

    pip install -r requirements.txt

Después, ejecutar los notebooks de `notebooks/` en orden numérico.

## Estructura

    data/raw/         datos originales
    data/processed/   datos generados por el código
    data/fuentes.md   enlaces y fechas de descarga
    notebooks/        análisis
    figures/          gráfica 