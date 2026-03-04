# 📊 Telecom X – Análisis de Evasión de Clientes (Churn)

**Autor:** Mauricio Medina Martinez
**Challenge:** Telecom X – Alura (Data Analytics / Data Science)  

---

## 🧠 Introducción

Este proyecto investiga de manera exhaustiva el fenómeno de la atrición de clientes (churn) en la compañía Telecom X. El propósito central es decodificar los patrones de comportamiento y los factores críticos que precipitan la cancelación de servicios.

La fuga de usuarios es un desafío estratégico para la organización, dado su impacto directo en la previsibilidad de ingresos y la estabilidad operativa. Mediante técnicas de Analítica de Datos, este estudio provee una base sólida para el diseño de estrategias de retención proactivas y el desarrollo de futuros modelos de aprendizaje automático.

Contexto: Este análisis se desarrolla en el marco del Challenge Telecom X del programa de formación de Alura, con un enfoque estrictamente educativo y de inteligencia de negocios.

---

## 🎯 Objetivos Estratégicos
Cuantificar la tasa de deserción dentro de la base de usuarios.

Determinar correlaciones entre variables categóricas y la voluntad de cancelación.

Contrastar métricas numéricas entre segmentos de clientes activos y dados de baja.

Visualizar interdependencias mediante matrices de correlación multidimensional.

Sintetizar hallazgos accionables para la optimización de la toma de decisiones.


## 🧹 Pipeline de Limpieza y Preprocesamiento
Para garantizar la integridad del análisis, se ejecutó el siguiente flujo de trabajo:

Ingesta de Datos: Extracción desde una API en formato JSON.

Estructuración: Transformación a estructuras de tipo DataFrame (Pandas).

Saneamiento: Identificación de anomalías, tratamiento de valores nulos e imputación según corresponda.

Tipado: Casteo de variables numéricas y normalización de etiquetas binarias.

Ingeniería de Características: Generación de nuevas métricas, como el cálculo de Cuentas_Diarias.


## 📊 Análisis Exploratorio de Datos (EDA)

### 🔹 Segmentación de Evasión
Se evaluó el balance de la muestra, contrastando la proporción de usuarios retenidos frente a los desertores.

### 🔹Determinantes Categóricos
El análisis revela que la modalidad de Contrato Mensual y ciertos Métodos de Pago Electrónico actúan como catalizadores de una mayor tasa de rotación.

### 🔹 Dinámica de Variables Numéricas
Mediante el uso de diagramas de caja (boxplots), se compararon métricas clave (antigüedad, cargos mensuales y totales), observando que:

Tenencia (Tenure): Los usuarios con menor tiempo de permanencia presentan una vulnerabilidad crítica al churn.

Costo Mensual: Existe una tendencia de abandono en clientes con facturaciones promedio más elevadas.

Valor de Vida (LTV): El gasto total acumulado guarda una relación intrínseca con la longevidad del contrato.

---

## 🔗 Análisis de correlación

Se realizó una matriz de correlación entre variables numéricas para identificar relaciones relevantes.

Principales hallazgos:
- La antigüedad presenta una relación inversa con el churn.
- Los cargos mensuales y diarios muestran asociación positiva con la evasión.
- El total gastado se correlaciona fuertemente con la antigüedad.

---

## 📌 Conclusiones Técnicas
El churn es un fenómeno concentrado en el segmento de nuevos suscriptores.

La rigidez contractual (contratos a largo plazo) funciona como una barrera efectiva contra la deserción.

La sensibilidad al precio es un factor determinante en la decisión de salida.

---

## 💡Recomendaciones de Negocio
Fidelización Temprana: Implementar programas de onboarding intensivo durante los primeros 90 días del cliente.

Migración Contractual: Diseñar incentivos financieros para transicionar clientes de planes mensuales a anuales.

Monitoreo Preventivo: Establecer alertas tempranas ante incrementos significativos en los cargos de facturación.

## 🛠️ Tecnologías utilizadas

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Google Colab  

---

## 📘 Nota final

Este análisis se ha desarrollado como parte integral del  Challenge Telecom X, dentro de la ruta de formación de Alura Latam. El proyecto constituye un ejercicio técnico de análisis exploratorio de datos (EDA) aplicado a un entorno de negocio real, con el propósito de fortalecer competencias analíticas y de resolución de problemas mediante el uso de herramientas de Ciencia de Datos.
