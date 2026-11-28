# Proyecto del Segundo Parcial — Bases de Datos (ESCOM-IPN)

Repositorio de integración para el Segundo Parcial de la unidad de aprendizaje **Bases de Datos** (ESCOM - IPN).

---

## 1. Proyecto Propio: Gestión de Farmacia (`Farmacia VitalMed`)
* **Carpeta del proyecto, aplicación web, esquema, scripts y práctica integrada:** [`farmacia-vitalmed/`](./farmacia-vitalmed/)

---

## 2. Proyecto Asignado: Obras Públicas Municipales (`PublicMunicipalWorks_IJCOPI`)
* **Repositorio Fork:** https://github.com/naxxinivaldezadame/PublicMunicipalWorks_IJCOPI
* **Versión Estática Publicada (GitHub Pages):** https://naxxinivaldezadame.github.io/PublicMunicipalWorks_IJCOPI/
* **Consultas, Árboles de Operadores, SQL y Resultados:** [`proyecto-asignado/consultas-obras-publicas.md`](./proyecto-asignado/consultas-obras-publicas.md)

### Instrucciones de Montaje Local
1. Clonar el fork y entrar al directorio del almacén:
   ```bash
   git clone [https://github.com/naxxinivaldezadame/PublicMunicipalWorks_IJCOPI.git](https://github.com/naxxinivaldezadame/PublicMunicipalWorks_IJCOPI.git)
   cd PublicMunicipalWorks_IJCOPI/warehouse
   ```
2. Levantar los contenedores de PostgreSQL (`55432:5432`) y almacenamiento de objetos con Docker Compose:
   ```bash
   docker compose up -d
   ```
3. Verificar la conexión y las tablas cargadas en la base `obras_publicas` (usuario `obras`):
   ```bash
   docker exec -it obras-publicas-db-1 psql -U obras -d obras_publicas -c "\dt"
   ```

---

## 3. Artículo y Exposición
* **Referencia (APA 7.ª edición):**
  * Huerta, G., et al. (2026). *Public Municipal Works Data Warehouse and Lakehouse Architecture* (`Paper37_IJCOPI_v1_extendida.docx`) [Manuscrito extendido]. Repositorio GitHub `gabrielhuav/PublicMunicipalWorks_IJCOPI`. https://github.com/gabrielhuav/PublicMunicipalWorks_IJCOPI/blob/main/paper/ijcopi/Paper37_IJCOPI_v1_extendida.docx
* **Propuestas de mejora y presentación:** *(Sección asignada a Alejandra Martínez — añadir aquí las dos propuestas de mejora y el enlace a las diapositivas).*

---

## Integrantes y Aportaciones

| Integrante | Rol y Aportaciones Principales |
| :--- | :--- |
| **René Malagón** | Desarrollo de la aplicación web del proyecto propio (*Farmacia VitalMed*), conexión con la base de datos, verificación de registros y práctica integrada (normalización y RelaX). |
| **Naxxini Giovani Valdez Adame** | Despliegue local del proyecto asignado (*Obras Públicas Municipales*), resolución de incidencias de Docker/ingesta, formulación de consultas en álgebra relacional, árboles de operadores y ejecución en SQL. |
| **Alejandra Martínez** | Análisis del manuscrito extendido (`Paper37_IJCOPI_v1_extendida.docx`), formulación de las dos propuestas de mejora y coordinación de la presentación. |
