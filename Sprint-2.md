### Gráfica de velocidad
---

![image](https://user-images.githubusercontent.com/78182551/142805612-e4cf4a81-5770-4fd4-95ea-2684007ee3cb.png)

![image](https://user-images.githubusercontent.com/78182551/142805675-d56b1782-958e-499d-a580-3c637841017e.png)


### Archivo APK
---
En el siguiente enlace se puede descargar el apk disponible para la segunda versión de la aplicación móvil "Vinilos":
[Descarga APK](https://uniandes-my.sharepoint.com/:u:/g/personal/j_zamudiop_uniandes_edu_co/ESTGtOYWGllIph-Alt5A81MBxJJuYw9Q39ZvBbObv2LVxQ?e=0exeo2)


### Micro Optimizaciones
---

**Técnica Caching** (Shared preferences)

Se utilizó esta técnica para mejorar el consumo de memoria RAM, en donde la utilizamos para identificar el tipo de usuario que esta utilizando la aplicación (Visitante y/o Coleccionista)

**Co-rutinas**

En esta técnica la utilizamos para realizar todas las solicitudes al Api-Rest, donde se obtuvo mejor rendimiento en las CPU

**Linter**

En esta técnica se realizó la validación de código de forma estática, el tipo y estructura de datos utilizados en la aplicación. Se puede validar en los **_Actions_** del repositorio, ya que implementamos un Pipe Line de automatización que nos permite ahorrar tiempo en la validación de código de forma estatica. 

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
![Diagrama-MVVM2-paquetes drawio](https://user-images.githubusercontent.com/78182551/141880840-52a42b44-dc7a-46fe-b605-e6a733d15f4d.png)

#### Diagrama de Información
![Arquitectura_vinilos2-Informacion2 drawio](https://user-images.githubusercontent.com/78182551/141883099-3f6da593-9141-4563-aa16-d42f959c9a1e.png)

### Artefactos de Pruebas
---
#### **HU-02 Consultar la información detallada de un álbum**
(Escenarios de pruebas E2E)

**1. Dar clic a un álbum con canciones**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en algún componente del ReciclerView en la posición 0.

Paso 5: Visualizar la pantalla de detalle álbum

Paso 6: Esperar 3 segundos

Paso 7: Se devuelve a la pantalla principal

**2. Dar clic en un álbum sin canciones**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en algún componente del ReciclerView en la posición 1.

Paso 5: Visualizar la pantalla de detalle álbum

Paso 6: Esperar 3 segundos

Paso 7: Se devuelve a la pantalla principal


#### **HU-04 Consultar la información detallada un artista**
(Escenarios de pruebas E2E)

1. Dar clic en un artista

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de coleccionista

Paso 4: Dar clic en la pestaña Artista

Paso 5: Dar clic en algún componente del ReciclerView posición 0

Paso 6: Visualizar la pantalla de detalle artista

Paso 7: Esperar 3 segundos

Paso 8: Devolverse a la pantalla de consulta de todos los artistas

#### **HU-05 Consultar listado de coleccionistas**
(Escenarios de pruebas E2E)

1. Navegar pestaña Coleccionistas como visitante

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de Visitante

Paso 4: Dar clic en la pestaña coleccionista

2. Dar clic en un coleccionista

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en la pestaña Coleccionista

Paso 5: Dar clic en algún componente del ReciclerView

Paso 6: Visualizar el listado del coleccionista

Paso 7: Esperar un segundo

Paso 8: Devolverse a la pantalla principal

3. Dar clic en botón de navegación hacia atrás

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en la pestaña Coleccionista

Paso 5: Dar clic sobre el icono Close

4. Navegar pestaña Coleccionistas como coleccionista

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de Coleccionista

Paso 4: Dar clic en la pestaña coleccionista

5. Crear un álbum

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de Coleccionista

Paso 4: Dar clic en la pestaña coleccionista

Paso 5: Dar clic en el botón de crear álbum

Paso 6: Esperar un segundo y visualizar la plantilla por default

Paso 7: Devolverse a la pantalla principal

6. Asociar canciones a un álbum

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de Coleccionista

Paso 4: Dar clic en la pestaña coleccionista

Paso 5: Dar clic en el botón de asociar cancionees

Paso 6: Esperar un segundo y visualizar la plantilla por default

Paso 7: Devolverse a la pantalla principal

### Estrategia de Pruebas
---
[Estrategia de Pruebas Vinilos Sprint 2](https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ/files/7578389/Estrategia.de.Pruebas_Vinilos2.pdf)

### Retrospectiva
---
[Retrospectiva Sprint 2](https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ/files/7612753/Retrospectiva_sprint2.pptx)

![image](https://user-images.githubusercontent.com/78182551/143727777-f834d9fb-b7f4-485a-9bb7-5d3d053e2280.png)



