# **Análisis Exploratorio de Datos del Vino**

## **Introducción**
Este análisis tiene como objetivo evaluar la relación entre el **pH del vino** y sus características químicas utilizando el dataset `load_wine` de Scikit-Learn. Se emplearon herramientas de **Python**, como **Pandas, Seaborn y Matplotlib**, para procesar, analizar y visualizar los datos.

Este documento servirá como guía dentro de la **Wiki de GitHub** para comprender el flujo del análisis y los resultados obtenidos.

---

## **Metodología Aplicada**
Se siguieron los siguientes pasos para el análisis exploratorio de datos:

1. **Carga de datos**: Se obtiene el dataset desde `sklearn.datasets.load_wine()`.
2. **Limpieza y preprocesamiento**: Se verifica la estructura del dataset y la presencia de valores nulos.
3. **Análisis estadístico**: Se generan medidas descriptivas y distribuciones.
4. **Visualización de datos**: Se crean gráficos de correlación, histogramas y boxplots.
5. **Evaluación de la relación entre el pH y otras características químicas**.
6. **Generación del informe para documentar los hallazgos.**

---

## **Resultados y Visualizaciones**

### **Estructura del Dataset**
- **178 muestras de vino** con **13 variables químicas** y una **variable objetivo (`target`)**.
- No hay valores nulos en ninguna de las columnas.

### **Estadísticas Descriptivas**
- El **pH (`od280/od315_of_diluted_wines`)** tiene un valor medio de **2.61** y una desviación estándar de **0.71**.
- `proline` presenta una alta variabilidad con valores entre **278 y 1680**.

### **Matriz de Correlación**
- Se encontró una **alta correlación positiva** entre `flavanoids` y `total_phenols` (**0.86**).
- `od280/od315_of_diluted_wines` está correlacionado con `flavanoids` (**0.79**) y `total_phenols` (**0.70**), sugiriendo una relación con la calidad del vino.

### **Distribución del pH**
- La mayoría de los vinos tienen valores de **pH entre 2.5 y 3.5**.
- Se identifican valores extremos en la distribución.

### **Comparación del pH entre Tipos de Vino**
- **La clase 2 tiene valores de pH más bajos**, mientras que **las clases 0 y 1 presentan valores más altos**.
- Se observan **outliers en la clase 2**, lo que sugiere diferencias dentro de la categoría.

---

## **Conclusiones**
- El análisis permitió identificar que **el pH está altamente relacionado con la composición química del vino**.
- La variabilidad en `proline` y `flavanoids` influye en la clasificación del vino.
- Se confirma la **importancia del pH en la calidad del vino**.

El uso de Python facilitó la exploración de datos y la generación de visualizaciones para entender mejor el dataset.

---

## **Repositorio del Proyecto**
Para más detalles sobre el código utilizado, visita el repositorio de GitHub:
🔗 [https://github.com/MaryCruzTrujillo/ANALISIS-DE-DATOS-CON-SISTEMAS-INTELIGENTES)

---

## **Referencias**
- McKinney, W. (2017). Python for Data Analysis. O'Reilly Media.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python.
- Documentación de Pandas: [https://pandas.pydata.org/docs/](https://pandas.pydata.org/docs/)
- Documentación de Seaborn: [https://seaborn.pydata.org/](https://seaborn.pydata.org/)
- Documentación de Scikit-Learn: [https://scikit-learn.org/stable/](https://scikit-learn.org/stable/)



---

📌 **Este informe está optimizado para su uso en la Wiki de GitHub. Puedes copiar y pegar este contenido en la sección correspondiente de tu repositorio.** 🚀

