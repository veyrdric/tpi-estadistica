# RuizDiaz_TPINTEGRADOR

Trabajo Práctico Integrador – **Bienestar Digital: uso responsable de pantallas**
Instituto Politécnico Formosa "Dr. Alberto Marcelo Zorrilla" – Estadística.

- **Alumno:** Ruiz Diaz Ezequiel Dario
- **Docentes:** Marcos Montellano – Johana Dellagnolo

## Descripción

Análisis estadístico del consumo de redes sociales y su relación con el rendimiento
académico. Este repositorio contiene el código en Python (Etapas 4, 5 y 6) que calcula,
analiza y representa gráficamente los conceptos estadísticos del trabajo.

## Contenido

| Archivo | Descripción |
|---|---|
| `notebook.ipynb` | Programa principal (Etapas 4, 5 y 6) con tabla de frecuencias, medidas descriptivas, correlación y regresión lineal. |
| `datos_estudiantes.xlsx` | Dataset: horas de consumo de redes sociales por día y rendimiento académico (n = 200). |

## Variables analizadas

- **Cantidad de horas de consumo de redes sociales por día** (X)
- **Rendimiento académico** (Y, escala 1 a 10)

## Resultados principales

- Recta de regresión: **Y = −0,379·X + 9,397**
- Coeficiente de correlación: **r = −0,686** (negativa, moderada)
- Coeficiente de determinación: **r² = 0,470** (las redes explican el 47 % de la variación del rendimiento)

**Conclusión:** a mayor cantidad de horas de redes sociales, menor rendimiento académico.

## Librerías utilizadas

- pandas
- numpy
- matplotlib

## Cómo ejecutar

```bash
pip install pandas numpy matplotlib openpyxl jupyter
jupyter notebook notebook.ipynb
```

El archivo `datos_estudiantes.xlsx` debe estar en la misma carpeta que el notebook.
