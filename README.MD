# Análisis del mercado inmobiliario peruano

![Banner](images/banner.jpg)


# Análisis del mercado inmobiliario peruano

Proyecto de análisis de datos enfocado en el mercado de alquiler de propiedades en Perú utilizando **Python, Pandas y Matplotlib**. El objetivo fue realizar un proceso completo de **limpieza, transformación, análisis exploratorio (EDA) y visualización de datos** para identificar los factores asociados al precio de los inmuebles y generar insights útiles para la toma de decisiones.

## Objetivo

Analizar un conjunto de datos de propiedades en alquiler para responder preguntas como:

* ¿Qué distritos presentan los precios promedio más altos?
* ¿Existe relación entre el precio y el área del inmueble?
* ¿Qué tipo de vivienda tiene el mayor precio promedio?
* ¿Cuál es el precio promedio por metro cuadrado?
* ¿Qué variables muestran mayor asociación con el precio?

## Dataset

* **Fuente:** Properati Perú
* **Registros analizados:** 1.079 propiedades
* **Variables:** 13 columnas (precio, ubicación, área, dormitorios, baños, mantenimiento, tipo de vivienda, año de construcción, entre otras)

## Tecnologías utilizadas

* Python
* Pandas
* NumPy
* Matplotlib
* Jupyter Notebook

## Estructura del proyecto

```text
Proyecto_Mercado_Inmobiliario/
│
├── data/
│   └── mercado_inmobiliario.csv
│
├── notebooks/
│   └── mercado_inmobiliario.ipynb
│
├── images/
│   ├── distribucion_precios.png
│   ├── top_distritos_precio.png
│   ├── top_distritos_precio_m2.png
│   ├── area_vs_precio.png
│   ├── precio_tipo_vivienda.png
│   ├── correlacion.png
│   └── boxplot_precios.png
│
├── requirements.txt
└── README.md
```

## Proceso de limpieza de datos

Se realizó un proceso de transformación para convertir variables de texto en variables numéricas:

* Eliminación de símbolos monetarios (`USD`, `S/.`)
* Conversión de precios a formato numérico
* Extracción de valores numéricos de dormitorios y baños
* Conversión del área (m²) a formato numérico
* Conversión del mantenimiento a formato numérico
* Tratamiento de valores `Consultar` como valores nulos
* Creación de la variable **Moneda**
* Extracción del **Distrito** a partir de la ubicación

## Análisis exploratorio (EDA)

Se realizaron los siguientes análisis:

* Estadísticas descriptivas
* Distribución de precios
* Distribución del área
* Precio promedio por distrito
* Precio promedio por tipo de vivienda
* Relación entre área y precio
* Correlación entre variables
* Precio por metro cuadrado
* Detección de valores atípicos

## Visualizaciones

### Top 10 distritos con mayor precio promedio

![Top distritos](images/top_distritos_precio.png)

### Distribución de precios

![Distribución precios](images/distribucion_precios.png)

### Relación entre área y precio

![Área vs precio](images/area_vs_precio.png)

### Precio promedio por tipo de vivienda

![Tipo vivienda](images/precio_tipo_vivienda.png)

### Matriz de correlación

![Correlación](images/correlacion.png)

### Precio por metro cuadrado

![Precio m2](images/top_distritos_precio_m2.png)

## Principales hallazgos

* Se analizaron **1.079 propiedades en alquiler**.
* Solo **3 registros presentaban precios no disponibles** (`Consultar`).
* La variable **área** mostró una correlación muy baja con el precio (**0.049**).
* Los **distritos** presentaron diferencias significativas en el precio promedio.
* El **precio por metro cuadrado** permitió comparar zonas independientemente del tamaño del inmueble.
* El tipo de vivienda también influyó en el precio promedio de alquiler.

## Matriz de correlación

| Variable      | Correlación con el precio |
| ------------- | ------------------------- |
| Área          | 0.049                     |
| Dormitorios   | 0.078                     |
| Baños         | 0.064                     |
| Mantenimiento | 0.026                     |

Estos resultados sugieren que **la ubicación tiene un mayor peso en el precio que las características físicas del inmueble** dentro de este conjunto de datos.

## Insights de negocio

Desde una perspectiva inmobiliaria, el análisis sugiere que:

* La **ubicación** es el principal factor asociado al precio.
* El **precio por m²** es un indicador más útil que el precio absoluto para comparar propiedades.
* Existen oportunidades para segmentar el mercado por distrito y tipo de vivienda.
* La detección de valores atípicos es importante para evitar que propiedades excepcionales distorsionen el análisis.

## Cómo ejecutar el proyecto

1. Clonar el repositorio

```bash
git clone https://github.com/YUNYTY1/Proyecto_Mercado_Inmobiliario.git
cd Proyecto_Mercado_Inmobiliario
```

2. Crear entorno virtual

```bash
python -m venv venv
```

3. Activar el entorno virtual

**Windows**

```bash
venv\Scripts\activate
```

4. Instalar dependencias

```bash
pip install -r requirements.txt
```

5. Ejecutar el notebook

Abrir:

```text
notebooks/mercado_inmobiliario.ipynb
```

## Autor

Matias Alejandro Huamani Euribe
