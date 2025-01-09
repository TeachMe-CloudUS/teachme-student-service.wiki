### Microservicio de Notificaciones

El microservicio de notificaciones esta diseñado para gestionar la comunicación hacia los usuarios mediante notificaciones en tiempo real y correos electrónicos automatizados. El repositorio del notification-service se encuentra [aquí](https://github.com/TeachMe-CloudUS/teachme-notification-service).

#### Funciones Principales:
Se encarga de consumir eventos clave generados por otros componentes del sistema, como el registro de nuevos usuarios o la finalización de un curso. A partir de estos eventos, procesa la información relevante y genera notificaciones automatizadas que se envían a los usuarios. Además, incluye el envío de correos electrónicos personalizados con resultados asociados a estos eventos, asegurando una comunicación eficiente y en tiempo real.

1. Envío de Notificaciones:
* Al registrarse: El sistema envía una notificación para dar la bienvenida al usuario y confirmar el registro exitoso.
* Al completar un curso: Se notifica al usuario sobre la finalización, acompañada de mensajes de motivación o certificados digitales, si corresponde.
2. Envío de Correos Electrónicos:
* Registro: Al completar el proceso de registro, el microservicio genera y envía un correo con información de bienvenida, activación de cuenta o detalles importantes.
* Finalización de Curso: Se envía un correo de confirmación felicitando al usuario por el logro alcanzado, incluyendo información adicional sobre los siguientes pasos o recursos recomendados.

#### Tecnología Utilizada:
Azure Functions: Maneja el envío de correos electrónicos de manera eficiente y escalable.

Websockets: Permite emitir notificaciones en tiempo real a los usuarios conectados.

Apache Kafka: Utilizado para la comunicación asíncrona entre servicios, asegurando la entrega confiable de eventos y mensajes.

#### Beneficios:
Automatización Total: Procesos como registro y finalización de cursos son completamente automatizados.

Eficiencia y Escalabilidad: Al usar Azure Function y Kafka, se asegura un desempeño óptimo y respuesta en tiempo real.

Interacción Personalizada: Mensajes diseñados para mejorar la experiencia y el compromiso del usuario.

Nuestro microservicio de notificaciones mejora la experiencia del usuario, fortaleciendo la comunicación y la interacción con la plataforma de manera fluida y eficiente.

En el siguiente diagrama mostramos la arquitectura del sistema que diseñamos para gestionar notificaciones utilizando los diferentes componentes.

<img width="722" alt="Captura de pantalla 2025-01-08 a las 15 28 04" src="https://github.com/user-attachments/assets/404b3734-7353-48e8-9421-380501ef1885" />

En este diagrama demostramos cómo los microservicios pueden comunicarse de manera eficiente utilizando eventos y sistemas de mensajería como Kafka. Cada servicio se mantiene desacoplado, permitiendo una escalabilidad y mantenimiento independientes, mientras que los usuarios reciben notificaciones en tiempo real gracias a la integración de Websockets.

<img width="856" alt="Captura de pantalla 2025-01-08 a las 15 31 35" src="https://github.com/user-attachments/assets/1fde7cf8-f3e0-4a55-a13d-3587447674b0" />

En el siguiente correo vemos una demostración del mensaje automatizado que recibe el usuario a la hora de completar un curso: 

<img width="962" alt="image" src="https://github.com/user-attachments/assets/2e07080d-d7c0-44b2-9162-001367c2341f" />
