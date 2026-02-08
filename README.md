# Voltaje — Layout de Depósito (Market Basket Analysis)

Este repositorio contiene un **notebook reproducible** que analiza ventas en formato “cesta de compra” (Market Basket Analysis) y traduce los hallazgos a **decisiones concretas de layout** para el depósito de Voltaje.

Se aplican:

- Preparación de cestas por `transaction_id`
- Reglas de asociación (Apriori / FP-Growth / Eclat)
- Rotación (frecuencia y unidades) como criterio complementario
- Recomendaciones finales por **producto** y por **categoría**

## Requisitos

- Python 3.10+ recomendado
- Docker corriendo con PostgreSQL con la tabla origen

## Ejecución (paso a paso)

```bash
# 1) Activar tu entorno python de conda (ejemplo)
conda activate <tu_entorno>

# 2) Instalar dependencias (sobre ese entorno)
pip install -r requirements.txt

# 3) Levantar PostgreSQL en Docker (si aplica en tu entorno)
```

Luego abrir y ejecutar `notebooks/voltaje_mba_layout.ipynb` (Run All o de arriba hacia abajo).

## Fuente de datos (hardcodeada en el notebook)

- Host: `localhost`
- Port: `5433`
- Database: `dw`
- User: `dw_user`
- Password: `dw_pwd`
- Schema: `datamining`
- Tabla: `datamining.transaction_items_datamining`

## Salidas (persistidas en PostgreSQL)

Al finalizar, el notebook guarda tablas en `datamining` listas para consultar desde SQL:

- `product_layout_recommendation`: recomendación por producto (prioridad + ubicación sugerida)
- `category_layout_recommendation`: recomendación por categoría (incluye `tipo`, vecindades sugeridas)
- `category_pair_affinity`: afinidad entre categorías (métricas + nivel de proximidad)
