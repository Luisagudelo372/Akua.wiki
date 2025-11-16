# 1. Project Requirements
| Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|-------------------------|--------------------------|----------------------|---------|
| **FN01** | If the user is not registered, THEN the system must allow new users to register. | Yes | 1 |
| **FN02** | If the user attempts to register, THEN the system must require certain minimum criteria for registration. If these requirements are not met, the user will not be able to register. | Yes | 1 |
| **FN03** | If the user enters incorrect credentials during login, THEN the system should display an authentication error message. | Yes | 1 |
| **FN04** | If the user is logged in, THEN the system must allow the user to save custom routes. | Yes | 4 |
| **FN05** | If the user is logged in, THEN the system should display sites of interest depending on the user's preferences. | Yes | 3 |
| **FN06** | If the user is logged in, THEN the system should allow the user to rate the sites they have visited. | Yes | 4 |
| **FN07** | If the user is logged in, THEN the system must allow them to log out at any time. | Yes | 2 |
| **FN08** | If the user is logged in, THEN the system should provide an AI tool that allows the user to plan their travel route using AI. The AI should provide information on routes, accommodation, and tourist attractions. | Yes | 3 |
| **FN09** | If the user performs a search, the system should filter sites by location, estimated price, type of activity, and ratings from other users. | Yes | 2 |
| **FN10** | If the user is logged in, THEN the system must allow travel routes to be modified at any time. | No |  |
| **FN11** | If the user consults a site of interest, the system should display reviews and ratings from other users. | Yes | 4 |
| **FN12** | If the user is logged in, THEN the system should use AI to show an estimate of the total cost of visiting each place. | Yes | 3 |
| **FN13** | If the user is logged in, THEN the system should allow them to save a list of places they have already visited. | Yes | 4 |
| **FN14** | If the user is logged in, THEN the system should save their profile information. | Yes | 3 |
| **FN15** | If the user is logged in, THEN the system should allow other users to view their profile. | Yes | 4 |
| **FN16** | While the user is viewing a specific location, the system could display the most recent ratings for that location. | Yes | 3 |
| **FN17** | If the user is logged in, THEN the system should allow users to select their preferences in terms of price range and places of interest. | Yes | 2 |
| **FN18** | If the user is logged in, THEN the system should allow the user to modify or delete their ratings for sites or activities. | Yes | 3 |
| **FN19** | If the user is logged in, THEN the system could allow the user to modify the ratings and information of tourist sites in real time. | Yes | 3 |
| **FN20** | If the user is logged in, THEN the system must allow the user to modify their profile data and search preferences. | Yes | 3 |
| **US01** | The website should display interactive maps that clearly show the location of each point of interest, restaurant, and recommended activity. | Yes | 2 |
| **US02** | The web application should handle errors by providing clear and useful error messages. | Yes | 4 |
| **US03** | The web application must be consistent in all its typography, using the same font family and size hierarchy. | Yes | 4 |
| **US04** | The web application must be responsive to different device sizes without affecting the interactive and complete display of information. | Yes | 4 |
| **US05** | The website should include essential information that is visible at a glance: estimated price, time required, average rating, and distance from the user's current location. | Yes | 4 |
| **DB01** | All user profiles in the database must have a unique username to ensure data integrity and avoid duplicate accounts. | Yes | 3 |
| **DB02** | The user entity must be related to the routes entity in a 1-to-many relationship, since a user can have up to 10 routes at a time. | No |  |
| **DB03** | Users will be able to access their saved routes, as they can consult them at any time. | Yes | 4 |
| **DB04** | Passwords stored in the database must be encrypted using encryption algorithms to protect confidential user information. | Yes | 4 |
| **DB05** | The database must be backed up every 24 hours to prevent data loss in the event of a system failure. | No |  |
# 2. System Design

## 2.1. Deployment View

![Image](https://github.com/user-attachments/assets/f196171a-6d8b-4e31-a852-392f185b5a83)


---

## 2.2. Implementation View

![Image](https://github.com/DorianAlejandroGuisaoO/Taller3_P1_IA/blob/b9694e15f06b7901e335622fc7b72168284b6ad1/DIAGRAMA%20COMPONENTES.jpg)


---

## 2.3. Data Model

![Image](https://github.com/DorianAlejandroGuisaoO/Taller3_P1_IA/blob/a270bcd2b74bd4c527ff7fb52c1c3b8e5878a9cb/Diagrama%20Datos%20Akua.drawio.png)


---
# 3. Usability analysis [Perform a usability analysis of the solution. Capture information of two or three users interacting with the solution and fill in the following table.]

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|-----------------------------|----------------------------------------|
# 3. Usability analysis [Perform a usability analysis of the solution. Capture information of two or three users interacting with the solution and fill in the following table.]

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|------------------------|-----------------------------|----------------------------------------|
| Cuando los usuarios escriben una reseña, tienen que escribir mucho texto. Sería mejor tener opciones de filtros predefinidos o categorías de calificación en vez de solo una caja de texto. | Meter un sistema de reseñas más organizado con categorías para calificar (limpieza, servicio, relación calidad-precio, etc.) y etiquetas predefinidas que los usuarios puedan seleccionar. Dejar un campo opcional para que agreguen comentarios extra si quieren. | Yes |
| Los usuarios se confundían al navegar entre sus rutas guardadas y sus lugares visitados. El menú no es muy intuitivo. | Reorganizar el dashboard del usuario con secciones claras y con íconos visuales. Hacer una sección unificada "Mis Viajes" con pestañas para "Rutas Planeadas" y "Lugares Visitados". | Yes |
| Algunos usuarios no entendían bien cómo usar el planificador de rutas con IA y no sabían qué información meter para que les diera buenas recomendaciones. | Poner un wizard o formulario paso a paso para el planificador con instrucciones claras y ejemplos. Agregar templates de "Plan Rápido" para tipos comunes de viajes (escapada de fin de semana, viaje familiar, etc.). | Yes |
| Los usuarios dijeron que cuando agregaban una reseña nueva a un lugar que ya tenía rating, el promedio no se calculaba bien. Por ejemplo, si un lugar tenía 4.90 y agregaban una review de 3 estrellas, el rating quedaba en 3.0 en vez de hacer el promedio entre ambos. | Modificar la función de actualización de rating para que tome en cuenta el rating inicial como un voto y calcule el promedio correcto con todas las reviews. Así si un lugar tiene 4.90 y le ponen 3 estrellas, el nuevo rating sería (4.90 + 3) / 2 = 3.95. | Yes |
| Al generar una ruta con la IA, los usuarios querían ver el recorrido en Google Maps pero solo les aparecía la ciudad de destino. No sabían cómo llegar ni qué paradas hacer durante el viaje según el itinerario generado. | Implementar un método que extraiga automáticamente los lugares mencionados en el itinerario de la IA y los agregue como waypoints en la URL de Google Maps. Así la ruta mostraría: ubicación actual → ciudad destino → lugar 1 → lugar 2, etc., en el orden cronológico del itinerario. | Yes |
| Cuando veían los detalles de una ruta generada en el modal, el formato se mostraba diferente dependiendo de cuántos días fuera el viaje. Las rutas de 1 día se veían diferentes a las de 3 o 5 días, con algunos días apareciendo sin saltos de línea y todo seguido, haciéndolo difícil de leer. | Crear un script de JavaScript que normalice el formato de texto que viene de la IA, agregando saltos de línea automáticamente después de números y guiones, y aplicando siempre el mismo estilo visual con colores consistentes (títulos en rojo, palabras clave en naranja, texto normal en gris). | Yes |

# 4. Repository


**Project Repository:** [https://github.com/Luisagudelo372/Akua](https://github.com/Luisagudelo372/Akua)

# 5. Video



# 6. Project Management

## 6.1. Backlog
**Backlog link:** [https://github.com/users/Luisagudelo372/projects/2](https://github.com/users/Luisagudelo372/projects/2)

