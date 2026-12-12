# Pequeñas Criaturas - Sistema de recomendaciones mediante Machine Learning

## Descripción general

El **Sistema de recomendaciones de productos de Pequeñas Criaturas** es una prueba de concepto desarrollada para explorar la aplicación de Machine Learning en la identificación de patrones de compra y la generación de recomendaciones de productos.

El módulo utiliza técnicas de análisis de asociación para identificar productos que suelen aparecer juntos dentro de una misma compra. A partir de estas relaciones, permite generar sugerencias de productos que podrían complementar los intereses de los clientes de la tienda virtual.

El desarrollo se realiza mediante Python y la biblioteca MLxtend, utilizando el algoritmo **Apriori** y las reglas de asociación.

La prueba de concepto funciona de manera independiente en Google Colab y utiliza un conjunto de datos simulado construido tomando como referencia los productos y las categorías del proyecto Pequeñas Criaturas.

Actualmente, el módulo permite procesar las transacciones, identificar conjuntos frecuentes, generar reglas de asociación, consultar recomendaciones y visualizar los resultados. Su integración con la aplicación web desarrollada en PHP y MySQL se contempla como una posible mejora posterior.

## Objetivo

Desarrollar un prototipo que permita identificar asociaciones entre los productos de Pequeñas Criaturas mediante el análisis de transacciones y utilizar los patrones encontrados para generar recomendaciones de productos.

## Tecnología y herramientas utilizadas

- **Python:** lenguaje de programación utilizado para desarrollar el procesamiento de datos y la lógica de recomendaciones.
- **Google Colab:** entorno de ejecución utilizado para desarrollar y ejecutar el notebook.
- **Pandas:** biblioteca utilizada para cargar, organizar, consultar y transformar los datos.
- **MLxtend:** biblioteca de Python que proporciona las herramientas para preparar las transacciones, aplicar Apriori y generar reglas de asociación.
- **Apriori:** algoritmo utilizado para identificar conjuntos frecuentes de productos dentro de las transacciones.
- **TransactionEncoder:** herramienta de MLxtend utilizada para transformar las listas de productos en una matriz de valores booleanos.
- **Matplotlib:** biblioteca utilizada para generar las visualizaciones de los resultados.
- **Excel:** formato utilizado para almacenar el conjunto de datos de prueba.
- **Git y GitHub:** herramientas utilizadas para el control de versiones y el alojamiento del código fuente.

## Estructura del proyecto

El módulo está organizado alrededor de un notebook de Python y un archivo Excel que contiene los datos utilizados durante el análisis.

```text
recomendaciones_pequenas_criaturas/

│
├── Prueba_concepto_Recomendaciones_Pequenas_Criaturas.ipynb
│
├── Dataset_simulado_Pequenas_Criaturas.xlsx
│
└── README.md
```

### Organización de los archivos

- **Prueba_concepto_Recomendaciones_Pequenas_Criaturas.ipynb:** contiene el desarrollo del prototipo, la carga y preparación de los datos, la aplicación del algoritmo Apriori, la generación de reglas de asociación, la función de recomendaciones, las pruebas y las visualizaciones.
- **Dataset_simulado_Pequenas_Criaturas.xlsx:** contiene la información de las compras y los productos utilizada para realizar el análisis.
- **README.md:** contiene la documentación general del módulo, sus tecnologías, funcionamiento, requisitos e instrucciones de ejecución.

## Conjunto de datos

Para desarrollar y probar el prototipo se utilizó un conjunto de datos simulado, elaborado tomando como referencia los productos y las categorías del proyecto Pequeñas Criaturas.

El dataset contiene:

| Característica | Cantidad |
|---|---:|
| Compras simuladas | 300 |
| Clientes ficticios | 30 |
| Productos | 12 |
| Registros de detalle de compra | 717 |

El archivo Excel contiene las siguientes hojas:

- **Compras:** contiene los registros de los productos incluidos en cada compra, junto con el identificador de compra, identificador de cliente, fecha, nombre del producto, categoría y cantidad.
- **Productos:** contiene el listado de productos y sus respectivas categorías.
- **LEEME:** presenta información general sobre el conjunto de datos.

Las transacciones y los clientes son ficticios. Los nombres y las categorías de los productos toman como referencia el catálogo de Pequeñas Criaturas. Por lo tanto, los resultados obtenidos corresponden exclusivamente al escenario de prueba y no representan el comportamiento real de compra de los clientes.

## Funcionamiento del sistema de recomendaciones

El procesamiento se desarrolla mediante las siguientes etapas:

### 1. Carga y exploración de los datos

Se utiliza Pandas para leer el archivo Excel, consultar los registros y revisar la estructura de la información.

Durante esta etapa se identifican los campos necesarios para el análisis, especialmente el identificador de compra y el nombre de los productos.

### 2. Preparación de las transacciones

Los registros se agrupan por identificador de compra para reunir los productos que pertenecen a una misma transacción.

Posteriormente, mediante TransactionEncoder de MLxtend, las listas de productos se transforman en una matriz de valores booleanos. Cada fila representa una compra y cada columna representa un producto.

Esta transformación permite identificar la presencia o ausencia de los productos en cada transacción.

### 3. Identificación de conjuntos frecuentes

Se aplica el algoritmo Apriori para encontrar combinaciones de productos que aparecen juntas dentro de las compras.

Para el desarrollo de esta prueba se estableció un soporte mínimo de **0,05 (5 %)**.

Esto significa que una combinación debe aparecer al menos en 15 de las 300 compras para ser considerada frecuente.

### 4. Generación de reglas de asociación

A partir de los conjuntos frecuentes se generan reglas que permiten identificar relaciones entre productos.

Para interpretar estas relaciones se utilizan las siguientes medidas:

- **Soporte (Support):** indica la proporción de compras que contienen los productos relacionados.
- **Confianza (Confidence):** indica la proporción de compras que contienen el producto o conjunto de origen y que también incluyen el producto recomendado.
- **Lift:** permite comparar la frecuencia de una asociación con la frecuencia habitual del producto recomendado. Un valor superior a uno indica una asociación positiva.

Para esta prueba se estableció una confianza mínima de **0,50 (50 %)** al generar las reglas.

### 5. Generación de recomendaciones

Se implementó la función `recomendar_productos()`, encargada de recibir el nombre de un producto y consultar las reglas de asociación obtenidas.

La función identifica las reglas cuyo antecedente contiene el producto consultado y que está compuesto por un solo elemento.

Posteriormente, organiza las recomendaciones según los valores de confianza y lift, y devuelve los productos sugeridos junto con sus respectivas métricas de soporte, confianza y lift.

También se incorporó una consulta interactiva que permite seleccionar un producto del catálogo y visualizar las recomendaciones generadas.

### 6. Visualización de resultados

Se utilizaron gráficas para facilitar la interpretación de los resultados:

- Frecuencia de compra por producto.
- Confianza de las reglas de asociación.
- Soporte de las reglas de asociación.

Estas visualizaciones permiten comparar los productos y las relaciones identificadas durante el análisis.

## Instalación y ejecución

### Requisitos previos

Para ejecutar el módulo se requiere:

- Una cuenta de Google para acceder a Google Colab.
- El archivo del notebook en formato `.ipynb`.
- El archivo Excel con el dataset simulado.
- Conexión a Internet para utilizar Google Colab.

No es necesario instalar Python ni configurar un entorno local para ejecutar la prueba de concepto en Google Colab.

### 1. Obtener los archivos del proyecto

Clonar o descargar el repositorio desde GitHub.

Verificar que estén disponibles los siguientes archivos:

```text
Prueba_concepto_Recomendaciones_Pequenas_Criaturas.ipynb
Dataset_simulado_Pequenas_Criaturas.xlsx
```

### 2. Abrir el notebook en Google Colab

Ingresar a:

https://colab.research.google.com/

Seleccionar la opción **Archivo → Subir notebook** y cargar el archivo:

```text
Prueba_concepto_Recomendaciones_Pequenas_Criaturas.ipynb
```

### 3. Cargar el conjunto de datos

Una vez abierto el notebook, cargar el archivo Excel en el entorno de Google Colab.

Para ello, utilizar el panel de archivos de la izquierda y seleccionar la opción de subir archivo.

El archivo debe conservar el siguiente nombre:

```text
Dataset_simulado_Pequenas_Criaturas.xlsx
```

Esto permite que coincida con la ruta definida en el código:

```python
archivo = "/content/Dataset_simulado_Pequenas_Criaturas.xlsx"
```

### 4. Ejecutar el notebook

Ejecutar las celdas en el orden establecido, desde la carga del dataset hasta las pruebas de funcionamiento y las visualizaciones.

El notebook contiene las instrucciones y el código necesarios para realizar cada etapa del procesamiento.

Al finalizar, se podrá consultar el catálogo de productos, seleccionar uno y visualizar las recomendaciones generadas junto con sus métricas.

## Resultados obtenidos

La aplicación del algoritmo Apriori permitió identificar combinaciones frecuentes y generar reglas de asociación entre los productos del dataset.

Entre las relaciones encontradas se destacan:

| Producto consultado | Producto recomendado | Confianza | Soporte | Lift |
|---|---|---:|---:|---:|
| Gatito amigurumi | Llavero de corazón | 90,77 % | 19,67 % | 2,08 |
| Girasol Tejido | Ramo de Tulipanes | 89,19 % | 11,00 % | 3,62 |
| Osito tejido | Flor tejida | 74,07 % | 13,33 % | 1,76 |
| Vaquita Muu | Llavero de corazón | 66,67 % | 12,67 % | 1,53 |
| Dino Amigurumi | Bolso Tejido Rosa | 92,59 % | 8,33 % | 8,42 |

Estos resultados permiten comprobar el funcionamiento de la prueba de concepto y muestran cómo las reglas de asociación pueden utilizarse para generar recomendaciones a partir de las transacciones.

Los porcentajes y valores corresponden exclusivamente al dataset simulado utilizado durante el desarrollo.

## Pruebas realizadas

Se realizaron pruebas para comprobar las diferentes etapas del prototipo:

- Carga y lectura del archivo Excel.
- Exploración de los registros y revisión de la estructura del dataset.
- Agrupación de productos por identificador de compra.
- Transformación de las transacciones mediante TransactionEncoder.
- Identificación de conjuntos frecuentes mediante Apriori.
- Generación de reglas de asociación con soporte, confianza y lift.
- Consulta de recomendaciones para diferentes productos del catálogo.
- Visualización de la frecuencia de compra y de las métricas de asociación.

Para comprobar el funcionamiento de la función de recomendaciones se realizaron consultas con los siguientes productos:

- Osito tejido.
- Girasol Tejido.
- Vaquita Muu.
- Dino Amigurumi.
- Muñeca personalizada.

En estas pruebas se obtuvieron recomendaciones para los productos consultados, acompañadas de sus respectivas métricas.

## Limitaciones y posibles mejoras

La implementación actual presenta algunas limitaciones:

- La función de recomendaciones utiliza reglas cuyo antecedente contiene un solo producto, por lo que todavía no aprovecha asociaciones que requieren una combinación de dos o más productos.
- Las reglas se calculan durante la ejecución del análisis y no se actualizan automáticamente cuando se registra una nueva compra.
- Los resultados dependen de los parámetros establecidos para el soporte y la confianza mínimos.
- El prototipo funciona de manera independiente en Google Colab y todavía no está conectado con la base de datos ni con la interfaz de la tienda virtual.
- Los resultados se obtuvieron con transacciones simuladas, por lo que todavía no se ha evaluado su comportamiento con compras reales.

Como posibles mejoras se plantea:

- Ampliar la función para trabajar con antecedentes que contengan varios productos.
- Implementar un proceso de actualización periódica de las reglas de asociación.
- Evaluar diferentes valores de soporte y confianza para comparar los resultados.
- Integrar el procesamiento con la base de datos MySQL de Pequeñas Criaturas.
- Incorporar las recomendaciones en la interfaz de la tienda virtual desarrollada en PHP.
- Evaluar las recomendaciones con información real para determinar su utilidad en el comportamiento de compra de los clientes.

## Consideraciones éticas y protección de datos

La prueba de concepto se desarrolló utilizando clientes y transacciones ficticias, por lo que no fue necesario procesar información personal de compradores reales.

Para una futura integración con la tienda se deberá limitar el acceso a los registros de compra, proteger la información almacenada y utilizar únicamente los datos necesarios para generar las recomendaciones.

Las sugerencias deberán funcionar como una herramienta de apoyo para que los clientes descubran otros productos, sin restringir su libertad de elección.

## Estado actual del módulo

El módulo cuenta con una prueba de concepto funcional que permite cargar y procesar el dataset, identificar conjuntos frecuentes, generar reglas de asociación, consultar recomendaciones y visualizar los resultados.

Actualmente, el desarrollo se encuentra en una etapa experimental e independiente de la aplicación web principal.

La integración con PHP y MySQL, así como la actualización automática de las recomendaciones, se consideran pasos posteriores.

## Repositorio

El código fuente, el notebook y el conjunto de datos se encuentran disponibles en el repositorio:

https://github.com/KamiloM3491/prueba_concepto.git