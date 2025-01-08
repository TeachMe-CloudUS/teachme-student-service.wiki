
## Introducción
TeachMe es una plataforma online que busca facilitar el acceso a la educación de forma sencilla y práctica, ayudando a los usuarios a aprender nuevas habilidades y mejorar profesionalmente. Con un diseño pensado para ser fácil de usar, ofrece una variedad de herramientas que hacen que el proceso de aprendizaje sea más accesible y atractivo. Su enfoque principal es gestionar los datos de los cursos (sin impartirlos) a través de funcionalidades como: Registro y administración de estudiantes, gestión de cursos, asignación de estudiantes a cursos, calificar el servicio, fórum y notificaciones.

La app está construida con una arquitectura de microservicios. Este es un estilo de diseño de software que estructura una aplicación como un conjunto de servicios pequeños, autónomos e independientes, que se comunican entre sí a través de APIs. Cada microservicio está enfocado en una función específica y puede ser desarrollado, desplegado y escalado de manera independiente.

---
| Autores por orden alfabético  | Correo  |
| :---- | :---- |
| Nakkar, Rami | rami.nakkar@alum.us.es |
| Rebolledo Villalobos, Esdrick   |  esdrebvil@alum.us.es |
---

## Descripción General de la Aplicación

### Nivel de Acabado 10 puntos.
Nuestra aplicación incluye tanto características básicas como avanzadas en la implementación de microservicios:

- **Características Básicas:** 
  - Definición de API con validaciones.
  - Despliegue utilizando imágenes Docker.
  - Pruebas unitarias e integración.
- **Características Avanzadas:** 
  - Frontend dinámico desarrollado con React, utilizando Redux para el manejo del estado global y Chakra-UI para un diseño de interfaz consistente.
  - Pruebas de componentes de interfaz de usuario y pruebas de End-to-End en el frontend.
  - Pruebas unitarias y pruebas de integración del microservicio.
  - Caché implementado con Redis para optimizar el acceso a datos.
  - Integración con Azure Blob Storage para la carga y descarga de imágenes de perfil de los usuarios.
  - Uso de Resilience4j para aplicar el patrón de Circuit Breaker en llamadas a APIs externas.
  - Creación de un microservicio usando Azure Function para envío de correos electrónicos y Websockets para comunicación en tiempo real.
  - Configuración de un API Gateway con autenticación y limitación de solicitudes (throttling).
  - Comunicación asíncrona entre microservicios utilizando Kafka.
  - Contamos con una documentación detallada de todas las operaciones de la API mediante Swagger (OpenAPI).

### Descripción de la Aplicación
**TeachMe** es una aplicación basada en microservicios diseñada para gestionar cursos y estudiantes. Sus principales funcionalidades incluyen:
- Registro y administración de usuarios.
- Gestión de cursos y asignación de estudiantes.
- Seguimiento del progreso de los estudiantes.
- Valoración del servicio, participación en foros y notificaciones.

---

## Descomposición en Microservicios

### Microservicios Identificados
1. **Microservicio de Cursos:** Gestión de los cursos ofrecidos por la aplicación.
2. **Microservicio de Estudiantes:** Gestión de los perfiles de los estudiantes registrados. *(Implementado por nuestro equipo).*
3. **Microservicio de Certificación:** Certificación de finalización de cursos.
4. **Microservicio de Foro:** Espacio donde los estudiantes pueden interactuar y compartir ideas.
5. **Microservicio de Valoración:** Permite a los estudiantes valorar los cursos realizados.
6. **Microservicio de Notificaciones** Permite al usuario recibir y gestionar notificaciones. *(Implementado por nuestro equipo).*

---
