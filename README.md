# Hephaestus

Servidor que genera flujos de integración y despliegue continuos (CI/CD) para GitHub Actions a partir de las opciones que el usuario escoge en un formulario.

| | |
|---|---|
| Trabajo de grado | Implementación de una herramienta para automatizar el pipeline de CI/CD en empresas PYME |
| Autor | Juan Felipe Jaramillo Losada |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [C21-Hephaestus](https://github.com/cardel-trabajos-de-grado/C21-Hephaestus) (servidor), [C21-Hephaestus_client](https://github.com/cardel-trabajos-de-grado/C21-Hephaestus_client) (interfaz web) |
| Repositorio original | [JuanFelipeJaramillo20/Hephaestus](https://github.com/JuanFelipeJaramillo20/Hephaestus) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C21-hephaestus-web/ |

## De qué trata

Las pequeñas y medianas empresas (PYME) que mantienen aplicaciones monolíticas adoptan poco la integración y el despliegue continuos. El documento del trabajo señala tres causas: falta de personal especializado, pruebas sin una configuración unificada y despliegue complejo en la nube.

El objetivo fue desarrollar una herramienta que automatizara ese proceso y mejorara la eficiencia y la calidad del desarrollo. El autor revisó informes y foros de desarrolladores para identificar las dificultades, escogió las herramientas y organizó el trabajo con Kanban. El alcance se limita a aplicaciones Java con Spring Boot y arquitectura modelo-vista-controlador.

En Hephaestus el usuario indica la herramienta de construcción, las ramas, los eventos y la nube de destino. El servidor devuelve el archivo YAML de GitHub Actions junto con una explicación de cada sección.

## Cómo funciona

`YAMLGeneratorService` llena la plantilla FreeMarker `workflow-template.yaml.ftl` con los datos de la petición. El flujo resultante tiene dos trabajos: `build-and-test`, que construye el proyecto y corre las pruebas, y `deploy`, que depende del primero.

| Nube | Tipos de despliegue |
|---|---|
| AWS | Función Lambda, recurso web, contenedor en ECS, SDK |
| Azure | Function, App Service, contenedor en AKS, SDK |
| Google Cloud | Cloud Function, App Engine, contenedor en GKE, SDK |

Con el YAML listo, el servicio le pide al modelo `gpt-4o-mini` de OpenAI una documentación paso a paso, en español o en inglés. Si la petición trae un token de sesión, el archivo se guarda además en un bucket de Amazon S3 y queda en el historial del usuario.

| Método y ruta | Qué hace |
|---|---|
| `POST /api/yaml` | Genera el flujo. Devuelve el YAML en Base64 y su documentación |
| `GET /api/yaml/history` | Lista los archivos del usuario. Pide token |
| `POST /api/users/signup` | Registra un usuario |
| `POST /api/users/login` | Valida las credenciales y devuelve un token JWT |
| `POST /api/users`, `GET /api/users/{email}` | Crea y consulta usuarios |
| `POST /api/support` | Envía un mensaje de soporte por correo |
| `POST /api/newsletter/subscribe` | Suscribe un correo al boletín |

## Tecnologías

Java 21 y Spring Boot 3.4.0, con Spring Security, JPA y PostgreSQL. Los tokens se manejan con JJWT 0.12.6, las plantillas con FreeMarker 2.3.33, el almacenamiento con el SDK de AWS para S3 y el correo con Resend.

## Estructura del repositorio

```
src/main/java/com/jjar/hephaestus/
  Controllers/     rutas de la API
  Service/         generación del YAML, S3, usuarios, boletín
  Entity/          usuario, archivo generado, suscriptor
  Repository/      acceso a datos con JPA
  Configuration/   seguridad, CORS, filtro JWT, correo
  Dto/ Email/ Enums/ Utils/
src/main/resources/templates/
  workflow-template.yaml.ftl   plantilla que usa el servicio
  deploy/                      plantillas de despliegue por nube
```

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Instalar Java 21 y crear una base de datos PostgreSQL.
2. Crear `src/main/resources/application.properties`, que el repositorio no incluye, con la conexión a la base (`spring.datasource.*`) y estas propiedades:

   ```properties
   jwt.secret-key-base64=
   openai.api.key=
   resend.api.key=
   support.email=
   aws.s3.access-key=
   aws.s3.secret-key=
   aws.s3.region=
   aws.s3.bucket-name=
   ```
3. Ejecutar `./mvnw spring-boot:run`.

El cliente espera el servidor en `http://localhost:8080`, y la configuración de CORS solo admite el origen `http://localhost:5173`.

## Resultados

Las cifras son del documento del trabajo, en su versión de junio de 2025 (capítulos 4 y 5). En la prueba de usabilidad, diez desarrolladores de cinco PYME configuraron un flujo:

- el 80 % terminó la configuración básica en menos de 30 minutos, y los otros dos tardaron cerca de 50;
- el 70 % encontró la documentación suficientemente clara;
- el 90 % calificó la herramienta como útil o muy útil.

La compilación y las pruebas unitarias tardaron en promedio de 2 a 4 minutos. Con análisis estático, el tiempo subió a entre 5 y 7.

El autor midió además cinco ejecuciones en un despliegue real en AWS. Cuatro terminaron bien y una falló por credenciales mal configuradas. El promedio fue de unos 6,2 minutos.

## Limitaciones

- El documento describe un flujo con análisis estático en SonarQube y un despliegue en instancias EC2. La plantilla de este repositorio no incluye ninguno de los dos.
- La herramienta cubre solo proyectos Java con Maven o Gradle. El documento deja para trabajos futuros otros lenguajes y las pruebas de seguridad.
- Las credenciales de nube, los nombres de los servicios y las rutas de los paquetes salen en el YAML como valores de ejemplo que el usuario debe reemplazar.
- El despliegue de tipo SDK, en las tres nubes, y el recurso web de AWS solo escriben un mensaje en la consola.
- El flujo depende de acciones publicadas en la organización `CI-CD-assistant`, que no están en este repositorio.
- Las plantillas de `deploy/` no se usan: la plantilla principal trae sus propios pasos de despliegue.
- La única prueba automatizada comprueba que el contexto de Spring cargue.

## Licencia

El repositorio no declara licencia.
