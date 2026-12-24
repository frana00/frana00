# Data Analyst & Business Intelligence

Soy ingeniera informática en Santiago de Chile. Trabajo en la gestión de una consulta médica y desarrollo software para el sector salud. En mis proyectos de análisis investigo preguntas que surgen en la operación diaria, desde cuánto queda por cobrar hasta por qué dos informes entregan cifras distintas.

[LinkedIn](https://linkedin.com/in/mariaillanes) · [English](#english)

![SQL](https://img.shields.io/badge/SQL-285477?style=flat&logo=postgresql&logoColor=white) ![Python](https://img.shields.io/badge/Python-336C92?style=flat&logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-443B76?style=flat&logo=pandas&logoColor=white) ![Power BI](https://img.shields.io/badge/Power%20BI-806000?style=flat) ![MySQL](https://img.shields.io/badge/MySQL-17637B?style=flat&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-176C55?style=flat&logo=mongodb&logoColor=white)

## Chile · ¿Por qué mirar más allá de la mediana de espera?

Entre junio de 2025 y junio de 2026, las cirugías pendientes no GES aumentaron **15,3 %** y la mediana nacional bajó **20 días**. Al comparar los 29 Servicios de Salud, encontré que en **9 subieron ambos indicadores**.

**[Explorar el panel](https://frana00.github.io/espera-no-ges-chile/)** · [Análisis y fuentes del MINSAL](https://github.com/frana00/espera-no-ges-chile) · [Python](https://github.com/frana00/espera-no-ges-chile/blob/main/generar.py) · [SQL](https://github.com/frana00/espera-no-ges-chile/blob/main/analisis.sql)

[![Evolución de la lista quirúrgica no GES en Chile. La mediana bajó hasta diciembre de 2025 y luego repuntó 26 días.](https://raw.githubusercontent.com/frana00/espera-no-ges-chile/main/panel.png)](https://frana00.github.io/espera-no-ges-chile/)

Extraje diez tablas de cinco informes del MINSAL con Python y comparé los cortes con SQLite. Para comprobar la extracción, verifiqué que la suma de los registros de cada servicio coincidiera con el total nacional en cada tabla.

## Marketing digital · ¿El clic más barato consigue más clientes?

En esta **simulación de campañas publicitarias**, prospección consiguió 450 sesiones con clic en WhatsApp y 10 clientes. Búsqueda consiguió 240 sesiones con clic y 40 clientes. El costo por cliente fue de **$45.000 en prospección frente a $15.000 en búsqueda**.

**[Explorar el panel y simular un cambio de presupuesto](https://frana00.github.io/marketing-conversiones/)** · [Análisis](https://github.com/frana00/marketing-conversiones) · [Python y pandas](https://github.com/frana00/marketing-conversiones/blob/main/analizar.py) · [SQL](https://github.com/frana00/marketing-conversiones/blob/main/embudo.sql)

[![Del clic al cliente. Simulación de marketing con 790 sesiones con clic en WhatsApp, 360 conversaciones y 62 clientes.](https://raw.githubusercontent.com/frana00/marketing-conversiones/main/panel.png)](https://frana00.github.io/marketing-conversiones/)

Para medir el embudo, agrupé los clics repetidos por sesión y crucé los eventos web con las conversaciones y ventas del CRM. El panel permite comparar campañas, páginas de destino y escenarios de inversión en pesos chilenos.

## Clínica veterinaria · ¿Por qué aumentó el saldo pendiente si entraron $360.000 en junio?

Desarrollé un CRM veterinario que registra atenciones, comprobantes y pagos. Para mostrar cómo reconstruir el cierre de cada mes, preparé una **simulación con datos ficticios en pesos chilenos**.

**[Explorar el dashboard interactivo ↗](https://frana00.github.io/crm-veterinario-docs/)** · [Ver el análisis](https://github.com/frana00/crm-veterinario-docs) · [SQL](https://github.com/frana00/crm-veterinario-docs/blob/main/cobros.sql) · [Python](https://github.com/frana00/crm-veterinario-docs/blob/main/analisis.ipynb) · [Power BI ↓ ZIP](https://github.com/frana00/crm-veterinario-docs/raw/refs/heads/main/Cobros-PowerBI.zip)

[![Resumen de cobros ficticios de una clínica veterinaria. Junio cierra con $380.000 pendientes, de los cuales $160.000 corresponden a meses anteriores. Abrir el dashboard interactivo.](./cobros.svg)](https://frana00.github.io/crm-veterinario-docs/)

En junio se emitieron $500.000 y se recibieron $360.000. Así, el saldo por cobrar pasó de $240.000 a **$380.000**. Si el equipo revisara solo los comprobantes sin ningún pago, dejaría fuera el **55,3 % del saldo pendiente**.

En el dashboard, selecciona **Junio → Pago parcial** para ver los tres comprobantes que aún suman $210.000 por cobrar.

<details>
<summary><strong>Cómo comprobé el cierre con SQL y Python</strong></summary>

Para cada cierre sumé los abonos por comprobante hasta el último día del mes. Usé un `LEFT JOIN` para conservar los documentos sin pagos y comparé los resultados de SQLite y pandas en los seis cierres.

El comprobante `D037` muestra por qué importa la fecha. Se emitió por $110.000 y recibió $30.000 en junio. El pago de los $80.000 restantes llegó en julio. Si usara el saldo actual para reconstruir junio, esos $80.000 desaparecerían del informe histórico.

</details>

## Estaciones de servicio · ¿MySQL y MongoDB cuentan lo mismo?

En un proyecto universitario en equipo migramos datos de empresas, estaciones y precios de combustible con Python. Al revisar las consultas que identifican a la empresa con más estaciones terrestres, detecté dos diferencias.

| Criterio | MySQL | MongoDB |
| --- | --- | --- |
| Estaciones incluidas | Solo terrestres | Todos los tipos |
| Agrupación | Nombre de empresa | Identificador de empresa |

Ambas consultas podrían señalar a la misma empresa y aun así contar estaciones distintas. Para validar la migración, propongo aplicar el mismo filtro y comparar los recuentos por identificador de empresa.

[Ver proyecto](https://github.com/frana00/BDAGrupal) · [Proceso de carga](https://github.com/frana00/BDAGrupal/blob/master/app/main.py) · [Comparar consultas](https://github.com/frana00/BDAGrupal/blob/master/app/querys.py)

## Otros proyectos

- **[IPMD Study Hub](https://ipmd.vercel.app/)** · Creé una herramienta interactiva con diagramas para estudiar el procesamiento masivo de datos.
- **[Dogs Finder](https://github.com/frana00/dogs-finder)** · Desarrollé el frontend en React Native y Expo de una aplicación para localizar perros perdidos mediante alertas georreferenciadas.

## Formación

- Máster en Análisis y Visualización de Datos Masivos · UNIR · En curso
- Ingeniería Informática · UNIR
- Técnico de Nivel Superior en Administración Financiera · Duoc UC

## English

I'm a computer engineer based in Santiago, Chile. I manage day-to-day operations at a medical practice, build healthcare software and study data analytics and visualization at UNIR.

- **[Chile’s public health waiting lists](https://frana00.github.io/espera-no-ges-chile/)** · I used Python and SQL to compare five quarterly Ministry of Health reports. The national median wait for surgery fell by 20 days, yet both the median and the number of pending requests rose in 9 of 29 health services. [Data and methods](https://github.com/frana00/espera-no-ges-chile).
- **[Digital marketing dashboard](https://frana00.github.io/marketing-conversiones/)** · I combined simulated ad spend, web events and CRM sales using pandas and SQLite. The campaign with the cheapest WhatsApp clicks cost three times as much per customer as search. [Analysis and code](https://github.com/frana00/marketing-conversiones).
- **[Veterinary clinic dashboard](https://frana00.github.io/crm-veterinario-docs/)** · Using fictional billing data, I reconstructed six monthly balances in SQL and Python. Partially paid invoices accounted for 55.3% of June’s outstanding balance. [View the analysis and Power BI project](https://github.com/frana00/crm-veterinario-docs#english).
- **[Fuel station data migration](https://github.com/frana00/BDAGrupal)** · In a university team project, we migrated data from MySQL to MongoDB using Python. I identified differences in filtering and grouping that could change the station counts.

[LinkedIn](https://linkedin.com/in/mariaillanes)
