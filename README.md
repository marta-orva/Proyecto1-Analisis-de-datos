# Análisis exploratorio del catálogo histórico de Netflix (Excel)

Proyecto de auditoría, limpieza, modelado de variables y análisis exploratorio de datos (EDA) sobre el catálogo histórico de Netflix (`netflix_titles.csv`, fuente: Kaggle). El trabajo contrasta cuatro hipótesis de negocio mediante tablas dinámicas y un dashboard interactivo desarrollado íntegramente en Excel.

---

## Estructura del repositorio

```text
├── Proyecto_1_Datos_MartaOrtiz.xlsx               # Libro de trabajo completo (5 pestañas)
├── Memoria_Proyecto_Netflix_MartaOrtiz_Final.pdf  # Informe técnico y análisis de resultados
└── README.md                                      # Documentación del proyecto
```

---

## Flujo de trabajo en Excel

El libro `Proyecto_1_Datos_MartaOrtiz.xlsx` está estructurado en cinco hojas secuenciales para garantizar la trazabilidad desde el dato en bruto hasta la visualización:

1. **`01_Raw_Data`:** Respaldo intacto del dataset original importado con Power Query.
2. **`02_Fase1_Auditoria`:** Diagnóstico dimensional (8.809 filas importadas frente a 8.807 IDs únicos `s1–s8807`), detección de dos registros fragmentados por saltos de línea, tres valores de duración desplazados en `rating`, fechas almacenadas como texto en inglés y porcentaje de valores ausentes por variable.
3. **`03_Fase2_Data_Limpia`:** Reconstrucción de los **8.807 títulos únicos**, reubicación de datos desplazados, imputación explícita (`Valor ausente`), conversión de fechas y creación de variables derivadas (`duration_minutes`, `duration_seasons`, `added_year`, `added_month`, `years_to_catalog`, `primary_country`, `rating_clean` y `audience_target`).
4. **`04_Fase3_Analisis_EDA`:** Tablas dinámicas y cinco visualizaciones diferenciadas construidas sobre el perímetro efectivo con clasificación de audiencia definida (**8.716 títulos** clasificados y **8.707** con fecha de alta registrada, excluyendo 91 registros `NR`/`UR`/vacíos para evitar ruido visual).
5. **`05_Dashboard`:** Panel de control interactivo con KPIs dinámicos y cinco gráficos conectados mediante segmentadores de datos (`type` y `audience_target`).

---

## Principales hallazgos

| Suposición de negocio | Veredicto | Evidencia clave en los datos |
| :--- | :---: | :--- |
| **1. Predominio de películas y auge de series** | **Confirmada** | Las películas suponen el **69,38%** (6.047 títulos) frente al **30,62%** de series (2.669). Desde 2016 las series crecen de forma sostenida hasta alcanzar el **33,7%** de las novedades incorporadas en 2021. |
| **2. Estacionalidad mensual de estrenos** | **Confirmada con matices** | Flujo continuo todo el año, con picos claros en **julio** (822 títulos; 9,4%) y **diciembre** (800; 9,2%), además de un repunte específico de series en **septiembre** (251). |
| **3. Concentración geográfica y público adulto** | **Confirmada** | **EE. UU.** lidera con el **40%** (3.170 títulos con país informado), seguido de India (13%) y Reino Unido (8%). El **46,0%** del catálogo clasificado se dirige a público adulto (`Adult`) y el **30,4%** a juvenil (`Teen`), frente al **23,6%** infantil/familiar. |
| **4. Antigüedad al incorporarse al catálogo** | **Confirmada** | El **55%** del catálogo entra en su mismo año de estreno o al siguiente. El **51,8%** de las series se incorpora en el año cero, mientras que el **17,5%** de las películas tiene más de 10 años de antigüedad. |

---

## Herramientas utilizadas

* **Microsoft Excel:** Power Query (importación y corrección de encoding/saltos de línea), fórmulas lógicas y de texto, tablas dinámicas, gráficos dinámicos y segmentadores de datos (slicers).

---

**Autora:** Marta Ortiz
