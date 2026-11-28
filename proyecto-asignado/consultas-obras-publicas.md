# Proyecto Asignado: Obras Públicas Municipales (`PublicMunicipalWorks_IJCOPI`)

## 1. Entorno Montado y Base de Datos
* **Motor y contenedor:** PostgreSQL 16 en Docker (`obras-publicas-db-1`, puerto `55432`, base de datos `obras_publicas`, usuario `obras`).
* **Estructura cargada:**
  * Esquema `public`: 19 tablas operativas (`obra`, `presupuesto_obra`, `informes`, `constructora`, `region`, `acta_entrega`, entre otras) con **1,247 obras** registradas.
  * Esquema `warehouse`: 18 tablas dimensionales y de hechos (`dim_obra`, `dim_presupuesto`, `dim_region`, `fact_proyecto_ciclo`, `fact_obra_mensual`, `fact_eventos_auditoria`) sincronizadas mediante *triggers*.
* **Incidencia resuelta durante el montaje:** Se resolvieron conflictos de virtualización WSL2 y colisión de puertos locales en Docker Desktop mapeando PostgreSQL al puerto `55432` y levantando los contenedores `obras-publicas-db-1` y `obras-lago-s3-1`. Ante errores `HTTP 403` en la descarga automatizada de fuentes externas, se realizó la ingesta controlada hacia PostgreSQL para poblar las tablas operativas y analíticas.

---

## 2. Consultas en Álgebra Relacional, Árboles de Operadores y SQL

### Consulta 1: Selección ($\sigma$) y Proyección ($\pi$)
* **Pregunta:** ¿Qué obras públicas se encuentran activas (`estado = true`) y en etapa avanzada (`etapa >= 4`), junto con sus fechas de inicio y término?
* **Expresión en Álgebra Relacional:**

$$\pi_{\text{id\_obra, nombre\_obra, etapa, fecha\_inicio, fecha\_final}} \Big( \sigma_{\text{estado} = \text{true} \land \text{etapa} \ge 4}(\text{obra}) \Big)$$

* **Árbol de operadores y operador principal:**
  * **Operador principal (raíz):** Proyección ($\pi_{\text{id\_obra, nombre\_obra, etapa, fecha\_inicio, fecha\_final}}$).

        π (id_obra, nombre_obra, etapa, fecha_inicio, fecha_final)   <-- Operador principal (raíz)
                             │
                σ (estado = true ∧ etapa ≥ 4)                        <-- Selección de tuplas
                             │
                           obra                                      <-- Relación base

* **SQL equivalente:**

        SELECT id_obra, nombre_obra, etapa, fecha_inicio, fecha_final
        FROM obra
        WHERE estado = true AND etapa >= 4
        ORDER BY id_obra
        LIMIT 10;

* **Resultados obtenidos:**

| id_obra | nombre_obra | etapa | fecha_inicio | fecha_final |
| :--- | :--- | :---: | :---: | :---: |
| OBRA-0001 | Construcción de puente peatonal #1 | 4 | 2024-05-07 | 2025-10-06 |
| OBRA-0004 | Construcción de módulo de salud #4 | 5 | 2024-12-29 | 2026-10-24 |
| OBRA-0006 | Mejoramiento de camino vecinal #6 | 5 | 2025-02-02 | 2025-11-17 |
| OBRA-0009 | Construcción de cancha deportiva #9 | 5 | 2024-11-16 | 2025-04-29 |
| OBRA-0013 | Rehabilitación de edificio municipal #13 | 5 | 2025-05-23 | 2025-09-15 |
| OBRA-0021 | Construcción de puente peatonal #21 | 5 | 2024-09-17 | 2025-05-09 |
| OBRA-0026 | Mejoramiento de camino vecinal #26 | 5 | 2024-05-14 | 2025-07-01 |
| OBRA-0031 | Ampliación de red de agua potable #31 | 5 | 2024-06-28 | 2025-11-06 |
| OBRA-0035 | Mejoramiento de vivienda #35 | 5 | 2025-01-20 | 2026-05-10 |
| OBRA-0037 | Remodelación de parque #37 | 4 | 2024-01-24 | 2024-07-10 |

* **Correspondencia:** El operador interno $\sigma$ filtra horizontalmente las tuplas que cumplen `estado = true AND etapa >= 4` (`WHERE`), mientras que el operador principal $\pi$ recorta verticalmente las 5 columnas solicitadas (`SELECT`).

---

### Consulta 2: Reunión ($\bowtie$) y Proyección ($\pi$)
* **Pregunta:** ¿Cuál es el código de expediente, nombre y presupuesto total asignado a cada obra registrada?
* **Expresión en Álgebra Relacional:**

$$\pi_{\text{o.id\_obra, o.codigo\_expediente, o.nombre\_obra, p.presupuesto\_total}} \Big( \text{obra } o \bowtie_{o.\text{id\_obra} = p.\text{id\_obra}} \text{presupuesto\_obra } p \Big)$$

* **Árbol de operadores y operador principal:**
  * **Operador principal (raíz):** Proyección ($\pi_{\text{o.id\_obra, o.codigo\_expediente, o.nombre\_obra, p.presupuesto\_total}}$).

        π (o.id_obra, o.codigo_expediente, o.nombre_obra, p.presupuesto_total)   <-- Operador principal (raíz)
                                            │
                            ⋈ (o.id_obra = p.id_obra)                            <-- Reunión interna
                           ╱                         ╲
                       obra (o)              presupuesto_obra (p)                <-- Relaciones base

* **SQL equivalente:**

        SELECT o.id_obra,
               o.codigo_expediente,
               o.nombre_obra,
               p.presupuesto_total
        FROM obra o
        INNER JOIN presupuesto_obra p
                ON o.id_obra = p.id_obra
        ORDER BY o.id_obra
        LIMIT 10;

* **Resultados obtenidos:**

| id_obra | codigo_expediente | nombre_obra | presupuesto_total |
| :--- | :---: | :--- | :---: |
| OBRA-0001 | EXP-2024-0001 | Construcción de puente peatonal #1 | 40800.12 |
| OBRA-0002 | EXP-2024-0002 | Pavimentación de calle #2 | 30240.23 |
| OBRA-0003 | EXP-2024-0003 | Mejoramiento de vivienda #3 | 147561.28 |
| OBRA-0004 | EXP-2024-0004 | Construcción de módulo de salud #4 | 7408.88 |
| OBRA-0005 | EXP-2024-0005 | Rehabilitación de edificio municipal #5 | 105222.31 |
| OBRA-0006 | EXP-2024-0006 | Mejoramiento de camino vecinal #6 | 94266.69 |
| OBRA-0007 | EXP-2024-0007 | Construcción de escuela primaria #7 | 105847.12 |
| OBRA-0008 | EXP-2024-0008 | Mejoramiento de camino vecinal #8 | 93826.72 |
| OBRA-0009 | EXP-2024-0009 | Construcción de cancha deportiva #9 | 129310.51 |
| OBRA-0010 | EXP-2024-0010 | Rehabilitación de camino rural #10 | 27810.23 |

* **Correspondencia:** La reunión interna $\bowtie$ (`INNER JOIN`) vincula cada tupla de `obra` con su registro correspondiente en `presupuesto_obra` mediante `id_obra`, y la proyección $\pi$ (`SELECT`) conserva únicamente los atributos requeridos.

---

### Consulta 3: Selección ($\sigma$), Reunión ($\bowtie$) y Proyección ($\pi$)
* **Pregunta:** ¿Qué obras presentan reportes mensuales donde el porcentaje de avance presupuestario supera al porcentaje de avance físico?
* **Expresión en Álgebra Relacional:**

$$\pi_{\text{o.id\_obra, o.nombre\_obra, i.ano\_infor, i.mes, i.porcentaje\_avance\_fisico, i.porcentaje\_avance\_presupuestario}} \Big( \text{obra } o \bowtie_{o.\text{id\_obra} = i.\text{id\_obra}} \sigma_{\text{porcentaje\_avance\_presupuestario} > \text{porcentaje\_avance\_fisico}}(\text{informes } i) \Big)$$

* **Árbol de operadores y operador principal:**
  * **Operador principal (raíz):** Proyección ($\pi_{\text{o.id\_obra, o.nombre\_obra, i.ano\_infor, i.mes, i.porcentaje\_avance\_fisico, i.porcentaje\_avance\_presupuestario}}$).

        π (o.id_obra, o.nombre_obra, i.ano_infor, i.mes, i.porcentaje_avance_fisico, i.porcentaje_avance_presupuestario)  <-- Operador principal
                                                              │
                                              ⋈ (o.id_obra = i.id_obra)                                                     <-- Reunión
                                             ╱                         ╲
                                         obra (o)          σ (porcentaje_avance_presupuestario > porcentaje_avance_fisico)    <-- Selección anticipada
                                                                        │
                                                                   informes (i)

* **SQL equivalente:**

        SELECT o.id_obra,
               o.nombre_obra,
               i.ano_infor,
               i.mes,
               i.porcentaje_avance_fisico,
               i.porcentaje_avance_presupuestario
        FROM obra o
        INNER JOIN informes i
                ON o.id_obra = i.id_obra
        WHERE i.porcentaje_avance_presupuestario > i.porcentaje_avance_fisico
        ORDER BY o.id_obra, i.id_informe
        LIMIT 10;

* **Resultados obtenidos:**

| id_obra | nombre_obra | ano_infor | mes | porcentaje_avance_fisico | porcentaje_avance_presupuestario |
| :--- | :--- | :---: | :--- | :---: | :---: |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Mayo | 0 | 8 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Junio | 5 | 13 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Julio | 11 | 19 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Agosto | 17 | 24 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Septiembre | 23 | 29 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Octubre | 28 | 32 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Noviembre | 34 | 41 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2024 | Diciembre | 40 | 52 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2025 | Enero | 46 | 55 |
| OBRA-0001 | Construcción de puente peatonal #1 | 2025 | Febrero | 52 | 59 |

* **Correspondencia:** Aplicando empuje de selección, el operador $\sigma$ (`WHERE`) filtra sobre `informes` los reportes con mayor avance presupuestario que físico antes de ejecutar la reunión $\bowtie$ (`INNER JOIN`) con `obra`, y $\pi$ (`SELECT`) proyecta las columnas analíticas.
