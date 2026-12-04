# 🚀 data-journey-2027

Soy egresado de Ingeniería en Desarrollo de Software, curso la Maestría en IA Aplicada en el Tec de Monterrey y estoy enfocado en Data Engineering.

**Objetivo:** documentar en público 20 semanas de aprendizaje (7 de diciembre de 2026 al 25 de abril de 2027) en SQL, Python para análisis de datos, buenas prácticas de código e ingeniería de datos, con un proyecto "jefe" al final de cada fase como evidencia.

> 🔒 **Regla del repo:** aquí solo hay datos públicos o personales, **nunca datos de mi trabajo**.

## 🗺️ Tablero de progreso

- [ ] **Fase 0 · Arranque** (diciembre)
  - 👾 Jefe: diagnóstico y metas 2027
- [ ] **Fase 1 · SQL** (enero)
  - 👾 Jefe: 10 preguntas de negocio con SQL en DuckDB sobre datos abiertos de CDMX
- [ ] **Fase 2 · Python para análisis** (febrero)
  - 👾 Jefe: análisis exploratorio de mis datos de gasolina y viajes
- [ ] **Fase 3 · Código de calidad** (marzo)
  - 👾 Jefe: ese análisis como paquete con tests y CI
- [ ] **Fase 4 · Ingeniería de datos** (abril)
  - 👾 Jefe: pipeline automatizado (API pública → dbt + DuckDB → Streamlit)

## 🏆 Logros y estadísticas

| Plataforma | Retos resueltos |
|------------|----------------:|
| [SQL Murder Mystery](sql/murder-mystery/) | 0 |
| [LeetCode](sql/leetcode/) | 0 |
| [PostgreSQL Exercises](sql/pgexercises/) | 0 |
| [DataLemur](sql/datalemur/) | 0 |
| [Advent of Code 2026](python/advent-of-code/2026/) | 0 |
| [TidyTuesday](python/tidytuesday/) | 0 |

| Estadística | Valor |
|-------------|------:|
| 🔥 Semanas de racha | 0 |
| 📅 Semanas completadas | 0 / 20 |
| 👾 Jefes derrotados | 0 / 5 |

## 🧰 Stack

Python · SQL · DuckDB · pandas · Polars · uv · ruff · pytest · dbt · Streamlit · GitHub Actions

Es el stack del recorrido completo; las herramientas se irán agregando conforme avancen las fases.

## 📂 Estructura

| Carpeta | Contenido |
|---------|-----------|
| [`sql/`](sql/) | Retos de SQL por plataforma |
| [`python/`](python/) | Advent of Code, pandas y TidyTuesday |
| [`projects/`](projects/) | Un proyecto por fase |
| [`log/`](log/) | Notas semanales |

## ⚙️ Cómo ejecutarlo

Requiere [uv](https://docs.astral.sh/uv/).

```powershell
uv sync
```

```powershell
uv run ruff check .
```
