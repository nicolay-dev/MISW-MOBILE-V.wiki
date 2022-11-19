# Aplicar micro-optimizaciones. Para esto pueden usar el Lint de Android u otras herramientas que conozcan (Ej., SonarQube)

Esta es las optimizaciones sugeridas por lint 
Las verificaciones de análisis estático del código son las siguientes: 

[Reporte de incidencias iniciales](https://uniandes-my.sharepoint.com/:u:/g/personal/ls_campo10_uniandes_edu_co/EbQ241hdOjZAgrzIxHi7CNMBIP9WhOpR0eZyEWqMGEx6cQ?e=pz8m0u)

[Reporte de incidencias tras micro optimizaciones](https://uniandes-my.sharepoint.com/:u:/g/personal/ls_campo10_uniandes_edu_co/EVsNPt-pjOVLtHt_qXTKJhkBQYO4p56tS3mP3Pcpc-gNUA?e=RVPO2S)


**Reporte:**

- Se borraron los archivos que ya no eran utilizados en la app.
- Se removieron imports que ya no son usados en la app. 
- Se removieron dependencias en gradle de programas reemplazados o no utilizados. 
- Se pasó hard code strings a strings values en los fragmentos. 
- Se removieron funciones no utilizadas. 
- Se actualizaron las versiones de las dependencias en gradle, excepto Room version, porque queremos usar una versión estable de la dependencia. 


 
