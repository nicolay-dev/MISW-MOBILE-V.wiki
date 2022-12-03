# Revisión accesibilidad

Se realizaron pruebas preliminares con la aplicación "Test de Accesibilidad" de Google y por medio de analizador de código de Android Studio y los resultados fueron:

## Test accesibilidad Google
- Todos las sugerencias de mejora eran acerca del contraste de colores entre secciones de la vista, dado que para la creación de textos y botones dentro de la aplicación, ya se tuvo en cuenta desde el inicio su tamaño y descripciones/ayudas necesarias.
- Hay ciertas sugerenacias de contraste entre imágenes del back-end y el fondo de la App, pero debido a que la imagen varía dependiendo del álbum, un arreglo en común no es probable.

## Analizador de código - Lint - Android Studio
- Al correr el analizador, no se muestran resultados de posibles mejoras bajo la carpeta "Accessibility", se concluye que dentro del código no hay más mejoras de accesibilidad por hacer.

### MEJORAS REALIZADAS

- Se mejora el contraste entre botones, listas, fondos y textos usando colores más oscuros contra claros (se utiliza más naranja y gris oscuro frente al blanco). Se crean botones negros para mayor contraste.
- Se adiciona descrpciones generalizadas del tipo de imagen que se está mostrando.
- Se mejora la separación entre botones de formularios.