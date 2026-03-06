# Análisis de Comportamiento de Clientes: Tarifas Surf y Ultimate

## Descripción del Proyecto
Este proyecto analiza el comportamiento de los clientes del operador de telecomunicaciones Megaline. La empresa ofrece dos planes de prepago: Surf y Ultimate. El objetivo es determinar cuál de las dos tarifas genera más ingresos para que el departamento comercial pueda ajustar el presupuesto de publicidad.

El análisis se basa en una muestra de 500 clientes, estudiando su consumo de llamadas, mensajes de texto y datos móviles durante el año 2018.

## Tecnologías Utilizadas
* **Python 3.x**
* **Pandas**: Limpieza, procesamiento y unión de múltiples datasets.
* **NumPy**: Operaciones matemáticas y redondeos de consumo.
* **Matplotlib & Seaborn**: Visualización de distribución de consumo y tendencias mensuales.
* **SciPy**: Realización de pruebas estadísticas (t-tests) para validar diferencias significativas en los ingresos.

## Estructura del Trabajo
1. **Preprocesamiento**: Conversión de tipos de datos (fechas), tratamiento de valores ausentes y redondeo de minutos/megabytes según las políticas de la empresa.
2. **Agregación de Datos**: Cálculo por usuario y mes del número de llamadas, minutos, mensajes e internet consumido.
3. **Análisis de Ingresos**: Cálculo de beneficios mensuales por usuario considerando los límites de cada plan y excedentes.
4. **Análisis Exploratorio (EDA)**: Comparativa de medias y varianzas del consumo entre ambos planes.
5. **Pruebas de Hipótesis**:
   - Comparación de ingresos promedio entre usuarios de las tarifas Ultimate y Surf.
   - Comparación de ingresos promedio entre usuarios de la región NY-NJ y el resto de las regiones.