
![banner notebooks](https://github.com/user-attachments/assets/e47ac2de-26ed-4a2c-8bb7-b053546dd0df)


# Proyecto 1 - Analítica de textos

- ### Estudiante 1: Hernán Ramírez
- ### Estudiante 2: Juan Felipe Camelo
- ### Estudiante 3: Mauricio Urrego Vásquez

# Proyecto 1 ETAPA 2

En esta sección se presenta una descripción de nuestra propuesta para el desarrollo del Proyecto 1 de BI - Analítica de textos, Etapa 2.

Esta sección se divide en:

1. Aumentación de datos y reentrenamiento del modelo.
2. Proceso de automatización del proceso de preparación de datos, construcción del modelo, persistencia del modelo y acceso por medio de API.
3. Desarrollo de la aplicación y justificación
4. Resultados
5. Trabajo en equipo. 


Así mismo se referencian los principales archivos: 

- El notebook con la aumentación de datos y el pipeline se encuentra en: [notebook aumentación](https://github.com/BI-organization/Proyecto1/blob/main/Proyecto1_2.ipynb)
- El código de la API se encuentra en: [Código API](https://github.com/BI-organization/Proyecto1/tree/main/Deployment)
- Para desplegar la aplicación sigas las instrucciones del readme

# 1 Aumentación de datos y reentrenamiento del modelo

### 1.1 Aumentación de datos con prompting

Para mejorar la representación de la clase minoritaria relacionada con el ODS 1 (“Poner fin a la pobreza en todas sus formas en todo el mundo”), se aplicó una estrategia de enriquecimiento de datos mediante prompting. Esta técnica consistió en generar automáticamente nuevos textos utilizando un modelo de lenguaje avanzado (GPT-4o), solicitando crear lotes de textos coherentes y realistas en español, cada uno con entre 30 y 80 palabras, directamente relacionados con el objetivo específico. De esta manera, se incrementó el volumen de datos disponibles para entrenar el modelo, reduciendo el desbalance de clases y fortaleciendo su capacidad de generalización.

Los textos generados se consolidaron en un DataFrame y se etiquetaron con la clase correspondiente, luego se combinaron con el conjunto de datos original. Este conjunto ampliado se dividió en subconjuntos de entrenamiento y prueba, garantizando que el modelo pudiera aprender patrones más representativos de la clase minoritaria y evaluar su desempeño de manera más robusta. Esta estrategia permitió mejorar la cobertura de los ejemplos relacionados con el ODS 1, manteniendo la coherencia y relevancia de los textos utilizados para el reentrenamiento.

El código de esta parte se encuentra en [notebook aumentación](https://github.com/BI-organization/Proyecto1/blob/main/Proyecto1_2.ipynb).

### 1.2 Comparación de modelos

A continuación se muestra una tabla comparativa de las métricas de evaluación sobre el conjunto de prueba para el modelo sin aumentación de datos y el modelo con aumentación, evidenciando las mejoras alcanzadas tras el reentrenamiento:</p>

Clase | Métrica | Modelo sin aumentación | Modelo con aumentación
-- | -- | -- | --
1 | Precision | 0.90 | 0.98
  | Recall | 0.86 | 0.97
  | F1-score | 0.88 | 0.98
3 | Precision | 0.87 | 0.97
  | Recall | 0.97 | 0.97
  | F1-score | 0.92 | 0.97
4 | Precision | 0.97 | 0.97
  | Recall | 0.91 | 0.98
  | F1-score | 0.94 | 0.98
Promedio | Accuracy | 0.92 | 0.98
  | F1-score avg | 0.92 | 0.98


Los resultados muestran que la estrategia de aumentación de datos mediante prompting tuvo un impacto positivo significativo en el desempeño del modelo. La clase minoritaria (ODS 1) fue la más beneficiada, ya que el F1-score aumentó de 0.88 a 0.98, indicando que el modelo aprendió mejor a identificar correctamente opiniones relacionadas con la pobreza. Para las clases 3 y 4, aunque ya contaban con un buen desempeño, también se observó una mejora en recall y F1-score, lo que evidencia que el reentrenamiento con datos sintéticos no solo ayudó a equilibrar el modelo, sino que también fortaleció su capacidad de generalización.

La precisión, recall y F1-score promedio pasaron de 0.92 a 0.98, reflejando una mejora sustancial en la exactitud global del modelo al clasificar textos relacionados con los ODS seleccionados. Esto demuestra que la generación de datos sintéticos puede ser una herramienta efectiva para superar problemas de desbalance de clases.

## 2 Proceso de automatización y desarrollo de la API

### 2.1 Pipeline y Endpoints

Para permitir el acceso y uso del modelo analítico por parte de usuarios finales, se desarrolló una API REST utilizando **FastAPI**, que facilita tanto la predicción de nuevas instancias de texto como el reentrenamiento del modelo con datos adicionales. La API cuenta con 2 endpoints: uno para recibir textos individuales o en batch y devolver las predicciones con su probabilidad asociada, otro para reentrenar el modelo mediante un conjunto de datos enviado desde la interfaz o un archivo Excel/CSV, y páginas HTML para interactuar con la aplicación de manera gráfica (`home`, `gui`, `retrain`).

El reentrenamiento se realiza integrando los nuevos datos con el dataset histórico, dividiendo los datos en entrenamiento y prueba, ajustando el pipeline completo del modelo y persistiendo el modelo actualizado en disco. Este flujo asegura que cada reentrenamiento genere métricas de evaluación (precisión, recall, F1-score) y que la versión más reciente del modelo esté disponible para predicciones futuras. Para facilitar el despliegue y la portabilidad, la API fue encapsulada en un **contenedor Docker**, lo que permite ejecutarla de manera consistente en cualquier entorno y simplifica su instalación y escalabilidad. La combinación de FastAPI y Docker asegura que la solución sea replicable.

El código de esta parte lo encontramos en [Código API](https://github.com/BI-organization/Proyecto1/tree/main/Deployment)

### 2.2 Definiciones de reentrenamiento

A continuación se presentan tres enfoques diferentes para el reentrenamiento:

**1. Reentrenamiento completo (Full Retraining)** [referencia](https://mhmohapatra.medium.com/retrain-or-refresh-updating-machine-learning-models-the-right-way-820098a9a3b2)

Consiste en entrenar nuevamente el modelo utilizando todo el conjunto de datos, combinando los datos históricos y los nuevos datos recibidos.

* **Ventajas:**

  * Permite que el modelo aproveche toda la información disponible, manteniendo consistencia y equilibrio.
  * Mejora la capacidad de generalización al incluir todos los ejemplos previos y nuevos.
* **Desventajas:**

  * Puede ser costoso en términos de tiempo y recursos computacionales si el dataset es grande.
  * Requiere almacenamiento y procesamiento de todo el dataset histórico.

**2. Reentrenamiento incremental (Incremental Learning / Online Learning)** [referencia](https://mhmohapatra.medium.com/retrain-or-refresh-updating-machine-learning-models-the-right-way-820098a9a3b2)

El modelo se actualiza únicamente con los nuevos datos, sin necesidad de volver a entrenar con todo el histórico.
* **Ventajas:**

  * Menor consumo de tiempo y recursos computacionales.
  * Permite adaptarse rápidamente a cambios recientes en los datos.
* **Desventajas:**

  * Puede perder información importante del dataset histórico si no se gestiona cuidadosamente.
  * Riesgo de degradación del desempeño si los nuevos datos son poco representativos.

**3. Reentrenamiento parcial o por submuestras (Mini-batch Retraining)** [referencia](https://medium.com/@nasuhcanturker/batching-and-mini-batch-making-your-deep-learning-model-work-efficiently-1bb5d3481eda)

Se selecciona un subconjunto representativo del histórico junto con los nuevos datos para reentrenar el modelo.
* **Ventajas:**

  * Balance entre eficiencia y conservación de información histórica.
  * Reduce el tiempo de entrenamiento en comparación con el reentrenamiento completo.
* **Desventajas:**

  * Selección del subconjunto puede ser compleja y afectar el desempeño si no es representativa.
  * No siempre garantiza que todas las tendencias históricas se mantengan.

**Conclusión y enfoque implementado en el proyecto:**
En este proyecto se eligió **el reentrenamiento completo (Full Retraining)**, combinando los datos históricos con los nuevos textos ingresados por el usuario o subidos en archivos. Esta estrategia se escogió porque garantiza que el modelo mantenga toda la información previamente aprendida y se beneficie del aumento de datos generados mediante prompting y las nuevas entradas de datos, asegurando un desempeño consistente para la clasificación de textos según los ODS 1, 3 y 4. Aunque requiere más tiempo de procesamiento que los otros enfoques, esta opción es más confiable para mantener la calidad y coherencia del modelo en un entorno de aplicación real.

## 3. Desarrollo de la aplicación y justificación

### 3.1 Justificación y proceso de negocio

El usuario principal de la aplicación podría ser un analista o coordinador de políticas públicas dentro del Fondo de Población de las Naciones Unidas (UNFPA) o de otras entidades gubernamentales y organizaciones que participan en procesos de planificación participativa territorial. Este rol se encarga de recolectar, analizar y clasificar opiniones ciudadanas relacionadas con problemáticas sociales y de desarrollo, especialmente aquellas vinculadas a los ODS 1, 3 y 4.

La aplicación se conecta directamente con el proceso de análisis de información textual, automatizando la clasificación de grandes volúmenes de opiniones ciudadanas y asignándolas a los ODS correspondientes, además de proporcionar métricas de confianza sobre cada predicción. Esto permite generar reportes y recomendaciones basadas en la voz de la ciudadanía, apoyando la toma de decisiones informadas y la planificación de políticas públicas.

La importancia de la aplicación para este rol radica en que mejora la eficiencia, reduciendo drásticamente el tiempo que un analista requeriría para revisar manualmente cientos de opiniones. Por último, gracias al reentrenamiento continuo, la aplicación se mantiene actualizada con nuevas tendencias de opinión, asegurando que las decisiones reflejen la realidad cambiante del contexto local.


### 3.2 Preguntas

**Recursos informáticos requeridos:**

Para entrenar y reentrenar el modelo analítico se requiere un equipo con capacidad suficiente para procesamiento de datos y aprendizaje automático, incluyendo CPU de múltiples núcleos (8 o más) y memoria RAM adecuada para manejar el dataset combinado (original más datos generados). La ejecución de predicciones en la API es más ligera y puede realizarse en servidores con recursos aceptables, ya que el ingreso de texto sobre un modelo preentrenado no es muy intensiva computacionalmente. La persistencia del modelo se realiza mediante archivos binarios (`.joblib`) y el almacenamiento de datasets históricos en archivos Excel o CSV. El despliegue de la aplicación se realiza mediante FastAPI, construyendo endpoints REST, y se encapsula en un contenedor Docker, lo que facilita la portabilidad y la ejecución consistente en cualquier servidor que soporte Docker.

**Integración con la organización:**

La aplicación se integrará como una herramienta interna para analistas de políticas públicas, conectando directamente con el flujo de trabajo de análisis de información textual. Los usuarios podrán ingresar nuevas opiniones manualmente o mediante carga de archivos, obtener predicciones sobre los ODS correspondientes y generar reportes que alimenten la toma de decisiones estratégicas. El diseño modular de FastAPI permite que se conecte con procesos existentes de planeación participativa, sirviendo como un soporte adicional que automatiza tareas repetitivas y agiliza la clasificación de opiniones ciudadanas.

**Riesgos para el usuario final:**

Entre los riesgos asociados al uso de la aplicación se encuentran la interpretación incorrecta de resultados, ya que aunque el modelo proporciona probabilidades de predicción, el usuario podría asumir un resultado absoluto sin considerar la incertidumbre del modelo. También existe el riesgo de dependencia del modelo, dado que la aplicación no reemplaza la revisión experta; decisiones críticas tomadas únicamente con base en predicciones automáticas podrían ser incompletas. Además, errores en los datos ingresados, como archivos con formato incorrecto o datos inconsistentes, podrían generar fallas en la predicción o en el reentrenamiento. Asimismo, la seguridad y privacidad de los datos es un riesgo importante, ya que se manejan opiniones ciudadanas, por lo que se debe garantizar el acceso controlado y la protección de información.


### 4. Video

En el siguiente link se encuentra el video con la explicación del proyecto: [Video](https://uniandes-my.sharepoint.com/:f:/g/personal/o_urregov_uniandes_edu_co/Eu8jKiVvNM5EuncBilE0868Bh0eNpy5_5eId-AhBqRiFiA?e=raOORi)

### 5. Trabajo en equipo


**Juan Felipe Camelo – Ingeniero de datos:** Construyó y automatizó el modelo analítico, gestionó la preparación de datos y el reentrenamiento con datos aumentados. Trabajó aproximadamente **25 horas**, concentrando esfuerzo durante la semana de receso y los días de entrega. Su reto principal fue generar textos relevantes mediante prompting, solucionado ajustando los prompts y validando los lotes.

**Hernán Ramírez – Ingeniero de software:** Lideró el diseño y desarrollo de la aplicación web, integrando la API. Dedicó **35 horas**, con mayor intensidad en la semana de entrega. Su reto fue asegurar la robustez de la aplicación y del reentrenamiento, resuelto con validaciones en los endpoints.

**Mauricio Urrego – Líder y documentación:** Coordinó reuniones, asignación de tareas y seguimiento del proyecto, además de elaborar la documentación y  y generando el video de resultados. Trabajó **30 horas**, especialmente en los días previos a la entrega. Su reto fue mantener sincronizados código y documentación, y verificación de errores.

**Distribución de puntos (100 puntos):** Juan Felipe 33, Hernán 34, Mauricio 33. Se identificó como mejora documentar cambios en tiempo real y aumentar pruebas conjuntas.

**Reuniones realizadas:** No hubo reuniones realizadas, pero hubo constante comunicación por WhatsApp, en la que se definían los plazos para cada tarea. Primero se realizó toda la parte de ingeniería de datos, posteriormente se desarrolló la aplicación y por último la documentación. Entre los retos encontrados, está la utilización de nuevas herramientas como Docker o FastAPI. Así como el debuggeo de errores con estas plataformas. Asimismo, hubo retos en la definición del reentrenamiento.

**Uso IA:** Se utilizó modelos de IA generativa como ChatGPT y Gemini para generación de datos sintéticos, apoyo en la ingeniería de datos, el desarrollo de la API e interpretación de resultados. 


------------------------------------------------------------

# Proyecto 1 ETAPA 1


En esta sección se presenta una descripción de nuestra propuesta para el desarrollo del Proyecto 1 de BI - Analítica de textos, Etapa 1.

Esta sección se divide en:

1. Documentación del proceso de aprendizaje automático.
2. Entendimiento y preparación de los datos
3. Modelado y evaluación
4. Resultados
5. Trabajo en equipo

Así mismo se referencian los principales archivos: 

- El notebook con el preprocesamiento de los datos, la aplicación de los modelos y el pipeline se encuentra en: [notebook](https://github.com/BI-organization/Proyecto1/blob/main/Proyecto1.ipynb)
- Las predicciones se encuentran en [datos predicciones](https://github.com/BI-organization/Proyecto1/blob/main/Datos%20de%20prueba_proyecto%20(predicciones).xlsx)
- El pipeline exportado se encuentra en [pipeline](https://github.com/BI-organization/Proyecto1/blob/main/model.joblib)


En el siguiente canvas de aprendizaje automático se documenta y estructura el proyecto de machine learning. Puede consultar el documento con este [link](https://uniandes-my.sharepoint.com/:w:/g/personal/o_urregov_uniandes_edu_co/EXYTzDAsR5hKqHiRLWi6bQUBgKW4C6uzLaJGDYmKVaB-gw?e=oCvgKP).

![CANVAS](https://github.com/user-attachments/assets/3bc3b9ce-bd6a-400d-b142-02513b1c2ff5)


# 2. Entendimiento y preparación de los datos

La etapa de entendimiento y preparación de los datos se realizó en distintas tareas clave que se explicarán a continuación. Primero, se hizo una caracterización de los datos para entender cómo eran los textos sobre los cuales se iba a trabajar, encontrando una muestra de 2424 registros, cada uno con su ODS asociado. Se construyeron métricas adicionales como el conteo de caracteres y la longitud de palabras, para identificar variabilidad y posibles valores atípicos. Luego se tokenizaron los textos para facilitar la limpieza, eliminando signos de puntuación, caracteres especiales y estandarizando a minúsculas, reemplazando los números por su forma textual y se eliminaron palabras de uso común pero que no aportan información al contenido del texto (por ejemplo conectores). Posteriormente se realizó una lematización y se mantuvieron las raíces de las palabras para reducir la redundancia asociada a sufijos y prefijos. Finalmente se usaron varios mecanismos de representación numérica para vectorizar la información de los textos, pero se optó por usar TF-IDF y Word Embedding

En la siguiente imagen se observa el texto antes de hacer la representación numérica:

<img width="546" height="244" alt="image" src="https://github.com/user-attachments/assets/8ed0c683-9923-4b0e-b3de-378dc8e09229" />



# 3. Modelado y evaluación

En este proyecto se entrenaron varios modelos para clasificar opiniones ciudadanas relacionadas con los Objetivos de Desarrollo Sostenible 1, 3 y 4. A continuación se describen los modelos implementados:  

## A. Bayes Ingenuo

Bayes Ingenuo es un clasificador probabilístico basado en el teorema de Bayes, que asume independencia entre las palabras de los textos. A pesar de esta simplificación, suele ser efectivo en tareas de clasificación de texto.  

**Resultados:**  
El modelo alcanzó un accuracy de 91% y un F1-score promedio de 0.905. El desempeño por clase muestra que funciona muy bien en ODS 4, razonablemente bien en ODS 3 y con cierta dificultad en ODS 1, donde el recall es más bajo, indicando que algunos ejemplos se subestiman.  

| Clase | Precision | Recall | F1-score | Support |
|-------|----------|--------|----------|---------|
| 1     | 1.00     | 0.68   | 0.81     | 101     |
| 3     | 0.91     | 0.93   | 0.92     | 179     |
| 4     | 0.88     | 1.00   | 0.94     | 205     |

**Accuracy:** 0.91  
**Macro avg:** Precision 0.93, Recall 0.87, F1-score 0.89  
**Weighted avg:** Precision 0.92, Recall 0.91, F1-score 0.91  


**Matriz de confusión:**

Para el Bayes Ingenuo, se observa que la clase ODS 1 presenta mayor confusión: de 101 ejemplos, 69 fueron clasificados correctamente, mientras que 32 se asignaron incorrectamente a ODS 3 o 4. Esto indica que el modelo tiende a subestimar la clase pobreza/ingresos (ODS 1). La clase ODS 3 muestra un desempeño equilibrado, con 167 de 179 ejemplos clasificados correctamente y pocos errores hacia ODS 4. La clase ODS 4 se clasifica casi perfectamente, con todos los ejemplos correctamente identificados, lo que evidencia que cuando los patrones en los datos son claros, el modelo funciona muy bien.

<img width="623" height="481" alt="image" src="https://github.com/user-attachments/assets/e763de26-6374-42cd-ba5d-94751a7a9897" />

**Palabras más influyentes por clase:**

Respecto a las palabras más influyentes, en Bayes Ingenuo se observa que los términos más asociados a cada clase reflejan claramente sus temáticas:

- ODS 1: palabras como hog, pobr, infantil, ingreso y pobreza indican que la clase se centra en pobreza e ingresos infantiles.

- ODS 3: enfermedad, calidad, servicio, atencion y salud muestran que esta clase abarca temas de salud y calidad de atención.

- ODS 4: doc, estudiantes, educac, educacion y escuela reflejan un enfoque en educación y estudiantes. 

## B. Regresión Logística

El segundo algoritmo elegido fue Regresión logística, el cual estima la probabilidad de pertenencia a cada clase y de tal forma clasifica un nuevo elemento analizado, este algoritmo es útil en problemas de multiclase porque asigna probabilidades a cada etiqueta y selecciona la más probable. Utilizando la implementación de Scikit-learn se definieron los siguientes parámetros: 
*  max_iter=300: aumenta el número de iteraciones para asegurar la convergencia, ya que con texto y TF-IDF los datos suelen ser de alta dimensión.
*  solver="saga": adecuado para datasets grandes y dispersos, que suele ser la distribución obtenida de TF-IDF
*  multi_class="multinomial": activa la versión softmax, que maneja múltiples clases en lugar de un esquema uno-contra-resto.
*  class_weight="balanced": ajusta automáticamente el peso de cada clase de acuerdo con su frecuencia, útil cuando hay desbalance.

Por otro lado, se realizó control sobre el hiperparámetro C, para el cual valores bajos evitan overfitting, pero pueden perder capacidad predictiva; mientras que valores altos reducen la penalización y permiten al modelo ajustarse más a los datos. La validación cruzada de 5 pliegues permitió seleccionar el valor óptimo en función de la accuracy.

**Resultados:**  
El modelo de Regresión Logística mostró un rendimiento sobresaliente al clasificar los textos en los ODS seleccionados. El accuracy global fue del 97%, mientras que el F1-score promedio ponderado alcanzó 0.969, lo que refleja un equilibrio adecuado entre precisión y exhaustividad en las predicciones. En general, se puede decir que el modelo no solo logra una alta exactitud global, sino que también mantiene un desempeño consistente en cada una de las clases, con valores de precision y recall entre 0.95 y 0.98.

| Clase | Precision | Recall | F1-score | Support |
|-------|---------- |--------|----------|---------|
| 1     | 0,95      | 0.96   | 0.96     | 101     |
| 3     | 0.97      | 0.97   | 0.97     | 179     |
| 4     | 0.98      | 0,98   | 0.98     | 205     | 


**Accuracy:** 0.97  
**Macro avg:** Precision 0.97, Recall 0.97, F1-score 0.97   
**Weighted avg:** Precision 0.97, Recall 0.97, F1-score 0.97


**Matriz de confusión:**

<img width="515" height="392" alt="image" src="https://github.com/user-attachments/assets/1515954b-d124-4c14-b46e-a95d319054e4" />

En el caso de la Regresión Logística, la clase ODS 1 muestra un desempeño muy positivo: de 101 ejemplos, 97 fueron clasificados correctamente, mientras que solo 4 se confundieron con ODS 3 y ninguno fue asignado a ODS 4. La clase ODS 3 también mantiene un buen rendimiento, con 173 de 179 instancias correctamente identificadas y únicamente 6 mal clasificadas (2 hacia ODS 1 y 4 hacia ODS 4). Finalmente, la clase ODS 4 alcanza un nivel casi perfecto, con 200 de 205 ejemplos bien clasificados y solo 5 confusiones distribuidas entre ODS 1 y ODS 3. En general, el modelo presenta errores mínimos y un comportamiento muy equilibrado en todas las clases, lo que confirma su capacidad para capturar las diferencias entre categorías de manera precisa.

**Palabras más influyentes por clase:**

Respecto a las palabras más influyentes, en Regresión Logística se observa que los términos más asociados a cada clase reflejan claramente sus temáticas:

- ODS 1: palabras como efectivo, empleo, hog, social, ingreso y pobres  indican que la clase cubre temas asociados a la vivienda, los ingresos, el empleo y su remuneracion; todos temas que reflejan las condiciones asociadas a la pobreza.

- ODS 3: medicos, tratamiento, mortalidad, atencion, enfermedad y salud muestran que esta clase abarca temas asociados al sistema de salud y sus actores, ademas cabe hacer incapie en que terminología del contexto medico tambien fue util para distinguir miembros de esta clase.

- ODS 4: alumno, estudiantes, profes, escuela y educación reflejan un enfoque en educación y estudiantes. 

## C. Bosques aleatorios
Bosques aleatorios es un modelo de ensamble basado en árboles de decisión. Su fortaleza radica en construir múltiples árboles entrenados sobre subconjuntos aleatorios de los datos y de las variables, y luego combinar sus predicciones (mediante voto mayoritario). Esto reduce la varianza y mejora la generalización, evitando el sobreajuste característico de un único árbol.

Los parámetros ajustados fueron:

* n_estimators: número de árboles en el bosque (100, 200 y 500). Más árboles suelen mejorar la estabilidad, aunque aumentan el costo computacional.

* max_depth: profundidad máxima de cada árbol. Limitarla (10, 20) evita sobreajuste; dejarla en None permite crecer hasta que no haya más divisiones posibles.

* min_samples_split: número mínimo de muestras para dividir un nodo. Valores más altos hacen que los árboles sean más conservadores y generalicen mejor.

* min_samples_leaf: número mínimo de muestras en una hoja. Incrementarlo previene nodos terminales con muy pocas observaciones.

* class_weight="balanced": al igual que en la regresión logística, ajusta el peso de cada clase según su frecuencia.

La métrica de selección fue el F1 macro, que promedia el desempeño en todas las clases sin ponderar por frecuencia, siendo apropiada cuando existen desbalances en las etiquetas.

**Resultados:** 

El modelo de Random Forest presentó un rendimiento destacado en la clasificación de los textos según los ODS. El accuracy global alcanzó el 96%, mientras que el F1-score promedio ponderado fue de 0.958, lo que evidencia un buen balance entre precisión y recall. Los resultados muestran que el modelo mantiene un rendimiento consistente en todas las clases: la clase 1 obtuvo métricas de 0.93 en precisión, recall y F1-score, mientras que las clases 3 y 4 alcanzaron valores superiores a 0.96 y 0.97 respectivamente. En conjunto, estos resultados indican que Random Forest es un modelo robusto, capaz de capturar patrones complejos en los datos y ofrecer predicciones confiables en los distintos ODS evaluados.

| Clase | Precision | Recall | F1-score | Support |
|-------|---------- |--------|----------|---------|
| 1     | 0,93      | 0.93   | 0.93     | 101     |
| 3     | 0.96      | 0.96   | 0.96     | 179     |
| 4     | 0.98      | 0,97   | 0.97     | 205     | 

**Accuracy:** 0.96  
**Macro avg:** Precision 0.95, Recall 0.95, F1-score 0.95   
**Weighted avg:** Precision 0.96, Recall 0.96, F1-score 0.96

**Matriz de confusión:**

<img width="510" height="391" alt="image" src="https://github.com/user-attachments/assets/7680184b-5f12-4f0e-9c63-2d2b7077b4e0" />

El modelo Random Forest muestra un desempeño equilibrado en la clasificación de las tres clases ODS: la clase 1 alcanza 94 aciertos de 101, con pocas confusiones hacia las otras categorías; la clase 3 logra 172 aciertos de 179, con solo 7 errores repartidos; y la clase 4 es la más sólida, con 199 aciertos de 205 y muy pocas confusiones. En conjunto, la matriz de confusión refleja que el modelo distingue con claridad los patrones de cada categoría y mantiene un nivel bajo de errores, lo que se traduce en un rendimiento general consistente.

**Palabras más influyentes:**

En el caso de Bosques aleatorios es dificil obtener las palabras más influyentes para cada clase no es sencillo porque el modelo no genera coeficientes directos asociados a una etiqueta específica sino que calcula la importancia de cada variable a nivel global, la cual determina cuánto contribuye cada palabra a reducir la impureza en los árboles durante la construcción del bosque, pero no distingue si esa contribución favorece la clasificación hacia una clase u otra. En ese sentido, algunas de las palabras mas importantes fueron: Pobreza, educacion, salud, escuela, aprendizas.

## D. Word Embedding

Los word embeddings son representaciones numéricas de las palabras en un espacio de vectores, donde términos con significados similares quedan cercanos entre sí. Esta técnica captura relaciones semánticas y contextuales, permitiendo al modelo entender mejor el significado de los comentarios.

**Resultados**

El modelo basado en embeddings alcanzó un accuracy de 96% y un F1-score promedio de 0.963, superando al Bayes Ingenuo y a Random Forest. La matriz de confusión muestra muy pocos errores: la clase ODS 1 tuvo 94 de 101 ejemplos correctos, ODS 3 tuvo 172 de 179 y ODS 4 201 de 205. Esto evidencia que los embeddings reducen la confusión entre clases con vocabulario compartido. Además, al analizar las palabras más influyentes, se observa que el modelo identifica correctamente los temas principales de cada clase: pobreza e ingresos infantiles para ODS 1, salud y calidad de atención para ODS 3, y educación y estudiantes para ODS 4. En conjunto, estos resultados indican que los embeddings mejoran significativamente la capacidad de clasificación al capturar el contexto y el significado de las palabras en contexto.

| Clase | Precision | Recall | F1-score | Support |
|-------|----------|--------|----------|---------|
| 1     | 0.92     | 0.93   | 0.93     | 101     |
| 3     | 0.97     | 0.96   | 0.97     | 179     |
| 4     | 0.98     | 0.98   | 0.98     | 205     |

**Accuracy:** 0.96  
**Macro avg:** Precision 0.96, Recall 0.96, F1-score 0.96  
**Weighted avg:** Precision 0.96, Recall 0.96, F1-score 0.96  

**Matriz de confusión:**

<img width="625" height="479" alt="image" src="https://github.com/user-attachments/assets/a45ff916-3a39-4695-99d9-b734f5d2b7e2" />

En el caso del modelo con Word Embeddings, la matriz de confusión refleja un desempeño significativamente mejor que, por ejemplo, Naive Bayes. La clase ODS 1 tiene solo 7 errores (94 correctamente clasificados), ODS 3 tiene 7 errores (172 correctos) y ODS 4 solo 4 errores (201 correctos). Esto demuestra que los embeddings permiten al modelo captar relaciones de significado y de contextuales.

# 4. Resultados

El Bayes Ingenuo obtuvo un F1-score promedio de 0.905, mostrando buen desempeño en ODS 3 y 4, pero menor capacidad para ODS 1 debido a la confusión con otras clases. Las palarbas más influyentes reflejan claramente los temas de cada clase: pobreza e ingresos infantiles para ODS 1, salud para ODS 3 y educación para ODS 4. Sin embargo, hubo un bajo recall para la clase 1.  

La Regresión Logística Multinomial obtuvo un F1-score promedio de 0.969, mostrando desempeño sobresaliente en todas las clases y errores mínimos en la matriz de confusión. Las palabras más asociadas a cada clase confirman que el modelo reconoce correctamente los temas principales de pobreza, salud y educación.  

Los Árboles de Decisión y Random Forest alcanzaron un F1-score promedio de 0.959, con un buen equilibrio entre precisión y recall. La ventaja de Random Forest es que, además de clasificar con alta precisión, permite analizar la importancia de las palabras en la predicción. Las 20 palabras más importantes identificadas incluyen términos centrales para cada ODS: `pobreza`, `pobrez`, `salud`, `educacion`, `escuela`, `estudiantes` y `enfermedad`.

El modelo de Word Embeddings mejoró notablemente los resultados en comparación al modelo Naive Bayes, alcanzando un F1-score promedio de 0.963 y una matriz de confusión con pocos errores en todas las clases, lo cual se atribute a que los embeddings representan semánticamente las palabras. En comparacion con las otras clases presenta un desempeño similar, lo cual se puede explicar gracias a que se trata de un metodo de representacion, pero luego el modelo aplicado es una regresion logística. 

**Elección del modelo final:**  

El criterio de selección es el F1-Score, a continuación se muestra en una gráfica los resultados de esta métrica para los 4 modelos:

<img width="977" height="606" alt="image" src="https://github.com/user-attachments/assets/c820beab-7418-4633-8f27-d730a84bcaa7" />

Se seleccionó Regresión Logística Multinomial como modelo principal por su combinación de alto F1-score, y capacidad de interpretación mediante la importancia de características..

**Análisis de palabras relacionadas con los ODS:**  
El análisis de las palabras más influyentes en todos los modelos muestra patrones consistentes con los objetivos de cada ODS:  
- **ODS 1 (Pobreza):** términos como `pobreza`, `pobrez`, `pobr`, `hog` y `ingreso` destacan la temática de pobreza e ingresos.  
- **ODS 3 (Salud):** palabras como `salud`, `pacientes`, `enfermedad` y `atencion` reflejan preocupaciones sobre servicios de salud y calidad de atención.  
- **ODS 4 (Educación):** términos como `educacion`, `escuela`, `estudiantes`, `doc` y `estudy` capturan los temas relacionados con aprendizaje y centros educativos.  

Estos resultados confirman que los modelos, especialmente Regresión Logística Multinomial y Word Embeddings, no solo clasifican correctamente los comentarios, sino que también identifican las palabras clave asociadas a cada ODS.

## Link del video:

Puede acceder al video con la descripción del proyecto a través del siguiente [link](https://youtu.be/-o-FRMmaMa8)

# 5. Trabajo en equipo 

## Roles y Tareas

El proyecto fue desarrollado por tres miembros: **Juan Felipe**, **Hernán** y **Mauricio**. Cada integrante asumió roles específicos dentro del grupo para garantizar la organización y el cumplimiento de los objetivos del proyecto.


- **Juan Felipe (Líder de proyecto y datos):** Coordinó el proyecto, estableció fechas y tareas, supervisó la gestión de los datos y garantizó que todo el equipo tuviera acceso a ellos. Tomó decisiones finales cuando no hubo consenso.  

- **Hernán (Líder de analítica):** Supervisó el análisis de los datos, la implementación de los modelos y verificó que los resultados cumplieran con los estándares de calidad del proyecto.  

- **Mauricio (Líder de negocio):** Aseguró que el proyecto estuviera alineado con los objetivos de negocio y que los resultados fueran claros y aplicables para la toma de decisiones.

## Tiempos y metodología de trabajo

El proyecto se desarrolló en **aproximadamente 2 semanas**, trabajando de manera intermitente, con los días viernes y sábado antes de la entrega siendo los más intensos. Se trabajó un promedio de **2 horas diarias**. El equipo utilizó **GitHub** para la gestión de código y documentación. La comunicación fue principalmente por **WhatsApp**, reportando problemas y discutiendo soluciones.  

Las tareas se distribuyeron de la siguiente manera: preprocesamiento de datos, entrenamiento y comparación de modelos, y documentación de resultados. Cada miembro se encargó de partes específicas, pero hubo colaboración constante para asegurar la coherencia del proyecto.

Durante el desarrollo del proyecto, utilizamos modelos de IA generativa como ChatGPT y Anaconda Asistant como herramientas de apoyo para mejorar la eficiencia y la calidad del trabajo. Se empleó principalmente para **debuggear errores en el código**, interpretar resultados y documentarlos y métricas de los modelos, recibir **sugerencias de implementación** y gráficas, especialmente en tareas complejas como el manejo de **Word Embeddings** y la lematización de textos. Asi mismo fue esencial para solucionar problemas asociado al manejo de dependencias y la compatibilidad de librerias. 

## Retos enfrentados

- Problemas con librerías, especialmente para Word Embeddings.  
- La lematización inicial no funcionaba correctamente, separando palabras de manera incorrecta (por ejemplo, `educa` y `educ`).  
- Dificultad para identificar correctamente las palabras más importantes en Random Forest.  
- Coordinación de tiempos y comunicación a distancia sin reuniones presenciales.

## Distribución de puntos (100 puntos)

La distribución se realizó considerando compromiso, calidad de la contribución, cumplimiento de compromisos y participación equitativa:

- Juan Felipe: 34 puntos  
- Hernán: 33 puntos  
- Mauricio: 33 puntos  

**Aspectos a mejorar:**  
Para futuras entregas se recomienda **trabajar con más tiempo de antelación**, de manera que los retos técnicos se puedan solucionar sin presión y se logre mayor revisión y perfeccionamiento de los entregables.






