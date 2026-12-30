# Monitor Contable–Fiscal: Conciliación SAT vs. ERP, Auditoría de IVA / 69-B y Balanza NIF

Dashboard ejecutivo desarrollado en **Power BI Desktop** orientado a la auditoría contable–fiscal preventiva (**Vigilancia Profunda del SAT**). El proyecto modela un horizonte multianual (**Ene 2025 – Sep 2026**) integrando la conciliación de comprobantes **CFDI 4.0** contra el libro auxiliar de pólizas (**ERP**), control de **IVA en flujo de efectivo**, detección de riesgos fiscales (**Art. 69-B CFF**, comprobantes cancelados y gastos sin UUID) y emisión de la **Balanza de Comprobación bajo NIF** con saldos históricos acumulados.

---

## Resumen Ejecutivo y Conciliación Contable–Fiscal (2025–2026)

Al cierre de septiembre de 2026 (21 meses de operación, 458 CFDIs y 3,223 registros contables), el tablero concilia de extremo a extremo la operación fiscal contra el ERP y cuantifica una **exposición fiscal total de $1.53M MXN** distribuida en **11 contrapartes**:

| Dimensión Analítica | SAT (CFDI 4.0) | ERP (Pólizas) | Variación $ | Variación % |
| :--- | :---: | :---: | :---: | :---: |
| **Ingresos Gravados 16% (Subtotal)** | $25.29M | $25.41M | **-$119.60K** | -0.47% |
| **Costos y Gastos Operativos (sin Nómina)** | $12.87M | $13.13M | **-$262.55K** | -2.04% |
| **IVA Trasladado Cobrado (Flujo)** | $3.94M | $3.92M | **+$16.29K** | +0.41% |
| **IVA Acreditable Pagado (Flujo)** | $2.03M | $2.02M | **+$10.66K** | +0.53% |
| **Cuadre Partida Doble (Cargos vs. Abonos)** | — | $101.84M | **$0.00** | 0.00% |

**Lectura de causa raíz:**

1. **Discrepancias SAT vs. ERP en Ingresos (-$119.60K) y Gastos (-$262.55K):** Las variaciones responden a comprobantes cancelados en el SAT que permanecen contabilizados en el ERP, facturas vigentes omitidas en pólizas y diferencias puntuales de captura. Al filtrar exclusivamente el ejercicio **2026**, la brecha de ingresos se invierte a **+$81.30K (+0.76%)** mientras que los gastos registran **-$127.65K (-2.16%)** (excluyendo la cuenta `601.07` de Nómina para homologar contra CFDIs de proveedores).
2. **Flujo de IVA y Exposición Fiscal ($1.53M en 11 contrapartes):** Mientras 2025 cierra con **$0.00** de diferencia en IVA, en 2026 surgen variaciones en IVA trasladado (**+$16.29K**) y acreditable (**+$10.66K**). La exposición total se concentra en tres frentes: **Art. 69-B ($769.00K)** con *Servicios Comerciales y Logísticos Omega* ($497.50K, *Definitivo*) y *Consultoría Integral Delta* ($271.50K, *Presunto*); **CFDIs Cancelados ($614.10K)** en 8 comprobantes; y **Gastos Operativos sin UUID ($145.45K)** en 8 pólizas sin respaldo fiscal.
3. **Integridad de la Balanza NIF ($0.00 en Partida Doble):** El libro contable mantiene cuadre exacto en cualquier corte temporal. Al cierre de septiembre de 2026, el **Activo ($15.93M)** concilia exactamente con **Pasivo ($4.53M) + Capital ($3.35M) + Utilidad Acumulada ($8.05M)**, separando la **Utilidad Neta del periodo 2026 ($2.69M)** de los saldos históricos acumulados de Balance.

---

## Arquitectura del Reporte

### 1. Conciliación SAT vs. ERP

![Conciliación SAT vs. ERP](imagenes/01_conciliacion_sat_erp.png)

* **KPIs de portada:** Ingresos Vigentes SAT, Diferencia de Ingresos (`$` y `\%`), Gastos Vigentes SAT (sin Nómina), Diferencia de Gastos (`$` y `%`) y conteo de CFDIs Vigentes (`450`), con barras de énfasis y formato condicional dinámico en rojo para cualquier variación distinta de cero.
* **Seguimiento mensual combinado:** Gráficas de columnas agrupadas (SAT vs. ERP) con línea de variación en eje secundario para ubicar de inmediato el mes exacto donde se abren discrepancias en ingresos o gastos.
* **Detalle por contraparte:** Tabla ejecutiva filtrada a *Clientes* y *Proveedores* (excluyendo movimientos internos) con formato condicional por reglas que resalta en rojo las desviaciones positivas y negativas manteniendo los ceros limpios.

---

### 2. IVA en Flujo de Efectivo y Riesgos Fiscales

![IVA y Riesgos Fiscales](imagenes/02_iva_riesgos_fiscales.png)

* **Control de IVA por flujo de efectivo:** Tarjetas de IVA Trasladado Cobrado e IVA Acreditable Pagado con sus respectivas diferencias frente a las cuentas contables `208.01` y `118.01`, respaldadas por un gráfico combinado mensual que evidencia el contraste entre un 2025 conciliado y las desviaciones de 2026.
* **Priorización de exposición fiscal:** Gráfico de barras apiladas ordenado de mayor a menor por exposición total, desglosando en una sola vista las 11 contrapartes con hallazgos según su origen (*69-B*, *CFDI Cancelado* y *Gastos sin UUID*).
* **Tabla de auditoría con semáforo:** Matriz operativa filtrada dinámicamente a contrapartes con exposición mayor a cero, clasificando cada RFC en `Crítico (69-B)`, `Alto (CFDI Cancelado)` o `Medio (Sin UUID)` mediante semáforo visual de fondo y texto.

---

### 3. Balanza de Comprobación NIF

![Balanza NIF](imagenes/03_balanza_nif.png)

* **KPIs financieros y control contable:** Total Activo, Total Pasivo, Total Capital, Utilidad Neta del Periodo y semáforo de **Cuadre Partida Doble (`$0.00`)** con referencia al volumen total de cargos del periodo filtrado.
* **Estructura financiera y gasto operativo:** Comparativo de Saldos Finales NIF por rubro contable y ranking horizontal de Costos y Gastos del periodo incluyendo Nómina (`601.07`) para reflejar el 100% del gasto contable.
* **Matriz tabular desplegable:** Balanza jerárquica en diseño tabular (`Estado Financiero → Rubro NIF → Cuenta ID → Nombre Cuenta`) que contrasta Cargos, Abonos, Movimiento Neto del periodo y Saldo Final NIF.

---

## Arquitectura del modelo y lógica DAX

### Modelo en esquema de estrella

* **Tablas de hechos:** `Fact_CFDI_SAT` (458 comprobantes con fechas de emisión, pago y cancelación) y `Fact_Polizas_ERP` (3,223 líneas contables).
* **Dimensiones:** `Dim_Calendario` (marcada como tabla de fechas, con 1 relación activa hacia `Fecha_Emision` y 2 relaciones inactivas hacia `Fecha_Pago` y `Fecha_Cancelacion`), `Dim_Cuentas_NIF` (catálogo con `Rubro_NIF`, `Naturaleza` y `Estado_Financiero`) y `Dim_Contrapartes` (clientes, proveedores y `Estatus_69B`).
* **Tablas auxiliares y medidas:** `_Medidas` (32 medidas estructuradas por capas en 5 carpetas de visualización).

![Modelo de Datos](imagenes/04_modelo_datos.png)

### Medidas DAX destacadas (organizadas en `_Medidas`)

* **Conciliación de ingresos y gastos (`00_Base` y `01_Conciliacion`):** Arquitectura modular por capas combinando `CALCULATE`, `COUNTROWS`, `DIVIDE` y filtros de exclusión (`<> "601.07"`) para homologar el universo fiscal contra cuentas de resultados sin duplicar expresiones base.
* **IVA en flujo de efectivo (`02_IVA_Flujo`):** Activación dinámica de la relación inactiva `Fecha_Pago` mediante `USERELATIONSHIP` junto con validación `<> BLANK()`, garantizando que el IVA del SAT se acumule estrictamente en el mes de cobro/pago efectivo y cuadre contra las cuentas `208.01` y `118.01` del ERP.
* **Auditoría de riesgos fiscales (`03_Riesgos_Fiscales`):** Activación de `Fecha_Cancelacion` con `USERELATIONSHIP` para cuantificar comprobantes cancelados, detección de pólizas sin UUID (`= BLANK()`), identificación de EFOS con operador `IN {"Presunto", "Definitivo"}` y clasificación jerárquica en cascada mediante `SWITCH(TRUE(), ...)` protegida con `HASONEVALUE` para mantener limpia la fila de totales.
* **Balanza NIF y saldos históricos (`04_Balanza_NIF`):** Cálculo iterativo por cuenta con `SUMX` e `IF` para respetar la naturaleza contable (*Deudora* vs. *Acreedora*) y combinación de `VAR`/`RETURN` con `FILTER(ALL(Dim_Calendario), Fecha <= FechaCorte)` para acumular saldos históricos exclusivamente en cuentas de *Balance General* mientras *Estado de Resultados* responde al periodo filtrado.

## Exploración y revisión técnica

* **Versión ejecutiva en PDF:** Puedes consultar o descargar el informe completo de 3 páginas directamente en [`Monitor_Conciliacion_SAT_ERP_NIF.pdf`](<Monitor_Conciliacion_SAT_ERP_NIF.pdf>).
* **Archivo fuente (`.pbix`):** Disponible bajo solicitud para revisiones técnicas del modelo estrella, transformaciones en Power Query y lógica DAX.

## Herramientas utilizadas

* **Power BI Desktop:** Modelado dimensional en esquema de estrella con relaciones múltiples de fecha, DAX avanzado (`USERELATIONSHIP`, `SUMX`, `FILTER(ALL)`), diseño tabular y formato condicional por reglas.
* **Power Query:** Limpieza, tipado estricto de claves contables y normalización de catálogos y tablas de hechos.
* **Microsoft Excel:** Estructuración del repositorio de CFDIs, libro diario contable con partida doble y hoja de control de conciliación.

---

> *Las cifras contables y fiscales corresponden a un caso práctico simulado con fines demostrativos de portafolio, estructurado bajo reglas reales de facturación CFDI 4.0, flujo de IVA, auditoría Art. 69-B del CFF y presentación de Balanza conforme a las Normas de Información Financiera (NIF).*
