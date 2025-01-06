
# Documentación del Microservicio student-service de TeachMe

## Tabla de Contenidos
1. [Introducción](#introducción)
2. [Descripción General de la Aplicación](#descripción-general-de-la-aplicación)
3. [Descomposición en Microservicios](#descomposición-en-microservicios)
4. [Descripción del API REST del Servicio de Estudiantes](#descripción-del-api-rest-del-servicio-de-estudiantes)
5. [Justificación de la Implementación](#justificación-de-la-implementación)
6. [Sugerencias de Mejora](#sugerencias-de-mejora)

---

## Introducción
TeachMe es una plataforma online que busca facilitar el acceso a la educación de forma sencilla y práctica, ayudando a los usuarios a aprender nuevas habilidades y mejorar profesionalmente. Con un diseño pensado para ser fácil de usar, ofrece una variedad de herramientas que hacen que el proceso de aprendizaje sea más accesible y atractivo. Su enfoque principal es gestionar los datos de los cursos (sin impartirlos) a través de funcionalidades como: Registro y administración de estudiantes, gestión de cursos, asignación de estudiantes a cursos, calificar el servicio, fórum y notificaciones.

La app está construida con una arquitectura de microservicios. Este es un estilo de diseño de software que estructura una aplicación como un conjunto de servicios pequeños, autónomos e independientes, que se comunican entre sí a través de APIs. Cada microservicio está enfocado en una función específica y puede ser desarrollado, desplegado y escalado de manera independiente.


---

## Descripción General de la Aplicación

### Nivel de Acabado
Nuestra aplicación incluye tanto características básicas como avanzadas en la implementación de microservicios:

- **Características Básicas:** 
  - Definición de API con validaciones.
  - Despliegue utilizando imágenes Docker.
  - Pruebas unitarias e integración.
- **Características Avanzadas:** 
  - Frontend dinámico desarrollado con React, utilizando Redux para el manejo del estado global y Chakra-UI para un diseño de interfaz consistente.
  - Caché implementado con Redis para optimizar el acceso a datos.
  - Integración con Azure Blob Storage para la carga y descarga de imágenes de perfil de los usuarios.
  - Uso de Resilience4j para aplicar el patrón de Circuit Breaker en llamadas a APIs externas.
  - Creación de un microservicio basado en Azure Function para envío de correos electrónicos.
  - Configuración de un API Gateway con autenticación y limitación de solicitudes (throttling).
  - Comunicación asíncrona entre microservicios utilizando Kafka.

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

---

## Customer agreement de la aplicación


https://drive.google.com/drive/folders/14ZXFo268tirRvGKeK0Ao7wWuC51Xqcdy?usp=sharing

---

## Descripción del API REST del Servicio de Estudiantes

### Responsabilidades Principales
El microservicio de Estudiantes gestiona la información de los estudiantes en la plataforma **TeachMe**. Ofrece operaciones CRUD (Crear, Consultar, Actualizar, Eliminar) junto con funcionalidades adicionales como:
- Caché para optimizar la recuperación de datos.
- Publicación de eventos para reflejar cambios en toda la plataforma.

### Funciones Principales
1. **Crear Estudiante**
   - **Endpoint:** `POST /students`
   - **Descripción:** Crea un nuevo estudiante con detalles como nombre, apellido y correo.
   - **Lógica:** Valida la entrada, procesa la creación y retorna un código HTTP 201 (Creado).

2. **Consultar Estudiante**
   - **Endpoint:** `GET /students/{id}`
   - **Descripción:** Recupera la información de un estudiante usando su ID único.

3. **Actualizar Estudiante**
   - **Endpoint:** `PUT /students/{id}`
   - **Descripción:** Actualiza los datos de un estudiante, manteniendo los valores no modificados.

4. **Eliminar Estudiante**
   - **Endpoint:** `DELETE /students/{id}`
   - **Descripción:** Elimina el registro de un estudiante en el sistema.

5. **Inscripción en Cursos**
   - **Lógica:** Permite a los estudiantes inscribirse en cursos y marcarlos como completados.

6. **Publicación de Eventos**
   - **Ejemplo:** `StudentUpdateEvent` para notificar cambios en los perfiles de los estudiantes.

---

## Justificación de la Implementación

### Arquitectura Basada en DDD (Domain-Driven Design)

<img src="https://github.com/user-attachments/assets/53bfb116-87ed-4818-914b-651d8559f808" width="500">

#### Capas Principales:
1. **Capa de Dominio:**
   - Incluye entidades principales como `Student` y objetos de valor.
   - Centraliza la lógica del negocio y asegura consistencia.
2. **Capa de Aplicación:**
   - Coordina acciones como creación, actualización y eliminación de estudiantes.
   - Gestiona la interacción entre el dominio y la infraestructura.
3. **Capa de Infraestructura:**
   - Maneja interacciones con la base de datos, sistemas externos y caché.
   - Ejemplo: `StudentRepository` para MongoDB y Redis.
4. **Capa de Interfaces:**
   - Exposición de endpoints REST para interacción externa.
   - Ejemplo: `StudentController`.

A continuación mostramos una estructura de los paquetes en la arquitectura basada en DDD:
```
us.cloud.teachme.studentservice
├── application
│   ├── adapter
│   ├── command
│   ├── dto
│   ├── port
│   ├── service
├── domain
│   ├── annotation
│   ├── event
│   ├── exception
│   └── model
├── infrastructure
│   ├── config
│   ├── http
│   ├── messaging
│   ├── persistance
│   └── storage
└── web
│   ├── controller
│   └── request
```

#### Ejemplo de Entidad
La entidad `Student` incluye atributos como estudiantes, información personal, información de contacto, cursos inscritos, entre otros. Las reglas de negocio aseguran integridad durante las operaciones como inscripciones.

```java
@Data
@Document("Student")
public class Student {

    private List<String> enrolledCourses = new ArrayList<>();
    private List<String> completedCourses = new ArrayList<>();
    private List<String> forumPosts = new ArrayList<>();

    @Id
    private String id;

    @Indexed(unique = true)
    private UserId userId;

    private ContactInformation contactInformation;
    private ProfileInformation profileInformation;

    private Student(UserId userId, ContactInformation contactInformation, ProfileInformation profileInformation) {
        this.userId = userId;
        this.contactInformation = contactInformation;
        this.profileInformation = profileInformation;
    }

    public static Student createStudent(String userId, ContactInformation contactInformation, ProfileInformation profileInformation) {
        UserId validatedUserId = new UserId(userId);
        return new Student(validatedUserId, contactInformation, profileInformation);
    }

    public void enrollInCourse(String courseId) {
        if (enrolledCourses.contains(courseId)) {
            throw new AlreadyEnrolledInCourseException(courseId);
        }

        if (enrolledCourses.size() >= this.profileInformation.getPlan().getMaxCourses()) {
            throw new EnrollmentLimitReachedException(this.profileInformation.getPlan());
        }

        enrolledCourses.add(courseId);
    }

    public void completeCourse(String courseId) {
        if (!enrolledCourses.contains(courseId)) {
            throw new NotEnrolledInCourseException(courseId);
        }

        if (completedCourses.contains(courseId)) {
            throw new CourseAlreadyCompletedException(courseId);
        }

        completedCourses.add(courseId);
    }
}

```
### Frontend que permite hacer todas las operaciones de la API
### Despliegue y accesibilidad desde la nube
### La API que gestione el recurso también debe ser accesible en una dirección bien versionada.
### Documentación Swagger detalles

Swagger UI Documentation: https://teachme-student-service.info/swagger-ui/index.html


### Uso de MongoDB u otra base de datos no SQL.

Comenzamos añadiendo las dependencias necesarias en el archivo pom.xml:
```xml
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-data-mongodb</artifactId>
		</dependency>
```

En esta configuración especificamos las credenciales, la URL del servidor y la base de datos students, que será utilizada para almacenar nuestros documentos.
```properties
# MongoDB
spring.data.mongodb.uri=mongodb://user:pass@localhost:27017
spring.data.mongodb.database=students
```
Para que los objetos en nuestra aplicación se almacenen correctamente en MongoDB, utilizamos las anotaciones proporcionadas por Spring Data MongoDB.
Por ejemplo, la clase Student se mapea a la colección Student en MongoDB:
```java
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index.Indexed;

@Data
@Document("Student")
public class Student {

    @Id
    private String id;

    @Indexed(unique = true)
    private String userId;

    private List<String> enrolledCourses = new ArrayList<>();
    private List<String> completedCourses = new ArrayList<>();
    private List<String> forumPosts = new ArrayList<>();

    private ContactInformation contactInformation;
    private ProfileInformation profileInformation;

}

```

Utilizamos el enfoque de Spring Data para crear un repositorio basado en la interfaz MongoRepository. Así interactuamos con MongoDB sin necesidad de escribir queries complejas:
```java

import org.springframework.data.mongodb.repository.MongoRepository;

public interface MongoStudentRepository extends MongoRepository<Student, String> {

    Optional<Student> findByUserId(String userId);
}
```

Finalmente, integramos el repositorio para realizar operaciones en la base de datos desde los servicios de la aplicación:
```java
@Service
@RequiredArgsConstructor
public class StudentService {

    private final MongoStudentRepository studentRepository;

    @Cacheable("studentsList")
    public List<StudentDto> getStudents() {
        List<Student> students = studentRepository.findAll();
        return students.stream()
                .map(StudentDto::new)
                .collect(Collectors.toList());
    }
}
```

### Validación de datos antes de almacenarlos en la base de datos (mongoose)
### Se debe utilizar gestión del código fuente y mecanismos de integración continua:

https://github.com/TeachMe-CloudUS/teachme-student-service.git

o El código debe estar subido a un repositorio de Github siguiendo Github flow.

o El código debe compilarse y probarse automáticamente usando GitHub Actions u otro sistema de integración continua en cada commit.

### Definición Imagen Docker del proyecto

Creamos una imagen Docker personalizada para nuestra aplicación utilizando un archivo Dockerfile. Este archivo contiene las instrucciones necesarias para construir una imagen capaz de ejecutar nuestra aplicación Spring Boot.

#### Configuración del Dockerfile

```java
FROM eclipse-temurin:17 AS build

RUN apt-get update && apt-get install -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

ENV MAVEN_HOME=/usr/share/maven
ENV MAVEN_CONFIG="/root/.m2"

WORKDIR /app

COPY .mvn/ .mvn/
COPY mvnw .

COPY pom.xml /app/pom.xml
RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \
    ./mvnw dependency:go-offline

COPY . /app
RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \
    ./mvnw clean package -DskipTests

FROM eclipse-temurin:23-jre-alpine

RUN apk add --no-cache python3 py3-pip supervisor

COPY --from=build /app/target/student-service-0.0.1-SNAPSHOT.jar /app/student-service.jar

COPY config/supervisord.conf /etc/supervisord.conf

EXPOSE 8080

CMD ["/usr/bin/supervisord", "-c", "/etc/supervisord.conf"]
```
#### Construcción y Ejecución de la Imagen Docker

1. Construir la imagen:
```
docker build -t student-service .
```
2. Ejecutar el contenedor:
```
docker run -p 8080:8080 student-service
```
#### Simplificación del Despliegue con Docker Compose

Usamos Docker Compose para gestionar los servicios asociados (como la base de datos y el caché) y simplificar el despliegue.
```yml
services:
  student-service:
    build:
      context: .
      dockerfile: Dockerfile.dev
      secrets:
        - source: maven_settings
    container_name: student-service
    volumes:
      - .:/app
      - ./target:/app/target
    environment:
      - SPRING_PROFILES_ACTIVE=dev
      - SPRING_DEVTOOLS_RESTART_ENABLED=true
    ports:
      - "8080"
      - "35729"
    depends_on:
      - mongo-db
      - redis-cache
    networks:
      - teachme-network
      - proxy-network
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.teachme-student-service.rule=Host(`teachme-student-service.localhost`)"
      - "traefik.http.services.teachme-student-service.loadbalancer.server.port=8080"

  mongo-db:
    image: mongodb/mongodb-community-server:6.0.12-ubi8
    environment:
      - MONGO_INITDB_ROOT_USERNAME=user
      - MONGO_INITDB_ROOT_PASSWORD=pass
    ports:
      - "27017"
    networks:
      - teachme-network
      - proxy-network
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.teachme-student-service-db.rule=Host(`teachme-student-service.db.localhost`)"
      - "traefik.http.services.teachme-student-service-db.loadbalancer.server.port=8080"

  redis-cache:
    image: redis/redis-stack-server:latest
    ports:
      - "6379"
    networks:
      - teachme-network

secrets:
  maven_settings:
    file: ~/.m2/settings.xml

networks:
  teachme-network:
    external: true
  proxy-network:
    external: true
```

### Test

Debe haber pruebas de componente implementadas en Javascript para el código del backend utilizando Jest (el usado en los ejercicios) o similar. Como norma general debe haber tests para todas las funciones del API no triviales de la aplicación. Probando tanto escenarios positivos como negativos.

### Pruebas de integración con la base de datos.

### API Gateway con autenticación y limitación de solicitudes 

### Cachés para optimizar el acceso a datos usando Redis

Implementamos caché usando Redis para optimizar el acceso a datos frecuentemente consultados. Configuramos las dependencias y las propiedades necesarias, y habilitamos el manejo de caché en servicios clave mediante las anotaciones @Cacheable y @CacheEvict. Esto nos permitio reducir la carga sobre la base de datos y mejorar el rendimiento general de la aplicación.


Comenzamos agregando las dependencias de Spring Data Redis en el archivo pom.xml  para que la aplicación se conecte a Redis y utilice sus funcionalidades
```xml
                <dependency>
			<groupId>org.springframework.data</groupId>
			<artifactId>spring-data-redis</artifactId>
		</dependency>
```

Luego agregamos la configuración en el archivo application.properties

```properties
spring.data.redis.host=localhost
teachme.cache.enabled=true

```
Creamos el archivo de configuración RedisCacheConfig como gestor de caché basado en Redis para la aplicación.
```java
@Configuration
public class RedisCacheConfig {

    @Bean
    public CacheManager cacheManager(@Value("${teachme.cache.enabled}") String cacheEnabled, RedisConnectionFactory redisConnectionFactory) {
        if (cacheEnabled.equals("false")) {
            return new NoOpCacheManager();
        }

        RedisCacheConfiguration cacheConfig = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(new GenericJackson2JsonRedisSerializer()));

        return RedisCacheManager.builder(RedisCacheWriter.nonLockingRedisCacheWriter(redisConnectionFactory))
                .cacheDefaults(cacheConfig)
                .build();
    }
}
```

En este método implementamos la anotación @Cacheable para optimizar el rendimiento y reducir la carga en la base de datos al obtener la lista de estudiantes. La clave del caché se define como "studentsList", permitiendo que los datos consultados se almacenen en Redis para futuras solicitudes.

```java
@Override
@Cacheable("studentsList")
public List<StudentDto> getStudents() {
    List<Student> students = studentRepository.findAllStudents();
    return students.stream()
            .map(StudentDto::new)
            .collect(Collectors.toList());
}
```

### Azure Blob Storage para la integración de imágenes de perfil

Para comenzar integramos Azure Blob Storage añadiendo la dependencia en el archivo pom.xml. Esto permite interactuar con el almacenamiento en Blob de Azure en nuestra aplicación.
```xml
		<dependency>
			<groupId>com.azure</groupId>
			<artifactId>azure-storage-blob</artifactId>
			<version>${azure.blobstore.version}</version>
		</dependency>
```
Luego definimos las propiedades necesarias en el archivo de configuración para conectar la aplicación con el Azure Blob Storage
```properties
# Blob Storage
us.cloud.teachme.azure.blob-storage.connection-string=${BLOB_STORAGE_CONNECTION_STRING}
us.cloud.teachme.azure.blob-storage.container-name=${BLOB_STORAGE_CONTAINER_NAME}
spring.servlet.multipart.max-file-size=5MB
spring.servlet.multipart.max-request-size=5MB
```
Creamos una configuración específica para establecer el cliente y el contenedor en Azure Blob Storage:
```java
import com.azure.storage.blob.*;
import com.azure.storage.blob.models.*;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AzureBlobStorageConfig {

    private final AzureConfigurationProperties azureConfigurationProperties;

    public AzureBlobStorageConfig(AzureConfigurationProperties azureConfigurationProperties) {
        this.azureConfigurationProperties = azureConfigurationProperties;
    }

    @Bean
    public BlobContainerClient blobContainerClient() {
        var blobServiceClient = new BlobServiceClientBuilder()
                .connectionString(azureConfigurationProperties.getConnectionString())
                .buildClient();

        return blobServiceClient.getBlobContainerClient(azureConfigurationProperties.getContainerName());
    }
}
```
Implementamos la lógica en ProfilePictureService para manejar las imágenes de perfil. Este servicio interactúa con Azure Blob Storage mediante un puerto (StoragePort):
```Java
@Service
@RequiredArgsConstructor
public class ProfilePictureService implements ProfilePictureAdapter {

    private final StoragePort storagePort;
    private final StudentRepository studentRepository;

    @Override
    public String upload(UploadProfilePictureCommand command) {
        Student student = studentRepository.findStudentByUserId(command.userId())
                .orElseThrow(() -> new StudentNotFoundByUserIdException(command.userId()));

        String fileUrl = storagePort.uploadFile(command.userId(), command.image());

        student.getProfileInformation().setProfilePicture(fileUrl);
        studentRepository.saveStudent(student);

        return fileUrl;
    }

    @Override
    public void delete(DeleteProfilePictureCommand command) {
        Student student = studentRepository.findStudentByUserId(command.userId())
                .orElseThrow(() -> new StudentNotFoundByUserIdException(command.userId()));

        storagePort.deleteFile(command.userId());

        student.getProfileInformation().setProfilePicture(null);
        studentRepository.saveStudent(student);
    }
}

```
### Circuit Breaker para APIs externas

Utilizamos Resilience4j para implementar el patrón de Circuit Breaker en los servicios que hacen llamadas a APIs externas

Para integrar Resilience4j con Spring Boot, primero añadimos las dependencias necesarias al archivo pom.xml de nuestro proyecto. Esto nos permitió aprovechar las funcionalidades que ofrece la biblioteca para manejar fallos, aplicar patrones de resiliencia como el Circuit Breaker y configurar su comportamiento desde Spring Boot. La dependencia añadida es:


```xml
                 <dependency>
			<groupId>io.github.resilience4j</groupId>
			<artifactId>resilience4j-spring-boot3</artifactId>
			<version>2.0.2</version>
		</dependency>
```


Para configurar los parámetros específicos del Circuit Breaker, editamos el archivo application.properties. Aquí definimos las propiedades asociadas a los comportamientos del Circuit Breaker, tales como las ventanas deslizantes, la cantidad mínima de llamadas necesarias, el umbral de tasa de fallos y las transiciones de estado (abierto, cerrado, medio abierto).

En el caso del student-service, configuramos el comportamiento de este servicio de la siguiente forma:

```properties
# Circuit breaker
resilience4j.circuitbreaker.instances.student-service.registerHealthIndicator=true
resilience4j.circuitbreaker.instances.student-service.slidingWindowSize=50
resilience4j.circuitbreaker.instances.student-service.permittedNumberOfCallsInHalfOpenState=5
resilience4j.circuitbreaker.instances.student-service.slidingWindowType=TIME_BASED
resilience4j.circuitbreaker.instances.student-service.minimumNumberOfCalls=15
resilience4j.circuitbreaker.instances.student-service.waitDurationInOpenState=30s
resilience4j.circuitbreaker.instances.student-service.failureRateThreshold=40
resilience4j.circuitbreaker.instances.student-service.eventConsumerBufferSize=20
```

Para aplicar el Circuit Breaker al servicio que maneja la subida de imágenes del perfil de los estudiantes, uploadFile es el método que interactúa con una API externa responsable del almacenamiento. Este método está anotado con @CircuitBreaker, lo que permite la integración de Resilience4j directamente en los métodos de negocio:

```java
@CircuitBreaker(name = "student-service", fallbackMethod = "uploadFallback")
private String uploadFile(UploadProfilePictureCommand command) {
    return storagePort.uploadFile(command.userId(), command.image());
}
```
La anotación @CircuitBreaker recibe el nombre del servicio (student-service), lo que vincula este método al Circuit Breaker configurado. Además, también se define un método de fallback, uploadFallback, que se ejecutará si el Circuit Breaker detecta fallos repetidos.

Método de Fallback:

Cuando el Circuit Breaker se activa (abierto debido a fallos en las APIs externas), el método de fallback es invocado para manejar la excepción. En este caso, se lanza una excepción personalizada que informa que no se pudo procesar la carga de la imagen:
```java
 public String uploadFallback(UploadProfilePictureCommand command, Throwable throwable) {
        throw new StudentNotFoundByUserIdException(throwable.getMessage());
    }
```

Una vez configurado en el **profilePictureService**, implementamos el mismo patrón de Circuit Breaker en otros servicios de la plataforma, como **EnrollmentService** y **GetCoursesService**, que también consumen APIs externas.

### Añadimos otro Microservicio utilizando Azure Function para envío de correos

### Kafka para comunicación asíncrona

Para facilitar la comunicación asíncrona en nuestra aplicación, hemos implementado Apache Kafka como sistema de mensajería. Esto permite que los diferentes microservicios puedan intercambiar eventos de forma independiente sin tener que esperar respuestas inmediatas. La implementación se realiza en varias fases, y a continuación describimos como lo hemos hecho.

#### 1. Incorporación de Dependencias de Kafka en el Proyecto

Lo primero que hicimos fue agregar las dependencias necesarias para utilizar Kafka dentro de nuestra aplicación. Esto se hace en el archivo pom.xml de nuestro proyecto.

```xml
		<dependency>
			<groupId>us.cloud.teachme</groupId>
			<artifactId>kafka-config</artifactId>
			<version>0.0.2-SNAPSHOT</version>
		</dependency>
```

Esta dependencia incluye la configuración básica de Kafka, asegurando que la comunicación asíncrona pueda configurarse de forma sencilla.

#### 2. Configuración de Kafka en application.properties

A continuación, realicamos la configuración básica de Kafka en el archivo application.properties para conectar nuestro servicio con el broker de Kafka:

```properties
# Kafka
kafka-config.bootstrap-server=http://kafka:9092
kafka-config.group-id=teachme-student-service
```

#### 3. Creación de los Topics en KafkaConfig.java

Para organizar cómo los servicios enviarán y recibirán los eventos, necesitamos configurar los topics de Kafka. Los topics sirven como canales a través de los cuales se distribuyen los mensajes (eventos).

Creamos la clase de configuración KafkaConfig.java donde definimos los topics necesarios para nuestra aplicación:

```java
package us.cloud.teachme.studentservice.infrastructure.config;

import lombok.AllArgsConstructor;
import org.apache.kafka.clients.admin.NewTopic;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Import;
import org.springframework.kafka.annotation.EnableKafka;
import us.cloud.teachme.studentservice.domain.event.EventName;

@EnableKafka
@Configuration
@AllArgsConstructor
@Import(us.cloud.teachme.kafkaconfig.config.KafkaConfig.class)
public class KafkaConfig {

    @Bean
    public NewTopic updateStudentTopic() {
        return new NewTopic(EventName.STUDENT_UPDATED.getName(), 1, (short) 1);
    }

    @Bean
    public NewTopic completeCourseTopic() {
        return new NewTopic(EventName.COURSE_COMPLETED.getName(), 1, (short) 1);
    }
}
```

#### 4. Publicación de Eventos a Kafka (Usando KafkaEventPublisher)

En nuestra aplicación, los eventos deben ser publicados en Kafka para que otros microservicios puedan escuchar y reaccionar a ellos. Implementamos el servicio KafkaEventPublisher para publicar eventos en Kafka usando el KafkaTemplate proporcionado por Spring Kafka.

```java
package us.cloud.teachme.studentservice.infrastructure.messaging;

import lombok.RequiredArgsConstructor;
import org.springframework.kafka.core.KafkaTemplate;
import org.springframework.stereotype.Service;
import us.cloud.teachme.studentservice.application.port.EventPublisher;
import us.cloud.teachme.studentservice.domain.event.DomainEvent;

@Service
@RequiredArgsConstructor
public class KafkaEventPublisher implements EventPublisher {

    private final KafkaTemplate<String, Object> kafkaTemplate;

    @Override
    public void publish(DomainEvent event) {
        kafkaTemplate.send(event.getEventName(), event);
    }
}
```



---


## Sugerencias de Mejora

1. **Introducción:**
   - Añadir una visión general de la aplicación, resaltando características únicas y beneficios para los usuarios.

2. **Detalles Faltantes:**
   - Incluir ejemplos de payloads de solicitudes/respuestas para cada endpoint.
   - Incorporar diagramas que muestren las interacciones entre microservicios.

3. **Pruebas y Monitoreo:**
   - Especificar las estrategias de pruebas utilizadas (unitarias, de integración, etc.).
   - Detallar las herramientas de monitoreo usadas en producción (Prometheus, Grafana, etc.).

4. **Características de Escalabilidad:**
   - Expandir la explicación sobre Kafka y Circuit Breaker para enfatizar confiabilidad y escalabilidad.

---

## Conclusión
*Añadir: Resumen de las características de la aplicación y su importancia en la gestión eficiente de estudiantes y cursos.*

---

*Nota: Asegúrate de vincular este documento con el repositorio de código correspondiente y proporcionar documentación técnica adicional en la wiki para facilitar la colaboración.*
