## Microservicio de Student-Service

El microservicio de Student se encarga de gestionar la información de los estudiantes dentro de la plataforma TeachMe. Su principal función es permitir la administración de datos personales, preferencias de perfil, inscripción en cursos, entre otros. Este servicio proporciona operaciones como la creación de nuevos estudiantes, actualización de información, consulta y eliminación de registros. Además, integra funcionalidades adicionales como caché para optimizar la recuperación de datos y la publicación de eventos para reflejar cambios relevantes en toda la aplicación. Su diseño asegura una experiencia eficiente y personalizada para cada usuario, alineándose con los objetivos generales de la plataforma.

Nivel de acabado 10 puntos.


## API REST del Servicio de Estudiantes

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

### API Gateway con autenticación y limitación de solicitudes
Para el microservicio de Student, implementamos un mecanismo de autenticación y autorización que permite que todos los estudiantes tengan acceso a su propio perfil.
La autenticación se maneja a través de un token JWT que se pasa en cada solicitud. El token es extraído del encabezado de la solicitud, y un método específico se encarga de validar este token para obtener el userId del estudiante autenticado.


### Frontend que permite hacer todas las operaciones de la API

En el archivo routes.ts hemos configurado las rutas esenciales para el funcionamiento del frontend de nuestra aplicación, en nuestro caso relacionadas con la gestión y visualización del perfil de los usuarios. Utilizando el enumerado AppRoute, definimos rutas que permiten a los usuarios acceder y gestionar su perfil, completar información adicional, y visualizar sus certificados. Estas rutas facilitan la navegación fluida en el sistema, permitiendo que los usuarios se desplacen entre secciones como su perfil personal, su lista de certificados, o la edición de sus datos.

```properties
export enum AppRoute {
  LANDING = "/",
  HOME = "/home",
  LOGIN = "/login",
  SIGNUP = "/signup",
  PROFILE = "/profile",
  COMPLETE_PROFILE = "/complete",
  CERTIFICATES = "/certificates",
  RATING = "/courses/:id/ratings",
  SWAGGER = "/docs/:service",
  COURSESLIST = "/courses",
  COURSE = "/courses/:id",
  FORUM = "/forums/:id",
  NOTIFICATIONS = "/notifications",
  NOTIFICATION = "/notifications/:id",
  NOT_FOUND = "*",
}
```
En el caso de nuestro microservicio, en la sección de Profile, la vista correspondiente de la interfaz de usuario permite a los usuarios gestionar y visualizar sus datos personales, configurar su perfil y acceder a todos sus detalles de manera intuitiva.

<img width="400" alt="Captura de pantalla 2025-01-06 a las 16 16 14" src="https://github.com/user-attachments/assets/52bca10b-c522-4a3c-bc49-aa89f8f70c37" /><img width="400" alt="Captura de pantalla 2025-01-06 a las 16 16 29" src="https://github.com/user-attachments/assets/101f8941-9093-4fcd-b417-25cf5a24c654" /><img width="400" alt="Captura de pantalla 2025-01-07 a las 15 30 28" src="https://github.com/user-attachments/assets/88b8bc46-edff-4936-9c70-7b9d4683b056" />


### Pruebas de interfaz de usuario

#### e2e test frontend 

En estas pruebas verificamos el funcionamiento completo de la aplicación desde el punto de vista del usuario. Simulamos el flujo completo de interacción desde el frontend hasta el backend para garantizar que todas las partes del sistema trabajen juntas de manera correcta. Utilizamos herramientas como Cypress o Selenium para automatizar y ejecutar escenarios que replican el comportamiento real del usuario, como registrar un usuario o completar un curso.

![image](https://github.com/user-attachments/assets/8a8e75c0-490d-4bb0-8d4c-185e5e449bd5)

#### Component test frontend

También realizamos pruebas unitarias para validar el comportamiento individual de los componentes de la interfaz. Con esto nos aseguramos que cada componente funcione de manera correcta y se renderice según lo esperado con diferentes estados y entradas. Estas pruebas las desarrollamos con frameworks como Jest y React Testing Library para garantizar que los botones, formularios y componentes visuales respondan de manera adecuada.

![image](https://github.com/user-attachments/assets/cfb4c23d-2a1d-4c88-9bf9-a9b498f02451)



### Despliegue y accesibilidad desde la nube

El despliegue de nuestra aplicación lo realizamos utilizando servicios en la nube proporcionados por Microsoft Azure. Los principales componentes que utilizamos:
* (Azure Functions): Implementamos funciones serverless para la gestión de tareas específicas como el envío de correos electrónicos, bajo el nombre teachme-az-mail-function. Esto nos permitió escalar y procesar eventos de forma eficiente y asíncrona.
* Application Insights: Integramos herramientas de monitoreo, como teachme-az-mail-function Application Insights, para rastrear telemetría y diagnosticar posibles problemas en las aplicaciones desplegadas.
* Kubernetes (AKS): Despliegue del servicio de Kubernetes teachme-k8s-cluster en West US para orquestar y manejar microservicios de la aplicación.
* Identidad Administrada (Managed Identity): Configuración de seguridad a través de teachme-mail-az-id, la identidad administrada que permite acceso seguro a otros servicios de Azure.
* Plan de App Service: Uso del servicio ASP-rgfis25-afb0 que proporcionó el entorno necesario para alojar las aplicaciones y funciones desarrolladas.
* Detección Inteligente de Application Insights: Habilitada para garantizar la observación proactiva de métricas importantes y resolver problemas en tiempo real.

<img width="1413" alt="image" src="https://github.com/user-attachments/assets/f5d732a4-2003-4bee-ba50-9ac08467c86d" />

<img width="581" alt="image" src="https://github.com/user-attachments/assets/534dce49-7bf8-4f53-9af0-b8caccbf3ca4" />

<img width="1415" alt="image" src="https://github.com/user-attachments/assets/52c5c3cc-27ce-41b3-8cd2-739b6a732898" />


### La API que gestione el recurso también debe ser accesible en una dirección bien versionada.

La dirección del recurso implementado en la API es `/api/v1/students`, lo que indica tanto la naturaleza del recurso (students) como el enfoque en mantener la API organizada y escalable mediante versionado. El componente /v1 especifica la primera versión estable de la API.
El estudiante era bien definido desde el principio, así que no necesitamos otra version.

### Documentación Swagger detalles

Se ha integrado Swagger para cumplir con los requisitos avanzados del proyecto. La interfaz de Swagger puede visualizarse accediendo a la siguiente URI: `/docs/student-service`.

En el frontend, la llamada se encuentra implementada en el archivo src/pages/Swagger.tsx, y la funcionalidad también es accesible a través de un botón agregado en la interfaz de usuario, donde los usuarios pueden verla de forma interactiva.

<img width="675" alt="Captura de pantalla 2025-01-06 a las 23 00 21" src="https://github.com/user-attachments/assets/7530c6c3-fd74-49d2-bbb1-c7a2b9a730b4" />


### Uso de MongoDB u otra base de datos no SQL.

Añadimos las dependencias necesarias en el archivo pom.xml:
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

### Validación de datos antes de almacenarlos en la base de datos.

Para asegurar la validez y coherencia de la información recibida, hemos utilizado los paquetes de Jakarta Validation directamente en el DTO (Data Transfer Object) que se usa para crear y actualizar la información de un estudiante. De esta manera, antes de realizar cualquier operación en la base de datos, las solicitudes son validadas para cumplir con los requisitos establecidos en las reglas de negocio.

En esta parte del código, cada campo está anotado con restricciones de validación, lo que garantiza que los datos sean correctos antes de ser procesados:

```java
package us.cloud.teachme.studentservice.web.request;

import io.swagger.v3.oas.annotations.media.Schema;
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Pattern;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import us.cloud.teachme.studentservice.domain.model.valueObject.SubscriptionPlan;

@Data
@AllArgsConstructor
@NoArgsConstructor
public class UpdateStudentRequestDto {

    @NotBlank(message = "Phone number is required")
    @Pattern(regexp = "^\\+?[0-9]{7,15}$", message = "Invalid phone number format")
    @Schema(description = "Contact phone number of the user", example = "+1234567890")
    private String phoneNumber;

    @Schema(description = "Subscription plan for the student", example = "BASIC")
    private SubscriptionPlan plan;

    @NotBlank(message = "Name is required")
    @Schema(description = "Name of the Student", example = "Esdrick")
    private String name;

    @NotBlank(message = "Surname is required")
    @Schema(description = "Surname of the Student", example = "Rebolledo")
    private String surname;

    @Schema(description = "Country of the Student", example = "Germany")
    private String country;

    @NotBlank(message = "Language is required")
    @Schema(description = "Language of the Student", example = "Germany")
    private String language;

    @NotBlank
    @Schema(description = "Profile description of the Student", example = "Ambitious CS student @US")
    private String bio;
}
```

Hemos integrado Jakarta Validation para asegurar que los datos recibidos en el cuerpo de una solicitud de actualización y creación de un estudiante sean válidos antes de almacenarlos o procesarlos, con esta configuración si un usuario intenta enviar datos que no cumplen con las reglas (por ejemplo, un número de teléfono incorrecto o un nombre vacío), el sistema rechazará la solicitud antes de que los datos sean procesados o almacenados en la base de datos.

### Se debe utilizar gestión del código fuente y mecanismos de integración continua:

Para la gestión del código, hemos utilizado repositorios de GitHub disponible [aquí](https://github.com/TeachMe-CloudUS). Durante el desarrollo del proyecto, seguimos una estructura de ramas basada en la metodología GitFlow.

Además, implementamos GitHub Actions para la integración continua. Esta configuración se encuentra en la carpeta .github/workflows, donde se dispone del archivo ci.yml para orquestar el flujo de integración.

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

### Pruebas de componente para el código del backend.
En nuestro proyecto, implementamos pruebas unitarias utilizando JUnit para garantizar el correcto funcionamiento de la lógica de negocio.
Ejemplo de implementación en el modelo de Student

```java
@Test
void shouldAddCourseToEnrolledCourses_whenNotAlreadyEnrolled() {
    // Act
    student.enrollInCourse("course101");

    // Assert
    assertTrue(student.getEnrolledCourses().contains("course101"),
            "Course should be added to enrolled courses");
}
```
En este test validamos que un estudiante pueda inscribirse correctamente a un curso no previamente inscrito, verificando que el curso se agregue a su lista de cursos inscritos.

Además, incluimos pruebas para escenarios negativos, como el intento de inscribirse a un curso ya registrado:

```java
@Test
void shouldThrowException_whenAlreadyEnrolledInCourse() {
    // Arrange
    student.enrollInCourse("course101");

    // Act & Assert
    AlreadyEnrolledInCourseException exception = assertThrows(
            AlreadyEnrolledInCourseException.class,
            () -> student.enrollInCourse("course101"),
            "Should throw exception if already enrolled in course"
    );
    assertEquals("Already enrolled in course: course101", exception.getMessage());
```

En este test verificamos que al intentar inscribirse a un curso ya inscrito, se lance una excepción específica con el mensaje esperado.

Estas pruebas cubren tanto los escenarios exitosos como los fallidos, validando que la lógica de la clase Student cumpla con los requisitos definidos.

Se encuentra todas las pruebas unitarias en la carpeta de `test/us/cloud/teachme/studentservice`.

### Pruebas de integración con la base de datos

Hemos escrito una prueba de integración qué se encuentra en ese archive `test/us/cloud/teachme/studentservice/web/controller/StudentControllerIntegrationTest`.
En esa prueba validamos la funcionalidad de la applicacion usando una base de datos Mongo embedded (Flapdoodle).

### Cachés para optimizar el acceso a datos usando Redis

Implementamos caché usando Redis para optimizar el acceso a datos frecuentemente consultados. Configuramos las dependencias y las propiedades necesarias, y habilitamos el manejo de caché en servicios clave mediante las anotaciones @Cacheable y @CacheEvict. Esto nos permitio reducir la carga sobre la base de datos y mejorar el rendimiento general de la aplicación.


Agregamos las dependencias de Spring Data Redis en el archivo pom.xml  para que la aplicación se conecte a Redis y utilice sus funcionalidades
```xml
<dependency>
	<groupId>org.springframework.data</groupId>
	<artifactId>spring-data-redis</artifactId>
</dependency>
```

Luego agregamos la configuración en el archivo application.properties.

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

Integramos Azure Blob Storage añadiendo la dependencia en el archivo pom.xml. Esto permite interactuar con el almacenamiento en Blob de Azure en nuestra aplicación.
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

Hemos creado el microsericio de notificationes para consumir eventos del sistema y mandar notificaciones al cliente usando canales diferentes.
El microservicio usa Kafka para consumir eventos del sistema. Para mandar notificaciones al cliente ese microservicio usa Websockets para enviar notificaiones en tiempo real al cliente y hemos implementado una función Azure que es activada por nuestro microservicio. Esta función Azure se activa mediante una llamada HTTP POST y es responsable de enviar correos electrónicos al usuario. Esta Azure Function se puede encontrar (aquí)[https://github.com/TeachMe-CloudUS/teachme-mail-azure-function].

### Kafka para comunicación asíncrona

Para facilitar la comunicación asíncrona en nuestra aplicación, hemos implementado Apache Kafka como sistema de mensajería. Esto permite que los diferentes microservicios puedan intercambiar eventos de forma independiente sin tener que esperar respuestas inmediatas. La implementación se realiza en varias fases, y a continuación describimos como lo hemos hecho.

#### 1. Incorporación de Dependencias de Kafka en el Proyecto

Hemos creado un repositorio como Maven Package con la configuración de Kafka y todas las dependencias necesarias para utilizar Kafka dentro de nuestra aplicación. Añadimos la dependencia al archivo pom.xml de nuestro proyecto.

```xml
<dependency>
	<groupId>us.cloud.teachme</groupId>
	<artifactId>kafka-config</artifactId>
	<version>0.0.2-SNAPSHOT</version>
</dependency>
```

Esta dependencia incluye la configuración básica de Kafka, asegurando que la comunicación asíncrona pueda configurarse de forma sencilla.

#### 2. Configuración de Kafka en application.properties

A continuación, realizamos la configuración básica de Kafka en el archivo application.properties para conectar nuestro servicio con el broker de Kafka:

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

### Demo

https://github.com/user-attachments/assets/1824c1da-4601-4e59-97c0-6162cdaa1913


