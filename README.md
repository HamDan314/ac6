# Tablero de evaluación de riesgo crediticio

Sitio estático listo para publicarse con GitHub Pages. No requiere instalación, servidor, dependencias ni conexión a una base de datos.

## Publicación en GitHub

1. Crea un repositorio nuevo en GitHub.
2. Sube `index.html`, `.nojekyll` y este archivo `README.md` a la raíz del repositorio.
3. Abre **Settings > Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main`, la carpeta `/ (root)` y pulsa **Save**.
6. Espera uno o dos minutos y abre la dirección indicada por GitHub Pages.

## Contenido

- Comparación de baseline, regresión logística y Random Forest.
- Matrices de confusión para los umbrales 0.50 y 0.31.
- Curvas ROC y valores AUC.
- Ajuste del umbral mediante costo relativo.
- Resultados de la prueba A/B retrospectiva.
- Justificación del modelo seleccionado.

## Consideraciones

El tablero utiliza datos sintéticos y tiene fines académicos. Las gráficas están integradas dentro de `index.html`, por lo que no se necesitan carpetas de imágenes ni bibliotecas externas.

