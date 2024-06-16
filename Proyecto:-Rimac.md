## Objetivo del Proyecto
El objetivo del proyecto es desarrollar una interfaz web que permita a los usuarios cotizar seguros de salud para ellos mismos o para otras personas. El proceso incluye la selección de opciones, la visualización de diferentes planes disponibles, la aplicación de descuentos y la presentación de un resumen final con los datos ingresados y la información del plan seleccionado.
## Recursos
* Figma
https://www.figma.com/file/KGftIKxhcVm41kTKMsfTh2/Frontend-
Challenge-2023
* APIs de consumo
user: https://rimac-front-end-challenge.netlify.app/api/user.json
plans: https://rimac-front-end-challenge.netlify.app/api/plans.json

## Estructura de Carpetas
![image](https://github.com/IsamarCDavila/frontend-challenge/assets/22941238/c634e132-6cae-4143-b016-27c23a5bad55)

## Componentes Principales
* Home.tsx
* Plans.tsx
* Summary.tsx

## Home.tsx
Función Principal: Permitir al usuario ingresar sus datos personales y seleccionar las políticas de privacidad y comerciales.

### Características:

* Formulario de entrada con campos de selección y entrada de texto.
* Validación de campos obligatorios.
* Manejo del estado local para almacenar los datos del formulario.
* Redirección a la página de planes después de la validación y la obtención de datos adicionales del usuario desde una API.
## Plans.tsx
Función Principal: Mostrar los planes de seguro disponibles en función de los datos del usuario, permitir la selección de un plan y aplicar un descuento si se cotiza para otra persona.

### Características:

* Manejo del estado para almacenar los planes y la opción seleccionada.
* Filtrado de planes en función de la edad del usuario.
* Aplicación de descuentos cuando corresponde.
* Redirección a la página de resumen con los datos del usuario y el plan seleccionado.

## Summary.tsx
Función Principal: Mostrar un resumen final con los datos del usuario y la información del plan seleccionado, incluyendo el costo con descuento si corresponde.

## Características:

* Manejo del estado recibido desde Plans.
* Renderizado de los detalles del usuario y del plan.
* Navegación de vuelta a Plans con el estado necesario para mantener la selección previa.

## URLs:
Site: https://fastidious-stardust-dfb3ec.netlify.app/
Github: https://github.com/IsamarCDavila/frontend-challenge/