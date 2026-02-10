
# Akua: tu viaje, tu ruta, tu manera.

--- 

Akua is our project for the course Proyecto Integrador 1. In this wiki, you will find all the information about Akua: from its concept and description to the technical details that support it.

Developed by: Dorian Alejandro Guisao Ospina, Luis Alfonso Agudelo Ramirez, Julián Lara Aristizábal y Ginna Alejandra Valencia Macuace
<img src="https://github.com/user-attachments/assets/f052d337-5d6b-44d3-af70-cd23763c69e8"
     width="900">


---

### 4.4 Descripción de los Componentes

El sistema **Porvoz** se compone de los siguientes componentes principales:

- **Frontend Web:**  
  Interfaz de usuario accesible desde navegador web, encargada de la interacción con el cuidador para la gestión de pacientes, medicamentos y recordatorios. 
 
  **Tecnologías:** HTML, CSS y JavaScript.

- **Backend / API:**  
  Componente responsable de la lógica de negocio, autenticación de usuarios, gestión de pacientes, medicamentos, recordatorios y el registro de llamadas.
  
  **Tecnologías:** Django (framework backend en Python).

- **Base de Datos:**  
  Sistema de almacenamiento persistente que guarda la información de usuarios, pacientes, medicamentos, recordatorios y el historial de llamadas realizadas por el sistema. 
 
  **Tecnologías:** MySQL.

- **Servicio de Llamadas Automatizadas con IA:**  
  Componente encargado de generar llamadas automatizadas o simulaciones de recordatorios mediante mensajes de voz generados con inteligencia artificial. Para el MVP se utilizarán servicios de voz gratuitos o de prueba, priorizando soluciones open source o planes sin costo, con el fin de reducir gastos y validar la idea sin inversiones comerciales.  

  **Tecnologías:** Servicios de generación de voz con IA gratuitos.

---

<img src="https://github.com/user-attachments/assets/310ec7c2-cf42-475f-bac2-b843c5327136"
     width="900"
     alt="Diagrama de componente">

<img src="https://github.com/user-attachments/assets/78f8f8a6-5eeb-4183-bbfd-3b01bb0b79ca"
     width="900">




