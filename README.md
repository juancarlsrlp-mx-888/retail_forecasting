# 📦 Optimización de Inventarios y Predicción de Demanda en Retail con Machine Learning

## 📊 Resumen Ejecutivo

Este proyecto es una solución de extremo a extremo (End-to-End) diseñada para resolver uno de los problemas más críticos en la cadena de suministro del sector retail: **el equilibrio entre el quiebre de stock (Stock-outs) y el exceso de inventario (Overstock).**

A través de la simulación de un entorno de datos corporativo ("RetailMart México" - +10M de registros transaccionales), se desarrolló un modelo de Machine Learning basado en **XGBoost** para predecir la demanda a nivel SKU-Tienda-Día, integrando variables exógenas como clima, eventos comerciales ("Buen Fin") y temporalidad. Los resultados se operativizaron en un **Dashboard Interactivo en Looker Studio** diseñado para la toma de decisiones gerenciales.

🔗 [REPORTE DE INVENTARIO MENSUAL PARA OPTIMIZAR INVENTARIO](https://lookerstudio.google.com/reporting/89aebccb-f665-4993-83ad-7d798e1208eb)

<img width="1561" height="765" alt="image" src="https://github.com/user-attachments/assets/58c9d791-874b-4a35-a733-88c40031e55d" />


---

## 🎯 El Problema de Negocio

Las empresas de retail tradicionales utilizan promedios móviles para abastecer sus tiendas. Esto genera:

1. **Pérdida de Ventas (Stock-Outs):** Al no anticipar picos de demanda generados por factores externos (ej. quincenas o descuentos agresivos).
2. **Capital Inmovilizado:** Exceso de compras que resulta en altos costos de almacenamiento y mermas en productos perecederos.

## 💡 La Solución y "El Toque Senior"

Se construyó un pipeline de datos que va desde la generación y limpieza hasta el modelado predictivo.

**🧠 El "Senior Move" del Proyecto:**
Un error común en la predicción de demanda es entrenar algoritmos con datos históricos donde las ventas fueron "cero" debido a la falta de inventario en tienda. Esto le enseña al modelo que la demanda era baja, cuando en realidad estaba insatisfecha. En este proyecto, **se identificaron y excluyeron los días con quiebre de stock durante la fase de entrenamiento**, permitiendo que el modelo XGBoost aprendiera a predecir la *verdadera intención de compra* del cliente.

---

## 🛠️ Metodología en 3 Fases

### Fase 1: Ingeniería de Datos (Feature Engineering)

Se generó un dataset transaccional simulado de 3 años (2021-2023) utilizando distribuciones estadísticas (Poisson) para imitar el comportamiento real del consumidor. Se crearon variables clave:

* **Calendario:** Días de quincena, fines de semana, estacionalidad.
* **Comercial:** Historial de descuentos y elasticidad del precio.
* **Exógenas:** Impacto del clima (lluvia) en el tráfico de tiendas físicas.

### Fase 2: Modelado Predictivo (XGBoost)

* **Algoritmo:** `XGBRegressor` (Elegido por su alto rendimiento en datos tabulares y relaciones no lineales).
* **Validación:** *Time Series Cross-Validation* (Entrenamiento 2021-2022, Prueba 2023).
* **Regla de Negocio (Accionabilidad):** La predicción matemática se transformó en una sugerencia de compra mediante la fórmula: `Pedido Sugerido = Predicción ML + Safety Stock Dinámico` (basado en la desviación RMSE del modelo).

### Fase 3: Data Mart y Visualización de Negocio

Para asegurar el rendimiento en BI y evitar el clásico error de sumar variables de "Stock" como si fueran "Flujos", se consolidó una tabla única (Capa Gold) en Python.

* **KPIs implementados:** Forecast Accuracy, Ventas en Riesgo (MXN), Capital Inmovilizado (MXN) y Días de Inventario Restante.

---

## 📈 Resultados y Capturas de Pantalla

### 1. Tablero de Control Operativo (Looker Studio)

*(Visión gerencial del impacto financiero y las alertas predictivas)*

*(Nota: Añade aquí un GIF o imagen de tu dashboard funcionando)*

### 2. Importancia de Variables (Feature Importance)

*(Análisis de las variables que más influyen en la decisión del modelo)*

*(Nota: Añade aquí la imagen generada por matplotlib en el notebook)*

---

## 📂 Estructura del Repositorio

```text
├── data/
│   ├── retailmart_sales_2021_2023.csv      # Dataset transaccional crudo (generado)
│   ├── retailmart_clean_data.csv           # Dataset procesado tras EDA
│   └── retailmart_dashboard_final.csv      # Data Mart final conectado a Looker Studio
├── notebooks/
│   ├── 01_Data_Generation.ipynb            # Script de creación de datos sintéticos
│   ├── 02_EDA_and_Feature_Engineering.ipynb# Análisis Exploratorio y limpieza
│   └── 03_XGBoost_Demand_Forecasting.ipynb # Entrenamiento y evaluación del modelo ML
├── README.md
└── requirements.txt                        # Dependencias (pandas, numpy, xgboost, faker)

```

---

## 🚀 Cómo ejecutar este proyecto

1. Clona este repositorio:
```bash
git clone https://github.com/tu-usuario/optimizacion-inventarios-retail.git

```


2. Instala las dependencias:
```bash
pip install -r requirements.txt

```


3. Ejecuta los Jupyter Notebooks en orden dentro de la carpeta `notebooks/`. El primer notebook generará los datos base y los siguientes crearán el modelo predictivo.

---

## 👨‍💻 Autor

**Juan Calos Servin López**
*Data Scientist / Especialista en Analítica de Negocios*

* [LinkedIn](https://www.linkedin.com/in/servin-l-juan-carlos/)
* [Portafolio Web](https://www.ideltah.com/)

Si este proyecto te pareció interesante o útil, ¡no dudes en dejar una ⭐ en el repositorio o contactarme por LinkedIn para debatir sobre estrategias de datos en la Cadena de Suministro!

---
