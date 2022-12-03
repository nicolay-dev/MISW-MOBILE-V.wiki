# Aplicar micro-optimizaciones. Para esto pueden usar el Lint de Android u otras herramientas que conozcan (Ej., SonarQube)

Esta es las optimizaciones sugeridas por lint 
Las verificaciones de análisis estático del código son las siguientes: 

[Reporte de incidencias iniciales](https://uniandes-my.sharepoint.com/:u:/g/personal/ls_campo10_uniandes_edu_co/EWW3UInb6DtIhHUCL3xRXVMBXKf2z481BPvDZc_kOxmihw?e=3wjdyB)

[Reporte de incidencias tras micro optimizaciones](https://uniandes-my.sharepoint.com/:u:/g/personal/ls_campo10_uniandes_edu_co/ESGSKG4YaR1EliXY-Y2p3YEBzAq0dl-dTm5gUvPgfTndpg?e=XbnMG3)


**Reporte:**

- Se borraron los archivos que ya no eran utilizados en la app.
- Se removieron imports que ya no son usados en la app. 
- Se removieron dependencias en gradle de programas reemplazados o no utilizados. 
- Se pasó hard code strings a strings values en los fragmentos. 
- Se removieron funciones no utilizadas. 
- Se actualizaron las versiones de las dependencias en gradle, excepto Room version, porque queremos usar una versión estable de la dependencia. 



 
