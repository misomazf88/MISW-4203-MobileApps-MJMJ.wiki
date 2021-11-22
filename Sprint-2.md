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

**1. Navegar pestaña álbumes**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en la pestaña de álbumes

**2. Ver el detalle de un álbum**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en algún componente del ReciclerView

Paso 5: Visualizar la pantalla de detalle álbum

**4. Dar clic en un álbum**

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de visitante

Paso 4: Dar clic en algún componente del ReciclerView

Paso 5: Visualizar la pantalla de detalle álbum

Paso 6: Navegar en el detalle del álbum

Paso 7: Devolverse a la pantalla de consulta de todos los álbumes

[Resultado pruebas automatizadas HU-02]()

#### **HU-04 Consultar la información detallada un artista**
(Escenarios de pruebas E2E)

1. Navegar pestaña Artistas

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de coleccionista

Paso 4: Dar clic en la pestaña Artista

2. Dar clic en un artista

Paso 1: Iniciar la aplicación móvil

Paso 2: Esperar que aparezca la pantalla de configuración inicial

Paso 3: Seleccionar el botón de coleccionista

Paso 4: Dar clic en la pestaña Artista

Paso 5: Dar clic en algún componente del ReciclerView

Paso 6: Visualizar la pantalla de detalle artista

Paso 7: Navegar en el detalle de un artista

Paso 8: Devolverse a la pantalla de consulta de todos los artistas

#### **HU-05 Consultar listado de coleccionistas**
(Escenarios de pruebas E2E)

1. Navegar pestaña Coleccionistas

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

Paso 6: Visualizar la pantalla de listado de coleccionistas

Paso 7: Navegar en el listado

Paso 8: Devolverse a la pantalla de consulta de todos los coleccionistas


### Estrategia de Pruebas
---
[Estrategia de Pruebas Vinilos Sprint 2](https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ/files/7578389/Estrategia.de.Pruebas_Vinilos2.pdf)

### Retrospectiva
---


