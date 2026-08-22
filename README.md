# Clasificación de observaciones astronómicas con Deep Learning

Proyecto de Deep Learning enfocado en la clasificación de observaciones astronómicas. El trabajo fue desarrollado en dos etapas: primero mediante una red neuronal convolucional convencional y posteriormente extendiendo el modelo para incorporar estimación de incertidumbre mediante redes neuronales bayesianas.

## Autor

**Carlos Álvarez Norambuena**

## Descripción general

Este repositorio contiene dos trabajos relacionados centrados en la clasificación de estampillas de imágenes astronómicas.

El proyecto estudia tanto el desempeño predictivo como la estimación de incertidumbre. En la primera etapa se compara un modelo clásico de Machine Learning con una red neuronal convolucional. En la segunda etapa se extiende esta arquitectura mediante capas bayesianas y técnicas de calibración.

Se mantienen los notebooks e informes originales, junto con un entorno basado en Docker para facilitar la reproducción de los experimentos.

## Estructura del repositorio

```text
.
├── .devcontainer/
├── tarea_1/
│   ├── notebook_tarea_1.ipynb
│   ├── Informe Carlos Álvarez.pdf
│   ├── matrix.png
│   ├── model.pth
│   └── predicted.csv
│
├── tarea_2/
│   ├── Tarea_2.ipynb
│   └── informe_tarea_2_deep_learning.pdf
│
├── Dockerfile
├── requirements.txt
└── README.md
```

Los datasets serializados en archivos `.pkl` no se incluyen en el repositorio.

## Parte 1 — Clasificación de observaciones astronómicas

La primera etapa aborda un problema de clasificación supervisada utilizando pequeñas imágenes astronómicas multicanal.

Se consideran dos aproximaciones:

* **Random Forest**, utilizado como modelo base de Machine Learning.
* **Red neuronal convolucional (CNN)**, diseñada para aprovechar directamente la estructura espacial de las observaciones.

La CNN obtiene un desempeño considerablemente superior al modelo base.

El notebook incluye:

* Carga y preprocesamiento de datos.
* Exploración del dataset.
* Separación en conjuntos de entrenamiento, validación y prueba.
* Data augmentation.
* Random Forest como baseline.
* Diseño de la arquitectura CNN.
* Ajuste de hiperparámetros.
* Entrenamiento y validación.
* Evaluación mediante métricas de clasificación.
* Matriz de confusión.
* Generación de predicciones finales.

También se incluye el informe original y el modelo entrenado.

## Parte 2 — Redes neuronales bayesianas e incertidumbre

La segunda etapa extiende el clasificador anterior incorporando componentes de una **Bayesian Neural Network (BNN)** con el objetivo de estimar incertidumbre predictiva.

En lugar de transformar toda la CNN en una arquitectura bayesiana, la solución final utiliza un modelo híbrido compuesto por:

* Capas convolucionales deterministas para extracción de características.
* Capas fully connected bayesianas.
* Muestreo Monte Carlo durante inferencia.

También se estudiaron diferentes formas de introducir incertidumbre en la arquitectura y técnicas destinadas a mejorar la calibración de las probabilidades producidas por el modelo.

Entre los conceptos explorados se encuentran:

* Capas bayesianas.
* Inferencia variacional.
* Regularización mediante divergencia KL.
* Inferencia mediante muestreo Monte Carlo.
* Incertidumbre predictiva.
* Arquitecturas híbridas deterministas/bayesianas.
* Temperature Scaling.
* Métricas de calibración.

También se experimentó con una arquitectura completamente bayesiana, incluyendo las capas convolucionales. Sin embargo, esta alternativa presentó un entrenamiento más inestable y un desempeño inferior a la arquitectura híbrida utilizada finalmente.

## Entorno de ejecución

El proyecto puede ejecutarse utilizando el entorno Docker incluido en el repositorio.

Actualmente el contenedor utiliza:

* Python 3.11.
* PyTorch 2.7.1.
* CUDA 12.8.
* Jupyter.
* NumPy.
* Pandas.
* Matplotlib.
* SciPy.
* Scikit-learn.

La ejecución mediante GPU está configurada utilizando NVIDIA Container Toolkit.

## Ejecución mediante VS Code Dev Containers

La forma recomendada de ejecutar el proyecto es mediante la extensión **Dev Containers** de Visual Studio Code.

Después de clonar el repositorio:

1. Abrir el repositorio en VS Code.
2. Instalar la extensión **Dev Containers**.
3. Ejecutar:

```text
Dev Containers: Reopen in Container
```

4. Abrir alguno de los notebooks.
5. Seleccionar el entorno de Python proporcionado por el contenedor como kernel.

A partir de ese momento, los notebooks pueden ejecutarse normalmente desde VS Code.

## Informes

Los informes originales correspondientes a ambas etapas se encuentran dentro de sus respectivos directorios.

Estos contienen una descripción más detallada de la metodología utilizada, los experimentos realizados, los resultados obtenidos y las conclusiones de cada trabajo.

## Notas

El repositorio conserva los notebooks experimentales y resultados originales de ambos trabajos.

Los archivos `.pkl` que contienen los datasets no se incluyen debido a su tamaño y a que corresponden a datos utilizados durante los experimentos.

La configuración mediante Docker fue añadida posteriormente para facilitar la ejecución del proyecto en sistemas actuales y mejorar su reproducibilidad, manteniendo los notebooks cercanos a las versiones originales utilizadas durante el desarrollo.
