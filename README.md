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

## De qué trata

Un flujo de CI/CD en GitHub Actions se describe en un archivo YAML que hay que conocer y mantener. El trabajo se dirige a pequeñas y medianas empresas y automatiza la escritura de ese archivo. El usuario indica la herramienta de construcción, las ramas, los eventos y la nube de destino; Hephaestus devuelve el YAML junto con una explicación de cada sección.

Esta descripción se basa en el título del trabajo y en el código del repositorio.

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

## Limitaciones

- Las credenciales de nube, los nombres de los servicios y las rutas de los paquetes salen en el YAML como valores de ejemplo que el usuario debe reemplazar.
- El despliegue de tipo SDK, en las tres nubes, y el recurso web de AWS solo escriben un mensaje en la consola.
- El flujo depende de acciones publicadas en la organización `CI-CD-assistant`, que no están en este repositorio.
- Las plantillas de `deploy/` no se usan: la plantilla principal trae sus propios pasos de despliegue.
- La única prueba automatizada comprueba que el contexto de Spring cargue.

## Licencia

El repositorio no declara licencia.
