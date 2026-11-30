[ 🌐 عربي ](README.ar.md) | [ 🇩🇪 Deutsch ](README.de.md) | [ 🇫🇷 Français ](README.fr.md) | [ 🇳🇱 Nederlands ](README.nl.md) | [ 🇪🇸 Español ](README.sp.md) | [ 🇬🇧 English ](README.md)

# Multifamily Underwriting Excel Template & Free Apartment Acquisition Calculator (Value-Add Real Estate Pro Forma)

<img width="1060" height="790" alt="image" src="https://github.com/user-attachments/assets/4e7e3ff9-ad58-497b-b373-1e02dc6b40d2" />

![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Free%20Web%20Tool%20%2B%20Excel%20Workbook-green.svg)
![Built For](https://img.shields.io/badge/Built%20For-Beginners%2C%20Contractors%20%26%20Operators-orange.svg)
![Automation](https://img.shields.io/badge/Setup-Zero%20Formulas%20%7C%20No%20Macros%20%7C%20Actively%20Maintained-brightgreen.svg)

**Analice cualquier operación de apartamentos con creación de valor en minutos, sin necesidad de un título en finanzas, hojas de cálculo caseras frágiles ni suscripciones de software inmobiliario de $200/month.**

Esta plantilla de Excel lista para usar para el análisis de suscripción de inmuebles multifamiliares y esta calculadora en línea gratuita de adquisición de apartamentos ofrecen a inversores primerizos, compradores que pasan del sector residencial al comercial y contratistas pequeños y medianos un pro forma inmobiliario comercial (CRE) de nivel institucional mediante un sencillo flujo de copiar y pegar. Calcule automáticamente el **resultado operativo neto (NOI), las tasas de capitalización (Cap Rates), el flujo de caja de la renovación, los límites de préstamo según DSCR/rentabilidad de la deuda (Debt Yield), la rentabilidad Cash-on-Cash, la TIR apalancada (Levered IRR) y el múltiplo de capital (Equity Multiple, MoIC)**, sin escribir fórmulas ni emplear macros VBA.

> 🌐 **Paso 1: Cribado de una operación en 60 segundos (en el navegador)**  
> Pruebe al instante el folleto de un corredor o cifras aproximadas de una operación, sin iniciar sesión ni instalar nada:  
> 👉 [**Lance la calculadora interactiva gratuita de cribado de operaciones multifamiliares**](https://hyvoid.github.io/Multifamily-Value-Add-Acquisition-Model/)
>
> 📥 **Paso 2: Motor completo de Excel automatizado (.XLSX)**  
> ¿Listo para modelar rent rolls unidad por unidad, desembolsos de renovación, límites del prestamista y guardar operaciones ilimitadas sin conexión?  
> 👉 [**Obtenga el modelo completo de Excel para suscripción de multifamiliares sin bloquear (compra única, garantía de devolución de dinero de 30 días)**](https://www.theseusworkshop.com/l/hmkjuu?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=multifamily-value-add)
>
> 👀 **¿Quiere revisar primero la estructura?**  
> 👉 [**Vea la estructura de la hoja de cálculo en Google Sheets**](https://docs.google.com/spreadsheets/d/1lFjqX9GyKnwEHStzKeR1rcSUyhuLuChk/edit?usp=sharing&ouid=108770714531989318327&rtpof=true&sd=true) *(Nota: en Google Sheets pueden aparecer avisos `#NAME?` propios de la vista previa debido a diferencias en la sintaxis de fórmulas de Excel; el archivo `.xlsx` descargado funciona correctamente en Microsoft Excel.)*

---

## 🧠 Por qué los principiantes inteligentes y los contratistas pierden dinero con operaciones «de aspecto estupendo» (lógica del sector)

Si viene de rehabilitar viviendas unifamiliares para revender, de la contratación general o de comprar su primer edificio de apartamentos de 5 o más unidades, el sector comercial multifamiliar se rige por unas reglas completamente distintas.

En el sector inmobiliario residencial, las ventas comparables cercanas («comps») fijan el precio. **En el segmento multifamiliar comercial (5 o más unidades), el inmueble se valora como si fuera un negocio:**

```text
Property Value = Stabilized Net Operating Income (NOI) / Market Cap Rate
```

Como el valor está determinado por los ingresos y por las cuentas del prestamista, **las operaciones rara vez fracasan por una errata en Excel: fracasan por puntos ciegos ocultos de calendario y financiación** que los memorandos de oferta (OM) de los corredores convenientemente omiten.

Tanto si está analizando una **rehabilitación de 10 unidades dirigida por un contratista** como una **adquisición de 96 unidades**, estos son los **4 puntos ciegos comerciales** que este libro de Excel evita automáticamente:

### 1. La ilusión del «aumento de alquiler del día 1» (punto ciego de calendario de ingresos)
- **Lo que suponen los principiantes:** *«El alquiler de mercado es $250/month superior al alquiler actual, así que cobraré ese ingreso extra en cuanto cierre la operación.»*
- **La realidad del sector:** Los contratos de arrendamiento de los inquilinos actuales fijan legalmente los alquileres vigentes hasta su vencimiento. Incluso si su equipo de renovación es rápido, solo podrá capturar alquileres más altos a medida que venzan los contratos y se liberen las unidades.
- **Cómo le protege este modelo:** En lugar de fingir ingresos inmediatos, el libro de Excel escalona las subidas de alquiler según los vencimientos de los contratos y la capacidad mensual de renovación, mostrando el flujo de caja real del primer año en lugar de una fantasía inflada.

### 2. La trampa de la «hemorragia de efectivo por renovación» (punto ciego del contratista y del CapEx)
- **Lo que suelen pasar por alto contratistas y rehabilitadores:** Conoce exactamente su coste por unidad en armarios, suelos y pintura ($12,000/unit). Lo que sorprende a los operadores es la **hemorragia de efectivo por tiempo de inactividad**: pagar íntegramente hipoteca, impuestos y seguros mientras las unidades permanecen vacías durante la obra.
- **Cómo le protege este modelo:** Un motor de renovación mes a mes vincula el ritmo de entrega de unidades, la vacancia por inactividad y los desembolsos de CapEx directamente con su estado de flujo de caja, indicándole la reserva exacta de capital de trabajo que necesita para no quedarse sin liquidez a mitad del proyecto.

### 3. El impacto financiero del «el banco dice no» (punto ciego de DSCR y rentabilidad de la deuda del prestamista)
- **Lo que suponen los principiantes:** *«Aportaré el 25 % y obtendré un préstamo comercial con un ratio préstamo/valor (LTV) del 75 %.»*
- **La realidad del sector:** Los prestamistas comerciales no prestan basándose solo en el LTV. Especialmente cuando los tipos de interés están elevados, los bancos evalúan cuatro restricciones a la vez: **LTV, ratio préstamo/coste (LTC), ratio de cobertura del servicio de deuda (DSCR) y rentabilidad de la deuda (Debt Yield)**, y limitan su préstamo a la cifra **más baja** de las cuatro. Si el flujo de caja actual del inmueble solo sostiene un préstamo del 62 %, de repente tendrá que aportar un 13 % más de efectivo a la mesa de cierre.
- **Cómo le protege este modelo:** Pegue aquí los ingresos del inmueble y las condiciones del préstamo, y el motor integrado de dimensionamiento de deuda comprueba los cuatro límites del prestamista en paralelo, fijando su financiación al techo real del banco antes de hacer una oferta.

### 4. El error del «valor de salida equivocado» (punto ciego de disposición y tasa de capitalización)
- **Lo que pasan por alto los principiantes:** Valorar su reventa o refinanciación con ingresos obsoletos de los últimos 12 meses (T12) distorsiona el potencial de su inversión de creación de valor, mientras que suponer que las tasas de capitalización de salida se mantienen estables ignora el riesgo de mercado.
- **Cómo le protege este modelo:** El módulo de salida valora su edificio estabilizado usando el **NOI proyectado a 12 meses vista (Forward 12-Month NOI)**, tal como lo hacen los compradores institucionales y los tasadores, e incorpora una comprobación automática de sensibilidad de la tasa de capitalización para que vea su margen de seguridad si las tasas de mercado se amplían.

### Comprobación de la realidad: folleto inflado del corredor frente a este modelo sometido a pruebas de estrés

Esto es lo que ocurre cuando se analiza exactamente la misma adquisición de un apartamento con la lógica real del sector antes de depositar el dinero de la señal:

| Métrica de suscripción | Folleto estándar del corredor (ficción del mejor caso) | Este modelo automatizado de Excel (matemáticas del mundo real) |
| :--- | ---: | ---: |
| **Precio de venta / adquisición** | $18,000,000 | $18,000,000 |
| **TIR apalancada proyectada** | 19.2 % *(inflada)* | **12.8 % *(financiable y con pruebas de estrés)*** |
| **Subidas de alquiler (potencial de GPR)** | 100 % del alquiler de mercado el día 1 | **Escalonada según vencimientos de contratos y rotación de unidades** |
| **Vacancia y tiempo de inactividad** | 5 % fijo de vacancia física | **Vacancia física + inactividad por rehabilitación + pérdida por contrato** |
| **Importe del préstamo comercial** | Suposición de LTV del 75 % sin verificar | **Limitado automáticamente por LTV, LTC, DSCR mínimo y Debt Yield** |
| **Ejecución de la renovación** | Se supone una mejora instantánea | **Calendario escalonado de desembolsos de CapEx de 24 meses** |
| **Valoración de salida / refinanciación** | T12 sin ajustar | **NOI estabilizado a 12 meses vista + prueba de estrés de tasa de capitalización** |

El edificio no cambió; solo cambió el rigor del análisis. Al integrar estas reglas directamente en la hoja de cálculo, **obtiene claridad de nivel bancario y credibilidad inmediata ante prestamistas y socios, sin pasar semanas aprendiendo a construir modelos financieros.**

---

## 📊 Puntos de dolor frente a soluciones automatizadas integradas

| Error de alta riesgo en la operación | Función automatizada dentro de este libro de Excel |
| :--- | :--- |
| **Pagar demasiado por un edificio de apartamentos** | El **rastreador de tasa de capitalización de entrada y rentabilidad sobre coste** le permite trabajar hacia atrás desde su beneficio objetivo para hallar su precio máximo real de oferta. |
| **Confiar en las proyecciones optimistas de alquiler del vendedor** | El **analizador de rent roll y pérdida por contrato** compara los contratos reales con los alquileres de mercado por unidad para que los ingresos crezcan de forma realista. |
| **Quedarse sin efectivo a mitad de la renovación** | El **rastreador de ritmo mensual de CapEx y déficit de efectivo** pronostica los requerimientos máximos de liquidez durante las rotaciones intensivas de unidades. |
| **Sorpresas en el análisis de crédito del préstamo** | El **dimensionador de deuda senior de 4 restricciones** comprueba automáticamente LTV, LTC, DSCR y Debt Yield al mismo tiempo. |
| **Adivinar si la rehabilitación se amortiza** | El **panel de ROI y recuperación de la creación de valor** comprueba si su presupuesto de rehabilitación por unidad genera suficiente incremento de alquiler para justificar la obra. |
| **Presentación poco profesional a prestamistas o socios** | El **panel de resumen ejecutivo** genera gráficos de TIR, Cash-on-Cash, múltiplo de capital y NOI limpios y auditables, listos para exportar en PDF. |

---

## ⚖️ Calculadora gratuita en el navegador frente al libro completo de Excel: ¿cuál necesita?

Creamos ambas herramientas para que trabajen juntas: use la herramienta web gratuita para descartar malas operaciones en 60 segundos y utilice el libro de Excel cuando vaya en serio con números reales, gestión de una cartera de operaciones o presentaciones a un prestamista o socio.

| Capacidad | Herramienta gratuita de cribado en el navegador | Modelo completo de Excel automatizado (.XLSX) |
| :--- | :---: | :---: |
| **Mejor uso** | Comprobación rápida de 1 minuto sobre un folleto de corredor | Análisis completo de adquisición, presupuestación y presentaciones a prestamistas/socios |
| **Sin inicio de sesión / uso inmediato** | Sí (se ejecuta en el navegador) | Sí (archivo de Excel de escritorio 100 % local) |
| **Comprobación rápida de NOI, préstamo y rentabilidad** | Incluida | Incluida |
| **Rent roll unidad por unidad y vencimiento de contratos** | — | **Calendario completo automatizado** |
| **Motor mes a mes de renovación y hemorragia de efectivo** | Estimación básica | **Previsión completa de flujo de caja de más de 60 meses** |
| **Dimensionador completo de deuda con 4 restricciones (LTV/LTC/DSCR/DY)** | Solo resumen | **Motor completo de pruebas de estrés del prestamista** |
| **Guardar operaciones ilimitadas y propiedad sin conexión** | — | **Copias locales ilimitadas (sin cuota mensual de SaaS)** |
| **Fórmulas desbloqueadas y auditables (sin VBA/macro)** | — | **100 % transparente y personalizable** |
| **Corrección de errores y actualizaciones continuas** | Incluidas | **Incluidas + garantía de devolución de 30 días** |

¿Por qué pagar **$150–$300 cada mes** por un software CRE empresarial complejo cuando solo analiza un puñado de operaciones al mes? Sea propietario de un motor de Excel ligero, transparente y mantenido profesionalmente a un **precio único y asequible para pymes**.

👉 [**Mejore al modelo completo de Excel sin bloquear: descarga inmediata**](https://www.theseusworkshop.com/l/hmkjuu?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=multifamily-value-add)

---

## 👥 Para quién se ha creado

- **Primeros compradores de inmuebles multifamiliares e inversores residenciales que escalan (5 o más unidades):** haga la transición sin problemas de los comparables residenciales a la valoración comercial del NOI sin tropezar con la jerga institucional ni con hojas de cálculo caseras que se rompen.
- **Contratistas y rehabilitadores pequeños y medianos que entran en el mercado multifamiliar de creación de valor:** ya conoce los presupuestos de construcción y los calendarios de renovación; introduzca sus cifras reales de rehabilitación en este motor financiero para verificar el beneficio de la operación, calcular reservas de efectivo y presentar su proyecto a socios de capital con confianza.
- **Promotores de operaciones prácticos, socios generales (GP) y sindicadores:** cribe más de 50 memorandos de oferta de corredores por semana hasta quedarse con las pocas operaciones que realmente cuadran, y exporte resúmenes limpios de rentabilidad GP/LP para inversores.
- **Corredores y asesores de bienes raíces comerciales (CRE):** someta a pruebas de estrés los precios de venta del vendedor, valide el potencial de creación de valor y comparta pro formas creíbles que resistan el escrutinio de compradores y prestamistas.

*(Nota: este es un libro de Excel de análisis financiero previo a la adquisición y de apoyo a la decisión. No contiene macros/VBA y no sustituye al software de gestión inmobiliaria posterior al cierre, como AppFolio, Buildium o Yardi.)*

---

## 🎯 4 escenarios reales en los que esta plantilla se amortiza el primer día

1. **Filtrado de memorandos de oferta (OM) en 5 minutos:** un corredor envía un PDF de 40 páginas que promete una «operación de creación de valor con una TIR del 20 %». Pegue el número de unidades, los ingresos actuales y el precio de venta en las celdas de entrada para verificar en minutos si la operación realmente genera flujo de caja con los tipos de interés actuales.
2. **Presupuestación de rehabilitación para contratistas y creación de valor:** ¿está evaluando un edificio de apartamentos de clase B o C construido entre 1970 y 1990? Introduzca su coste de rehabilitación por unidad (p. ej., $12,000/unit), la capacidad mensual del equipo (p. ej., 4 units/month) y la subida de alquiler esperada ($250/month) para ver el ROI real de la renovación y el desembolso máximo de efectivo.
3. **Pruebas de estrés de tipos de interés y del prestamista:** compruebe cómo una subida de +0.50% en los tipos o un requisito de DSCR más estricto de 1.25x cambian el importe máximo de su préstamo y el pago inicial requerido antes de firmar una carta de intención (LOI).
4. **Ingeniería inversa de su precio máximo de oferta (precio de adquisición):** deje de adivinar cuánto ofrecer. Ajuste la celda del precio de adquisición hasta que el panel alcance exactamente su rentabilidad objetivo (p. ej., 8 % Cash-on-Cash o 15 % TIR) y obtendrá un precio de oferta respaldado por datos para presentar al vendedor.

---

## 🚀 Inicio rápido: de los números en bruto a la claridad bancaria en 4 pasos

No necesita escribir fórmulas `XIRR`, `PMT` o `INDEX/MATCH`; **ni siquiera tiene que arrastrar fórmulas por las columnas**. Cada capa de cálculo está cableada de antemano detrás de celdas de entrada claramente marcadas.

1. **Haga una comprobación rápida de 60 segundos (gratis):** abra la [calculadora web interactiva gratuita de multifamiliares](https://hyvoid.github.io/Multifamily-Value-Add-Acquisition-Model/) e introduzca el precio de venta, el NOI actual y las condiciones aproximadas del préstamo para ver si la operación merece un análisis más profundo.
2. **Pegue los datos de su inmueble y de la rehabilitación en Excel:** descargue el [modelo completo de Excel automatizado](https://www.theseusworkshop.com/l/hmkjuu?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20new%20launch&utm_content=multifamily-value-add), pegue la base de su rent roll, los gastos operativos, el presupuesto de renovación por unidad y el ritmo mensual de rehabilitación en las pestañas de entrada.
3. **Somete a pruebas de estrés la deuda y los supuestos de salida:** ajuste los tipos de interés, los límites de DSCR/Debt Yield y las tasas de capitalización de salida para probar el riesgo a la baja en segundos.
4. **Revise y exporte su panel de decisión:** inspeccione al instante la **TIR apalancada, la TIR sin apalancar, el múltiplo de capital (MoIC), la rentabilidad media Cash-on-Cash, la rentabilidad estabilizada sobre coste y el efectivo máximo requerido**, listo para abandonar malas operaciones o presentar las buenas a prestamistas y socios.

---

## 📐 Detalles técnicos, arquitectura del libro de Excel y ejemplo práctico

<details>
<summary><strong>Haga clic para expandir: arquitectura de 9 hojas, ejemplo práctico completo de 96 unidades, lógica de fórmulas y reglas de auditoría</strong></summary>

---

### Arquitectura del libro de Excel (separación estricta en 3 capas)

```text
INPUT LAYER (User Data Only)
│
├── Sheet 1   Control Panel
├── Sheet 2   Rent Roll Input
└── Sheet 3   Operations Assumptions
              │
              ▼
CALCULATION LAYER (100% Automated — Zero Manual Edits Needed)
│
├── Sheet 4   Renovation Schedule
├── Sheet 5   Debt Sizing Engine
├── Sheet 6   Monthly Cash Flow Engine
└── Sheet 7   Exit Valuation
              │
              ▼
OUTPUT LAYER (Decision & Presentation Ready)
│
├── Sheet 8   Equity Returns
└── Sheet 9   Dashboard
```

| Hoja | Función |
| :--- | :--- |
| **Control Panel** | Precio de adquisición, costes de cierre, periodo de tenencia y parámetros de financiación |
| **Rent Roll** | Base de vencimientos de contratos por unidad y alquileres actuales frente a alquileres de mercado |
| **Operations** | Vacancia, deuda incobrable, gastos operativos y supuestos de inflación |
| **Renovation** | Calendario mensual de rotación de unidades de creación de valor y desembolsos de CapEx |
| **Debt Engine** | Dimensionamiento simultáneo de las restricciones LTV, LTC, DSCR y Debt Yield |
| **Cash Flow** | Previsión mensual de flujo de caja operativo, de capital y de servicio de deuda |
| **Exit** | Valoración de disposición basada en el NOI a 12 meses vista e ingresos netos por venta |
| **Equity Returns** | TIR apalancada/sin apalancar, múltiplo de capital (MoIC) y Cash-on-Cash |
| **Dashboard** | Resumen visual ejecutivo para decisiones rápidas de seguir/abandonar |

---

### Ejemplo práctico completo: adquisición de un apartamento de 96 unidades con creación de valor

#### Entradas de adquisición y operación

| Parámetro de entrada | Valor |
| :--- | ---: |
| Precio de compra | $18,000,000 |
| Costes de cierre | 2.0% |
| Presupuesto de renovación ($20,000/unit) | $1,920,000 |
| Periodo de tenencia / tasa de capitalización de salida | 5 Years / 5.75% |
| Alquiler medio actual / alquiler de mercado | $1,250 / $1,520 |
| Prima de alquiler tras la renovación | +$225 / unit / month |
| Vacancia física / deuda incobrable | 5.0% / 1.5% |

#### Resultado del dimensionamiento de deuda senior con múltiples restricciones

| Restricción del prestamista | Préstamo máximo admitido |
| :--- | ---: |
| Límite de LTV | $13.5M |
| Límite de LTC | $14.1M |
| Límite de DSCR | $12.3M |
| **Límite de Debt Yield (restricción vinculante)** | **$11.9M** |

**Importe final financiable del préstamo:** `$11.9M` *(limitado automáticamente por la restricción más estricta)*

#### Principales resultados de inversión

| Métrica de decisión | Resultado |
| :--- | ---: |
| NOI del año 1 | $1.18M |
| NOI estabilizado | $2.04M |
| Valor de salida proyectado | $35.5M |
| **TIR apalancada** | **15.6%** |
| **Múltiplo de capital (MoIC)** | **2.09x** |
| **Cash-on-Cash medio** | **9.4%** |
| **Rentabilidad estabilizada sobre coste** | **9.3%** |

**Conclusión sobre sensibilidad:** esta operación solo sigue siendo atractiva si la renovación se completa en menos de 30 meses, las tasas de capitalización de salida se mantienen por debajo del 6.00 %, las primas de alquiler conseguidas superan $175/unit/month y los requisitos de Debt Yield del prestamista se mantienen por debajo del 9.0 %.

---

### Referencia de fórmulas principales

<details>
<summary>Motor de dimensionamiento de deuda</summary>

```excel
LTV_Loan        = Purchase_Price * Max_LTV
LTC_Loan        = Project_Cost * Max_LTC
DSCR_Loan       = PV(Interest_Rate/12, Amortization_Months, NOI/DSCR/12)
Debt_Yield_Loan = NOI / Debt_Yield

Final_Loan      = MIN(LTV_Loan, LTC_Loan, DSCR_Loan, Debt_Yield_Loan)
```

</details>

<details>
<summary>Motor de renovación y vencimiento de contratos</summary>

```excel
Loss_to_Lease = Current_Market_Rent - Current_Actual_Rent  (released by Lease_End_Month)

Cumulative_Renovated_Units = MIN(Total_Units, (Timeline - Start_Month) * Monthly_Capacity)
```

</details>

<details>
<summary>Flujo de caja mensual y valoración de salida</summary>

```excel
EGI = Rental_Income - Vacancy - Bad_Debt + Other_Income
NOI = EGI - Operating_Expenses

Exit_Value        = Forward_12M_NOI / Exit_Cap_Rate
Net_Sale_Proceeds = Exit_Value - Selling_Costs - Loan_Balance
```

</details>

<details>
<summary>Rentabilidad del capital</summary>

```excel
Levered_IRR = XIRR(Levered_Cashflows, Dates)
MoIC        = Positive_Cashflows / Initial_Equity
```

</details>

---

### Comprobaciones de auditoría y validación integradas

| Campo | Regla de validación | Comportamiento de alerta |
| :--- | :--- | :--- |
| Precio de compra | `> 0` | Parada obligatoria |
| Periodo de tenencia | `1 to 10 years` | Error de validación |
| Tasa de capitalización de salida | `>= Entry Cap` | Advertencia |
| LTV máximo | `<= 75%` | Advertencia |
| DSCR mínimo | `>= 1.20x` | Fallo de restricción |
| Debt Yield | `>= 8.00%` | Fallo de restricción |
| Requisito de capital propio | `> 0` | Parada obligatoria |
| DSCR mensual | `>= 1.05x` | Advertencia de pacto |
| Unidades en renovación | `<= Total Units` | Error de validación |
| Conciliación del VAN | Exact match | Fallo de auditoría |

</details>

---

## 🏗️ Construya su completo kit de decisiones inmobiliarias y de construcción (Theseus Workshop)

En **Theseus Workshop** creamos motores de decisión en Excel ligeros, prácticos y económicos para pequeñas y medianas empresas, contratistas y operadores que trabajan sobre el terreno. No debería tener que pagar suscripciones SaaS empresariales solo para obtener cifras fiables para decisiones comerciales cotidianas.

Cada libro de Excel insignia que lanzamos se **mantiene activamente**: corregimos continuamente errores de casos límite y mejoramos la usabilidad del flujo de trabajo a partir de comentarios reales de los usuarios para ganarnos su confianza a largo plazo.

### Plantillas relacionadas de construcción y bienes raíces

Combine este modelo de suscripción de multifamiliares con nuestras herramientas complementarias para cálculo de costes de construcción, viabilidad de terrenos, financiación y control de flujo de caja:

- **[construction-job-costing-excel-template](https://github.com/HyVoid/construction-job-costing-excel-template)** — *¿Qué trabajos y clientes de contratistas son realmente rentables?* Conecta presupuestos, ejecución de obra y costes reales en un único flujo de rentabilidad para contratistas.
- **[real-estate-development-feasibility-excel](https://github.com/HyVoid/real-estate-development-feasibility-excel)** — *¿Cuál es el precio máximo del terreno que aún deja un margen financiable?* Evalúa comparables de terrenos, presupuestos de construcción y umbrales de beneficio sobre coste.
- **[Real-Estate-Valuation-all-in-one-calculator](https://github.com/HyVoid/Real-Estate-Valuation-all-in-one-calculator)** — *¿Cuánto vale realmente una propiedad según distintos métodos de valoración?* Compara varios enfoques de valoración con modelado fiscal y de CapEx.
- **[RTL_Loan_Sizer_Pricer](https://github.com/HyVoid/RTL_Loan_Sizer_Pricer)** — *¿Qué estructura de préstamo puente o de transición residencial funciona mejor?* Dimensiona y compara escenarios de financiación de rehabilitación a corto plazo y préstamos puente.
- **[uk-residential-costing-software](https://github.com/HyVoid/uk-residential-costing-software)** — *¿Alcanzará su obra residencial el margen objetivo tras el despilfarro y las variaciones de tarifas de oficios?* Separa las cantidades físicas de las tarifas volátiles de los oficios para obtener cotizaciones precisas.
- **[rolling-cashflow-forecast](https://github.com/HyVoid/rolling-cashflow-forecast)** — *¿Por qué el efectivo siempre está justo incluso en proyectos rentables?* Pronostica la liquidez móvil ante cambios en los calendarios de desembolso y en los gastos.
- **[multi-entity-expense-allocation](https://github.com/HyVoid/multi-entity-expense-allocation)** — *¿Se reparten los gastos compartidos de forma justa entre propiedades o sociedades?* Distribuye con limpieza las facturas de proveedores entre múltiples entidades y activos.
- **[investment-pool-nav-excel-template](https://github.com/HyVoid/investment-pool-nav-excel-template)** — *¿Cuánto se debe realmente a cada socio o inversor?* Realiza el seguimiento de la propiedad de un fondo de varios inversores mediante contabilidad basada en NAV.

👉 **Explore la tienda completa:** [**Descubra todos los kits de decisión en Excel listos para usar en TheseusWorkshop.com**](https://www.theseusworkshop.com?utm_source=github&utm_medium=GitHub%20README&utm_campaign=readme%20about%20funnel&utm_content=multifamily-value-add)

<details>
<summary><strong>Explore más herramientas de negocio y finanzas para pymes en la biblioteca de Theseus Workshop (más de 20 plantillas adicionales)</strong></summary>

- **[3-statement-financial-model-excel](https://github.com/HyVoid/3-statement-financial-model-excel)** — Prevea escenarios integrados de estado de resultados, balance y flujo de caja.
- **[Personal-Business-Dual-Track-Budget-Manager](https://github.com/HyVoid/Personal-Business-Dual-Track-Budget-Manager)** — Separe los flujos de caja personales y empresariales en presupuestos con seguimiento independiente.
- **[family-loan-tracker-excel](https://github.com/HyVoid/family-loan-tracker-excel)** — Concilie transferencias de fondos a largo plazo e intereses acumulados en un saldo actual claro.
- **[assisted-living-cost-allocation-excel](https://github.com/HyVoid/assisted-living-cost-allocation-excel)** — Reparta los costes corporativos compartidos entre centros operativos manteniendo la conciliación de las fuentes.
- **[Multi-Currency-Trade-Financial-Analyzer](https://github.com/HyVoid/Multi-Currency-Trade-Financial-Analyzer)** — Mida la rentabilidad de operaciones comerciales en múltiples divisas tras los efectos del tipo de cambio.
- **[b2b-pricing-landed-cost-excel-model](https://github.com/HyVoid/b2b-pricing-landed-cost-excel-model)** — Calcule costes de importación por SKU, coste de atención al cliente y cascadas de margen neto.
- **[landed-cost-calculator-retail-deduction-excel](https://github.com/HyVoid/landed-cost-calculator-retail-deduction-excel)** — Concilie los costes de importación estimados en pedidos con el flete, aranceles, tipos de cambio y deducciones reales del minorista.
- **[custom-label-pricing-calculator](https://github.com/HyVoid/custom-label-pricing-calculator)** — Calcule precios paramétricos de etiquetas entre tramos de descuento por cantidad.
- **[food-manufacturing-cost-calculator-excel](https://github.com/HyVoid/food-manufacturing-cost-calculator-excel)** — Asigne mano de obra de fábrica, servicios, costes generales y materiales a cada SKU.
- **[Flora-Pastry-Coffee-Shop-Operating-Control-System](https://github.com/HyVoid/Flora-Pastry-Coffee-Shop-Operating-Control-System)** — Conecte el coste de recetas, ventas, inventario y gastos operativos en una única cuenta de pérdidas y ganancias del negocio.
- **[freight-forwarder-job-costing-excel](https://github.com/HyVoid/freight-forwarder-job-costing-excel)** — Mida la rentabilidad del transporte por expedición en operaciones con divisas mixtas.
- **[cross-entity-logistics-console](https://github.com/HyVoid/cross-entity-logistics-console)** — Consolide el despacho de aduanas y la ejecución de flotas en rentabilidad por contenedor.
- **[ecommerce-profit-calculator-excel](https://github.com/HyVoid/ecommerce-profit-calculator-excel)** — Reconstruya la rentabilidad real por pedido en pagos y comisiones de comercio electrónico multicanal.
- **[shopify-cash-flow-forecast-excel-toolkit](https://github.com/HyVoid/shopify-cash-flow-forecast-excel-toolkit)** — Conecte ventas de Shopify, gasto publicitario, movimientos bancarios e inventario en una previsión de efectivo a 12 semanas.
- **[shopify-pnl-reconciliation-excel](https://github.com/HyVoid/shopify-pnl-reconciliation-excel)** — Concilie exportaciones de Shopify de varias tiendas con el coste de ventas por SKU, los gastos operativos y los extractos bancarios.
- **[amazon-wbr-sqp-analytics-template](https://github.com/HyVoid/amazon-wbr-sqp-analytics-template)** — Convierta los informes SQP de Amazon Seller Central y de Sellerboard en revisiones semanales normalizadas del negocio.
- **[Revenue-Management-Decision-Engine](https://github.com/HyVoid/Revenue-Management-Decision-Engine)** — Gestione los ajustes de precios mediante barreras de protección configurables.
- **[saas-finance-mrr-burn-rate-excel](https://github.com/HyVoid/saas-finance-mrr-burn-rate-excel)** — Realice el seguimiento semanal del consumo de efectivo, la variación en cascada de MRR/ARR y la autonomía financiera.
- **[startup-financial-model-excel](https://github.com/HyVoid/startup-financial-model-excel)** — Prevea el consumo plurianual de efectivo, la economía unitaria y la dilución por financiación.
- **[travel-agency-accounting-excel-template](https://github.com/HyVoid/travel-agency-accounting-excel-template)** — Calcule los costes por expedición de viajes, la liquidación de cuentas por cobrar/pagar y el flujo de caja en múltiples divisas.

</details>

---

## 🔄 Actualizaciones continuas, preguntas y comentarios

Este libro de Excel es uno de nuestros productos insignia y se mantiene activamente. Si encuentra un problema de cálculo en un caso límite, tiene una pregunta sobre cómo aplicarlo a su operación o desea solicitar una mejora del flujo de trabajo, escríbanos en cualquier momento:

- **Preguntas y ayuda de uso:** [Abra una discusión](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas de flujo de trabajo y solicitudes de funciones:** [Comparta una idea](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Corrección de errores y actualizaciones del producto:** [Siga las actualizaciones del producto](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)
- **Informar de un error:** use el formulario de incidencias **Report a bug** en este repositorio. Incluya la versión del libro de Excel, la hoja/flujo de trabajo afectado, el resultado esperado frente al real y los pasos para reproducirlo.

*No envíe rent rolls reales, datos de inquilinos, direcciones de propiedades, correspondencia con prestamistas, memorandos de oferta, registros de inversores ni supuestos de adquisición confidenciales. Utilice siempre propiedades ficticias y datos sintéticos.*

## Aviso de privacidad y tratamiento de datos

Cuando informe de un problema, utilice ejemplos sintéticos o debidamente anonimizados. No publique libros de Excel sin procesar, registros de clientes / proveedores / empleados / inquilinos / propiedades / inversores / producción / nóminas / transacciones, datos comerciales confidenciales, credenciales ni capturas de pantalla con información sensible en problemas o discusiones públicos de GitHub.

En el caso de las herramientas basadas en el navegador, no infiera el comportamiento de almacenamiento, transmisión ni retención de datos a partir únicamente de la interfaz de usuario. Revise la implementación actual y las notas aplicables sobre tratamiento de datos antes de probar con datos empresariales reales. En caso de duda, utilice únicamente datos sintéticos.

## Licencia

Este proyecto está licenciado bajo la **licencia Apache 2.0**.

Puede utilizar, modificar, distribuir y adaptar este proyecto según los términos de la licencia Apache 2.0.
