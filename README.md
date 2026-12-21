# Hola, soy Fran 👋

**Data Analytics · Business Intelligence · Data Engineering**

Soy ingeniera informática y curso el Máster en Análisis y Visualización de Datos Masivos en la UNIR. Trabajo en la gestión de una consulta médica y desarrollo herramientas para el sector salud. Me interesa especialmente lo que ocurre entre registrar un dato y usarlo para tomar una decisión.

[English version](#english) · [LinkedIn](https://linkedin.com/in/mariaillanes)

## ¿Cuánto queda por cobrar en una consulta veterinaria?

**[CRM veterinario](https://github.com/frana00/crm-veterinario-docs) · PostgreSQL · Supabase · Proyecto en producción**

Desarrollé un sistema que conecta las atenciones con sus comprobantes y pagos. El panel muestra el resumen financiero del mes y permite identificar cobros pendientes. Una de las claves es distinguir una atención sin pagar de otra que ya recibió un abono.

| Ejemplo ilustrativo en CLP | Total | Abonos | Saldo |
| :--- | ---: | ---: | ---: |
| Consulta | $30.000 | $30.000 | $0 |
| Exámenes | $45.000 | $20.000 | $25.000 |
| Control | $20.000 | $0 | $20.000 |
| **Total** | **$95.000** | **$50.000** | **$45.000** |

Si solo revisara las atenciones sin pago, encontraría $20.000 pendientes. Al incluir los abonos parciales, el saldo por cobrar sube a **$45.000**. Las cifras son ficticias.

<details>
<summary><strong>Ver la consulta SQL del ejemplo</strong></summary>

En este ejemplo, una atención puede recibir varios pagos. Primero sumo los abonos por atención para evitar duplicar el importe original. Con un `LEFT JOIN` también conservo las atenciones sin pagos.

~~~sql
WITH atenciones (id, servicio, importe) AS (
    VALUES (1, 'Consulta', 30000),
           (2, 'Exámenes', 45000),
           (3, 'Control', 20000)
), pagos (atencion_id, monto) AS (
    VALUES (1, 30000), (2, 15000), (2, 5000)
), abonos AS (
    SELECT atencion_id, SUM(monto) AS pagado
    FROM pagos
    GROUP BY atencion_id
)
SELECT a.servicio, a.importe,
       COALESCE(b.pagado, 0) AS abonos,
       a.importe - COALESCE(b.pagado, 0) AS saldo
FROM atenciones AS a
LEFT JOIN abonos AS b ON b.atencion_id = a.id
ORDER BY a.id;
~~~

</details>

## ¿Dos bases de datos cuentan lo mismo?

**[Estaciones de servicio](https://github.com/frana00/BDAGrupal) · Python · MySQL · MongoDB · Proyecto académico en equipo**

En este proyecto migramos datos de empresas, estaciones y precios de combustible. El [proceso de carga](https://github.com/frana00/BDAGrupal/blob/master/app/main.py) trabaja en lotes de hasta 5.000 registros y actualiza los que ya existen según su identificador.

Al revisar [las dos consultas](https://github.com/frana00/BDAGrupal/blob/master/app/querys.py) para encontrar la empresa con más estaciones terrestres, detecté dos diferencias que pueden cambiar el resultado.

| Criterio | MySQL | MongoDB |
| :--- | :--- | :--- |
| Estaciones incluidas | Solo terrestres | Todos los tipos |
| Agrupación | Nombre de empresa | Identificador de empresa |

Para validar la migración, aplicaría el mismo filtro en ambas bases y compararía los recuentos por identificador de empresa. Dos consultas pueden devolver el mismo ganador aunque los totales sean distintos.

## Otros proyectos

- [IPMD Study Hub](https://ipmd.vercel.app/) · Herramienta interactiva que creé para estudiar el procesamiento masivo de datos.
- [Dogs Finder](https://github.com/frana00/dogs-finder) · Aplicación móvil para localizar perros perdidos mediante alertas georreferenciadas. Desarrollé el frontend con React Native y Expo como trabajo de fin de grado.

## English

**Hi, I'm Fran.** I'm a computer engineer based in Santiago, Chile, pursuing a master's degree in Visual Analytics and Big Data at UNIR. My background in medical practice administration shapes how I approach data quality, reporting and business intelligence.

- **[Veterinary CRM](https://github.com/frana00/crm-veterinario-docs)** · I built a system that tracks visits, billing records and payments. The SQL example above uses fictional data to show how partial payments affect outstanding balances.
- **[Fuel station data](https://github.com/frana00/BDAGrupal)** · In a university team project, we migrated data from MySQL to MongoDB using Python. My review highlights how different filters and grouping keys can affect the results.

[LinkedIn](https://linkedin.com/in/mariaillanes) · Santiago, Chile
