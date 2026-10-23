# API con ejemplos

Ejemplos reales de peticiones y respuestas. La lista completa de endpoints está en el [README](https://github.com/gmp395/mielchende-backend#endpoints-de-la-api).

Todas las rutas empiezan por `http://localhost:8081/api`. Los ejemplos usan `curl`, que funciona en Git Bash, y también se pueden reproducir con Postman.

## 1. Registro e inicio de sesión

### Registro

El registro exige el token del **captcha** (`captchaToken`). En la web lo pone el frontend al superar el reto de Cloudflare. Para probar con `curl` o Postman en desarrollo, con la clave secreta de prueba del `.env.example`, sirve el **token de prueba de Cloudflare**, `XXXX.DUMMY.TOKEN.XXXX`:

```bash
curl -X POST http://localhost:8081/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{ "name": "Ana", "email": "ana@mail.com", "password": "unaclave123", "captchaToken": "XXXX.DUMMY.TOKEN.XXXX" }'
```

**201 Created**. La respuesta nunca incluye la contraseña:

```json
{ "id": 2, "name": "Ana", "email": "ana@mail.com", "role": "ROLE_USER" }
```

### Login

El login usa **Basic Auth**. Con `curl`, la opción `-u` envía el email y la contraseña en la cabecera `Authorization`:

```bash
curl -X POST http://localhost:8081/api/auth/login -u ana@mail.com:unaclave123
```

**200 OK**:

```json
{ "token": "eyJhbGciOiJIUzUxMiJ9..." }
```

En el resto de ejemplos, `$TOKEN` representa ese token.

## 2. Catálogo (público)

```bash
curl http://localhost:8081/api/products/1
```

**200 OK**:

```json
{
  "id": 1,
  "name": "Miel de castaño",
  "description": "Miel oscura, de sabor intenso...",
  "format": "500 g",
  "price": 8.50,
  "imageUrl": "castano-pequeno.jpg",
  "seasonInfo": null,
  "category": "HONEY",
  "status": "AVAILABLE"
}
```

Si `price` es `null`, el producto es "a consultar".

## 3. Formulario de contacto (público)

No necesita cuenta, pero sí el token del captcha, igual que el registro:

```bash
curl -X POST http://localhost:8081/api/contact \
  -H "Content-Type: application/json" \
  -d '{ "name": "Ana", "email": "ana@mail.com", "message": "¿Tenéis miel de castaño?", "captchaToken": "XXXX.DUMMY.TOKEN.XXXX" }'
```

**201 Created, sin cuerpo**: quien escribe no necesita recibir de vuelta los datos de su mensaje.

## 4. Solicitud de pedido (`ROLE_USER`)

### Crear una solicitud

```bash
curl -X POST http://localhost:8081/api/orders \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "items": [ { "productId": 1, "quantity": 2 } ], "phone": "600000000", "comments": "Entrega por la tarde" }'
```

**201 Created**:

```json
{
  "id": 7,
  "customerName": "Ana",
  "customerEmail": "ana@mail.com",
  "phone": "600000000",
  "comments": "Entrega por la tarde",
  "status": "RECEIVED",
  "createdAt": "2026-10-16T20:15:30",
  "items": [
    { "productId": 1, "productName": "Miel de castaño", "productFormat": "500 g", "quantity": 2 }
  ]
}
```

Fíjate en que la petición no indica quién es el cliente: el backend lo obtiene del token.

### Consultar mis solicitudes

```bash
curl http://localhost:8081/api/orders -H "Authorization: Bearer $TOKEN"
```

Devuelve solo las solicitudes de la usuaria del token, de la más reciente a la más antigua.

## 5. Administración (`ROLE_ADMIN`)

### Cambiar el estado de una solicitud

Las solicitudes avanzan o retroceden **un paso**: Recibido ↔ Confirmado ↔ Enviado.

```bash
curl -X PATCH http://localhost:8081/api/admin/orders/7/status \
  -H "Authorization: Bearer $TOKEN_ADMIN" \
  -H "Content-Type: application/json" \
  -d '{ "status": "CONFIRMED" }'
```

**200 OK**, con la solicitud actualizada.

### Crear y publicar un artículo

Todo artículo nace como **borrador**:

```bash
curl -X POST http://localhost:8081/api/admin/articles \
  -H "Authorization: Bearer $TOKEN_ADMIN" \
  -H "Content-Type: application/json" \
  -d '{ "title": "Feria apícola de otoño", "summary": "Estaremos en la feria con la nueva cosecha.", "body": "Texto completo del artículo..." }'
```

**201 Created**, con `"status": "DRAFT"` y `"publishedAt": null`.

Para publicarlo:

```bash
curl -X PATCH http://localhost:8081/api/admin/articles/3/status \
  -H "Authorization: Bearer $TOKEN_ADMIN" \
  -H "Content-Type: application/json" \
  -d '{ "status": "PUBLISHED" }'
```

**200 OK**: el estado pasa a `PUBLISHED`, `publishedAt` toma la fecha actual y el artículo aparece en `GET /api/articles`. Para retirarlo, se envía `DRAFT`: deja de ser público, pero no se pierde.

### Leer los mensajes de contacto

```bash
curl http://localhost:8081/api/admin/contact-messages -H "Authorization: Bearer $TOKEN_ADMIN"
```

**200 OK**, del más reciente al más antiguo:

```json
[
  {
    "id": 4,
    "name": "Ana",
    "email": "ana@mail.com",
    "message": "¿Tenéis miel de castaño?",
    "createdAt": "2026-10-23T11:45:10"
  }
]
```

Es solo lectura: el apicultor responde desde su correo.

## 6. Errores habituales

| Situación | Código | Ejemplo de respuesta |
|---|---|---|
| Contraseña de menos de 8 caracteres | 400 | `{ "message": "password: debe tener al menos 8 caracteres" }` |
| Captcha no superado o no verificable (registro o contacto) | 400 | `{ "message": "No se ha podido verificar que no eres un robot" }` |
| Email o contraseña incorrectos en el login | 401 | Sin cuerpo |
| Una clienta accede a `/api/admin/...` | 403 | Sin cuerpo |
| La administradora intenta crear una solicitud | 403 | Sin cuerpo: crear solicitudes es solo de `ROLE_USER` |
| Producto que no existe | 404 | `{ "message": "Producto no encontrado" }` |
| Producto agotado | 409 | `{ "message": "Polen (250 g) está agotado hasta la próxima cosecha" }` |
| Producto en estado Próximamente | 409 | `{ "message": "Reina fecundada (Unidad) todavía no está disponible" }` |
| Salto de estado no permitido (Recibido → Enviado) | 409 | `{ "message": "No se puede pasar de RECEIVED a SHIPPED: solo se permite avanzar o retroceder un paso" }` |
| Borrar un producto que aparece en solicitudes | 409 | `{ "message": "No se puede completar la operación porque hay datos relacionados" }` |

---

[← Arquitectura y seguridad](Arquitectura-y-seguridad) · [Volver al inicio](Home)