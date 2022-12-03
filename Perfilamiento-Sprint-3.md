# Perfilar las historias de usuario para conocer el consumo de recursos en por lo menos 3 dispositivos (físicos) móviles diferentes


## PERFILAMIENTO EN SAMSUNG SM-G991B (8 GB RAM -- SDK 31)

![image](https://user-images.githubusercontent.com/91098062/205462992-6d097cf3-e1ee-440d-bb88-4e46ebb382d2.png)

## PERFILAMIENTO EN SAMSUNG SM-A315G (3.8 GB RAM -- SDK 31)

<img width="842" alt="image" src="https://user-images.githubusercontent.com/98698316/205464858-de446798-1365-4ef4-80e2-3cd0cd3167f7.png">

## PERFILAMIENTO EN XIAOMI 21071135G (7.4 GB RAM -- SDK 31)

![image](https://user-images.githubusercontent.com/53351667/205463792-8654b003-bdc0-45c3-b45d-f8be9c3d8e07.png)



## CONCLUSIONES

- En los dispositivos donde hay menos memoria ram disponible, la aplicación consume menos memoria pero consume más energía.
- Notamos que en los procesos donde se muestran las listas de los artistas se tiene un consumo mayor de CPU y memoria RAM esto porque ese proceso realizar doble llamado a las API de bandas y musicians para recuperar la información de los artistas. 
- Hay un pico de consumo de energía al momento de lanzar la app por primera vez y luego se estabiliza en el tiempo. Esto debido al primer momento el esfuerzo que realiza la app para dibugar la main activity 
- Cuando se hace el pintado de las vistas de detalles se puede notar en la gráfica que se realiza un consumo mayor de energía. Esto porque al momento de pintar las imagenes se está haciendo overdraw. Este es más acentuado en dispositivos que tienen pantallas más grande. 
- Se debe mejorar en la implementación de cache en la aplicación para que sea más rápido las transiciones en la aplicación. 
- Se nota un consumo mayor de energía en los eventos de creación del componente. 



  