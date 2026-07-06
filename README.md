#  Evaluación Final Del  Módulo 5 SQL

## Descripción

Esta evaluación tiene como objetivo aplicar los conocimientos adquiridos sobre consultas SQL, normalización de bases de datos y modelos entidad-relación utilizando PostgreSQL.

El trabajo se divide en dos partes:

- **Parte 1:** Consultas SQL utilizando las tablas originales.
- **Parte 2:** Diseño de un nuevo modelo entidad-relación, creación de tablas, inserción de datos y consultas utilizando relaciones entre tablas.

---

# Parte 1 - Consultas SQL

Se trabajó con las tablas:

- `reparto_soltera_otra_vez`
- `reparto_papi_ricky`

## Ejercicio 1

Consulta que muestra los actores que participaron en ambas teleseries, indicando su sueldo en cada una y el total obtenido.

![](CAPTURAS.png/Parte_1_Fig1_Actores_Ambas_Teleseries.png.png)

---

## Ejercicio 2

Consulta que muestra únicamente los actores que participaron solo en **Soltera Otra Vez** y cuyo sueldo es mayor a 90.

![](CAPTURAS.png/Parte_1_Fig2_Actores_Exclusivos_Soltera_Otra_Vez.png)

---

## Ejercicio 3

Consulta que obtiene los actores con sueldo menor a 85 que participaron en una sola teleserie, excluyendo a quienes participaron en ambas.

![](CAPTURAS.png/Parte_1_Fig3_Actores-85.png)

---

# Parte 2 - Modelo Entidad Relación

Se diseñó un nuevo modelo de base de datos normalizado, separando la información en tres tablas relacionadas mediante llaves primarias y llaves foráneas.

Las tablas creadas fueron:

- **actores**
- **teleseries**
- **reparto_actores**

---

## Ejercicio 1

Diagrama Entidad Relación.

![](CAPTURAS.png/Parte_2_P1_fig1 Diagrama.png)

---

## Ejercicio 2

### Creación de tablas

Se crearon las tablas con sus respectivos campos, llaves primarias y llaves foráneas.

![](CAPTURAS.png/Parte_2_P2_Fig2_Creacion_Tablas.png)

### Población de la tabla teleseries

![](CAPTURAS.png/Parte_2_P2_Fig3_Poblacion_Tabla_Teleseries.png)

### Población de la tabla actores

![](CAPTURAS.png/Parte_2_P2_Fig4_Poblacion_Tabla_Actores.png)

### Población de la tabla reparto_actores

Se migró la información desde las tablas originales hacia el nuevo modelo relacional, utilizando consultas SQL para mantener la integridad de los datos.

![](CAPTURAS.png/Parte_2_P2_Fig5_Poblacion_Tabla_Reparto_Actores.png)

---

## Ejercicio 3

Consulta que muestra todas las teleseries junto a sus actores principales.

Para mejorar la presentación del resultado (evita mi confusión tambíen) se utilizó la sentencia **CASE**, reemplazando:

- `true` → Principal
- `false` → Secundario

De esta forma el resultado es más claro para el usuario.

![](CAPTURAS.png/Parte_2_P3_Fig6_Consulta_Actores_Principales.png)

---

# Herramientas utilizadas

- PostgreSQL
- pgAdmin 4
- Visual Studio Code
- dbdiagram.io

---

# Archivos incluidos

- `complemento evaluacion módulo 5.sql`
- `evaluacion (3) (1).pdf`
- Carpeta **CAPTURAS.png** con las evidencias de ejecución.
- `README.md`

---

# Autora

**Jennifer MoYA**

Bootcamp Full Stack JavaScript