## GitFlow base

### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|MISW-4203-MobileApps-MJMJ |https://github.com/misomazf88/MISW-4203-MobileApps-MJMJ | Contiene código fuente de la aplicación Android |

  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, se realiza al finalizar cada sprint con los incrementos de valor, se pueden subir pequeñas mejoras de estabilización y correcciones de merge |
|Dev   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |
| HotFix | Rama para solucionar errores críticos encontrados en la rama principal. |

### Flujo
---

![GitFlow](https://user-images.githubusercontent.com/78636377/137255341-3ae7c643-f39b-4d8b-bb1c-8987857597df.jpg)
  
### Acuerdos
---

|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Implementación Historia de Usuario  |Cualquier Integrante|al inicial una implementación |Debe crear una rama de tipo Feature y subirla con el siguiente prefijo <br> << IDHistoria-NombreHistoria >>  |
|Merge a Develop| Cualquier Integrante | Al completar una implementación y realizar la revisión por pares. | debe realizar el merge a develop una vez se termina la implementación, esta debe tener un registro en la historia con el pull request y revisión realizada. | 
| Preparar Incremento | Cualquier Integrante | Cuando se cierre el sprint y este listo el candidato para revisión de incremento | debe salir una nueva rama release de Dev y contener el ultimo commit realizado sobre este. |
| Agregar Incremento de producto | Integrante seleccionado en reunión | Cuando se confirme que el incremento de la rama release esta listo para integrarse con la rama principal y fue validado por el equipo | Se debe realizar merge a Develop y Main |
| Corrección de Errores | Cualquier Integrante | Cuando se encuentre un error importante a corregir en la rama principal | Merge a realizar en main y dev |
| Mejoras menores | Cualquier Integrante | Cuando se detecten mejoras importantes a agregar en el sistema | se debe crear una rama feature a partir de dev y realizar el cambio en esta, solamente subir a dev cuando el cambio sea validado en pull request. |
 