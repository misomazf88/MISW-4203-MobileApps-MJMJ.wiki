### **Archivo APK**
---
En el siguiente enlace se puede descargar el apk disponible para la segunda versión de la aplicación móvil "Vinilos":
[Descarga APK](https://uniandes-my.sharepoint.com/:u:/r/personal/j_zamudiop_uniandes_edu_co/Documents/APLICACIONES%20MOVILES/APKs/VinilosV3.0.0.apk?csf=1&web=1&e=S8dqKG)

### **Pruebas de Usabilidad**

#### **Pruebas Scanner (Google LLC)**

Consulte el detalle del resultado aqui: [Resultados Usabilidad Vinilos](https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ/files/7656944/results_Vinilos_2021-12-05-17_22_18.zip)

![image](https://user-images.githubusercontent.com/78182551/144766745-706344de-f9c0-40da-ba60-e2615559980f.png)  ![image](https://user-images.githubusercontent.com/78182551/144766754-6d230560-109f-449a-81dd-02ef0b5aebef.png)  ![image](https://user-images.githubusercontent.com/78182551/144766724-acb30201-3dca-477d-b7c2-bfc10e267bdc.png)

![image](https://user-images.githubusercontent.com/78182551/144766858-b1c7f77c-2892-492d-81e6-ff7c132b8c81.png)  ![image](https://user-images.githubusercontent.com/78182551/144766880-db64f5a0-237f-4d30-a541-157e5b6dfb69.png)  ![image](https://user-images.githubusercontent.com/78182551/144766911-476807c0-7192-46f6-b3d9-4dcec4a0a943.png)

#### **Pruebas TalkBack**

_Se realizaron pruebas en diferentes dispositivos con la herramienta TalkBack de android y se comprobó que las etiquetas de los elementos están correctamente asignadas en el código y son acordes a las propiedades de cada uno de ellos._

### **Pruebas de Reconocimiento**

#### **Pruebas ADB**

El resultado de las pruebas de reconocimiento ADB fueron satisfactorias, el monkey no encontró errores criticos de la aplicación. 

![image](https://user-images.githubusercontent.com/78182551/144771841-90447019-83f9-47be-9a6c-43eb440b1d2b.png)

#### **Pruebas Firebase**
 
_En el resultado de las pruebas ejecutadas con Firebase, se encontraron algunos elementos con problemas de compatibilidad que podrían ser mejorados. A continuación una muestra de los resultados obtenidos: _

![image](https://user-images.githubusercontent.com/78182551/144774236-5257c9dc-78ea-49ce-9411-029a0c77679d.png)

![image](https://user-images.githubusercontent.com/78182551/144774137-05a3d23c-9b62-4938-9210-89651da2ed57.png)

![image](https://user-images.githubusercontent.com/78182551/144774767-ff04e597-bc4e-4c17-8da2-4f921c2b20b6.png)


### Estrategia de Pruebas
---
[Estrategia de Pruebas Vinilos 3](https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ/files/7657815/Estrategia.de.Pruebas_Vinilos3.docx)

### Micro Optimizaciones y Buenas Prácticas
---
En el siguiente archivo se puede encontrar el reporte del pipeline del linter: [Lint Report](https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ/files/7657827/lint.html.6.zip)


**Técnica Caching** (Shared preferences)

Se utilizó esta técnica para mejorar el consumo de memoria RAM, en donde la utilizamos para identificar el tipo de usuario que esta utilizando la aplicación (Visitante y/o Coleccionista)

**Co-rutinas**

En esta técnica la utilizamos para realizar todas las solicitudes al Api-Rest, donde se obtuvo mejor rendimiento en las CPU

**Linter**

En esta técnica se realizó la validación de código de forma estática, el tipo y estructura de datos utilizados en la aplicación. Se puede validar en los **_Actions_** del repositorio, ya que implementamos un Pipe Line de automatización que nos permite ahorrar tiempo en la validación de código de forma estatica.   

### Artefactos de Pruebas
---
#### **HU-06 - Consultar la información detallada de coleccionista**
(Escenarios de pruebas E2E)

**1. Dar clic sobre el nombre de un coleccionista con álbumes y artistas**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en la pestaña coleccionista.

Paso 5: Visualizar el listado de coleccionistas

Paso 6: Dar clic sobre el nombre de un coleccionista

Paso 7: Visualizar el detalle de la información asociada al coleccionista, datos personales, álbumes y artistas

Paso 8: Dar clic sobre artista

Paso 9: Esperar 500 milisegundos

Paso 10: Volver a la pantalla detalle del coleccionista

Paso 11: Dar clic sobre el álbum 

Paso 12: Esperar 500 milisegundos 

Paso 13: Volver a la pantalla detalle del coleccionista

Paso 14: Volver a la pantalla Listado de Coleccionistas

**2. Dar clic sobre el nombre de un coleccionista con álbumes**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en la pestaña coleccionista.

Paso 5: Visualizar el listado de coleccionistas

Paso 6: Dar clic sobre el nombre de un coleccionista

Paso 7: Visualizar el detalle de la información asociada al coleccionista, datos personales, álbumes y artistas

Paso 8: Dar clic sobre el álbum 

Paso 9: Esperar 500 milisegundos 

Paso 10: Volver a la pantalla detalle del coleccionista

Paso 11: Volver a la pantalla Listado de Coleccionistas


#### **HU-07 - Crear un álbum**
(Escenarios de pruebas E2E)

**1. Dar clic en el botón crear álbum**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de Coleccionista

Paso 4: Dar clic en la pestaña Coleccionista

Paso 5. Dar clic en el botón Crear álbum

**2. Ingresar imagen del álbum**

Paso 1. Dar clic en el ImageView

Paso 2. Buscar la imagen del albúm

Paso 3. Aceptar la imagen

**3. Ingresar datos del álbum**

Paso 1: Dar clic en el campo Nombre del álbum

Paso 2: Ingresar nombre del álbum

Paso 3: Dar clic en el text area

Paso 4: Ingresar la descripción del álbum

Paso 5: Dar clic en el scroll down

Paso 6: Seleccionar el genero correspondiente al álbum

Paso 7: Dar clic en el campo Casa Discografica

Paso 8: Ingresar el nombre de la disquera que lanzó el álbum

**4. Confirmar creación del álbum**

Paso 1: Dar clic en el botón crear álbum
 

#### **HU-08 - Asociar tracks con un álbum**
(Escenarios de pruebas E2E)

**1. Dar clic en el botón Asociar canciones**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de Coleccionista

Paso 4: Dar clic en la pestaña Coleccionista

Paso 5. Dar clic en el botón Asociar Canciones

**2. Ingresar los datos de la canción**

Paso 1: Dar clic en el scroll down

Paso 2: Seleccionar el nombre del álbum al que se van a asociar las canciones

Paso 3: Dar clic en el campo Nombre de la canción

Paso 4: Ingresar el nombre de la canción

Paso 5: Dar clic en el campo Duración de la canción

Paso 6: Ingresar el valor correspondiente

**3. Confirmar la asociación de la canción**

Paso 1: Dar clic en el botón Asociar Canciones

### Reporte de Perfilamiento de la App

_**Dispositivo 1: Tablet Samsung Galaxy A10.1**_

Se puede observar que el inicio de la aplicación le consume hasta 152 MB de la memoria RAM y casi un 23% de CPU disponible. Posteriormente, se reduce su consumo de CPU a 0% y baja la RAM a 120 MB, lo cual nos indica que fue liberada memoria de forma correcta, por ultimo, se concluye que al realizar peticiones HTTP a nuestra Api Rest, se incrementa un poco el consumo de RAM a 125 MB y CPU a un 8%, e inmediatamente se estabiliza el consumo dándonos a entender que la aplicación esta manejando de forma correcta las peticiones en segundo plano.

![Dispositivo 1: Tablet Samsung Galaxy A10.1](https://user-images.githubusercontent.com/78182551/142806722-150e32fe-d231-4758-a8c2-3064adfb9e09.jpeg)
 

_**Dispositivo 2: Moto G8 Plus**_

Se puede observar que el inicio de la aplicación le consume hasta 94 MB de la memoria RAM y casi un 12% de CPU disponible. Posteriormente, se reduce su consumo de CPU a 0% y baja la RAM a 140 MB, lo cual nos indica que fue liberada memoria de forma correcta, por ultimo, se concluye que al realizar peticiones HTTP a nuestra Api Rest, se incrementa un poco el consumo de RAM a 150 MB y CPU a un 17%, e inmediatamente se estabiliza el consumo dándonos a entender que la aplicación esta manejando de forma correcta las peticiones en segundo plano. 

![Dispositivo 2: Moto G8 Plus](https://user-images.githubusercontent.com/78182551/142808390-d33444c8-edac-466e-af6b-0110a8f3e856.png)

_**Dispositivo 3: Samsung J8**_

Se puede observar que el inicio de la aplicación le consume hasta 73 MB de la memoria RAM y casi un 38% de CPU disponible. Posteriormente, se reduce su consumo de CPU a 0% y baja la RAM a 108 MB, lo cual nos indica que fue liberada memoria de forma correcta, por ultimo, se concluye que al realizar peticiones HTTP a nuestra Api Rest, se incrementa un poco el consumo de RAM a 116 MB y CPU a un 10%, e inmediatamente se estabiliza el consumo dándonos a entender que la aplicación esta manejando de forma correcta las peticiones en segundo plano. 

![Dispositivo 3: Samsung J8](https://user-images.githubusercontent.com/78182551/142809056-89309654-0abc-477a-9ea7-673cc1beb309.jpeg)


### Diseño/Arquitectura
---
#### Diagrama de Paquetes

![image](https://user-images.githubusercontent.com/78182551/143819401-debe9469-f8d3-47d5-bba3-56082cb8c94e.png)

#### Diagrama de Información

![image](https://user-images.githubusercontent.com/78182551/143820903-aec97957-b1b9-4bfb-a844-955aca784233.png)


### **Gráfica de velocidad**
---

![image](https://user-images.githubusercontent.com/78182551/143726595-c4d0450e-3710-45e1-954b-5f9ec6f361ce.png)

![image](https://user-images.githubusercontent.com/78182551/143726629-8b1568ed-c3c6-4cd1-933a-3dbcec029b54.png)

### Retrospectiva
---
[Retrospectiva Sprint 3](https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ/files/7657557/Retrospectiva_sprint3.pptx)



