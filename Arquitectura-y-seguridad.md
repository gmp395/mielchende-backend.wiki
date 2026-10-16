# Arquitectura y seguridad

## El recorrido de una petición

La mejor forma de entender la arquitectura es seguir una petición de principio a fin. Tomamos como ejemplo una clienta que envía una solicitud de pedido: `POST /api/orders`.

```
Petición HTTP
   │
   ▼
SecurityFilterChain   ¿Trae un token válido? ¿Tiene el rol necesario?
   │
   ▼
OrderController       Recibe el JSON y lo convierte en un DTO validado
   │
   ▼
OrderService          Aplica las reglas de negocio
   │
   ▼
OrderRepository       Guarda en MySQL a través de JPA
   │
   ▼
OrderMapper           Convierte la entidad guardada en un DTO de respuesta
   │
   ▼
Respuesta JSON (201 Created)
```

### 1. Seguridad: el primer filtro

Antes de llegar a ningún controlador, la petición atraviesa la **`SecurityFilterChain`**. Para comprobar quién hace la petición, el filtro busca la cabecera `Authorization: Bearer <token>`, verifica la firma del token y su caducidad, y extrae el usuario y sus roles. Después comprueba las reglas de acceso: `/api/orders/**` exige `ROLE_USER`. Si falta el token, la respuesta es **401**; si el rol no es el adecuado, **403**. En ambos casos, la petición nunca llega al código de negocio.

### 2. Controller: la puerta de entrada

El **controller** solo traduce entre HTTP y Java. Recibe el cuerpo de la petición en un **DTO** (*Data Transfer Object*): un `record` inmutable que define exactamente qué datos se aceptan. Con `@Valid`, Spring comprueba las anotaciones del DTO (`@NotEmpty`, `@Min(1)`, `@Size`...) antes de ejecutar el método. Si algo no cumple, responde **400** sin llegar al servicio.

El controller no contiene lógica de negocio: delega en el servicio y devuelve la respuesta con el código HTTP adecuado.

### 3. Service: las reglas de negocio

El **servicio** es donde vive la lógica. Para crear una solicitud:

1. Obtiene la usuaria a partir del email que viene **en el token**, nunca de un id enviado por el cliente. Así nadie puede crear solicitudes en nombre de otra persona.
2. Crea la solicitud en estado `RECEIVED`.
3. Para cada línea, comprueba que el producto existe (si no, **404**) y que está **disponible** (si no, **409**).

La comprobación de disponibilidad es una **lista blanca**: solo se admite `AVAILABLE`. Cualquier otro estado, incluido uno que se añada en el futuro, se rechaza por defecto.

El método está anotado con **`@Transactional`**: si una línea falla, no se guarda nada. La solicitud se crea entera o no se crea.

Los controladores dependen de la **interfaz** `OrderService`, no de la implementación `OrderServiceImpl`. Esto permite sustituir la implementación sin tocar los controladores y facilita los tests con *mocks*.

### 4. Repository: el acceso a datos

Los **repositorios** extienden `JpaRepository`, que ya aporta las operaciones básicas (`save`, `findById`, `delete`...). Las consultas propias se escriben como **query methods**: Spring genera el SQL a partir del nombre del método.

```java
List<OrderEntity> findByUserEmailOrderByCreatedAtDesc(String email);
```

### 5. Mapper: nunca se exponen las entidades

Las **entidades** representan las tablas y pueden contener datos que no deben salir de la API, como la contraseña cifrada de un usuario. Por eso, antes de responder, un **mapper** convierte cada entidad en un DTO de respuesta con solo los campos necesarios.

## Organización por funcionalidad

El código se agrupa **por funcionalidad** (`article/`, `order/`, `product/`...) y no por tipo de clase. Todo lo relacionado con las solicitudes está en `order/`: entidad, repositorio, servicio, controladores, DTOs, mapper y excepciones. Para entender o cambiar una funcionalidad, basta con abrir una carpeta.

## Manejo de errores

Cada funcionalidad define sus propias **excepciones de negocio**, por ejemplo `ProductUnavailableException` o `InvalidStatusTransitionException`. El servicio las lanza y el **`GlobalExceptionHandler`** (`@RestControllerAdvice`) las captura y las traduce al código HTTP adecuado.

| Situación | Código |
|---|---|
| Datos no válidos o JSON mal formado | 400 |
| Sin token o token no válido | 401 |
| Rol insuficiente | 403 |
| Recurso no encontrado | 404 |
| Conflicto de negocio: producto no disponible, cambio de estado no permitido, borrar un producto con solicitudes | 409 |
| Error no previsto | 500, sin mostrar detalles internos |

Todas las respuestas de error tienen el mismo formato, así el frontend puede mostrarlas siempre igual:

```json
{ "message": "Polen (250 g) está agotado hasta la próxima cosecha" }
```

## Autenticación con JWT

### Paso 1. Login

El usuario envía su email y su contraseña **una sola vez**, con **Basic Auth**, a `POST /api/auth/login`. Spring Security los comprueba con el `CustomUserDetailsService`, que busca al usuario en la base de datos y compara la contraseña con su versión cifrada con **BCrypt**.

Si son correctos, el `TokenService` genera un **JWT** firmado con **HS512** y una clave secreta que se lee del `.env`. El token contiene:

| Claim | Contenido |
|---|---|
| `iss` | Quién lo emite: `mielchende` |
| `sub` | El email del usuario |
| `roles` | Sus roles, por ejemplo `["ROLE_USER"]` |
| `iat` / `exp` | Fecha de creación y de caducidad (1 hora) |

El token no contiene la contraseña ni ningún dato sensible: su contenido se puede leer, aunque no se puede modificar sin invalidar la firma.

### Paso 2. Resto de peticiones

El frontend guarda el token y lo envía en cada petición con la cabecera `Authorization: Bearer <token>`. El backend verifica la firma y la caducidad y lee los roles del claim `roles`. No guarda ninguna sesión: por eso la API es **sin estado** (*stateless*).

### Decisiones de seguridad

- **Sin estado (*stateless*)**: el servidor no guarda sesiones; cada petición se identifica por su token.
- **CSRF desactivado**: el ataque CSRF aprovecha las cookies de sesión del navegador. Esta API no usa cookies, sino un token que el frontend añade explícitamente.
- **CORS limitado** al origen del frontend, permitiendo solo las cabeceras `Authorization` y `Content-Type`.
- **Contraseñas con BCrypt**, a través de una fachada (`PasswordEncoderFacade`), para que el resto del código no dependa directamente de la librería.
- **Secretos fuera del código**: la clave del JWT y las credenciales de la base de datos están en el `.env`, que no se sube al repositorio.
- **El frontend no decide la seguridad**: sus guards de navegación mejoran la experiencia, pero la autorización real se aplica siempre en el backend.

---

[← Volver al inicio](Home) · [API con ejemplos →](API-con-ejemplos)