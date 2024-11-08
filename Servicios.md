## Google API

Se usa la API de Google para realizar el proceso de inicio de sesión. La API de autenticación de Google permite a los usuarios acceder de manera segura a la aplicación utilizando sus credenciales de cuenta de Google.

### URI del Servicio
- **URI de obtención de token**: `https://accounts.google.com/o/oauth2/token`
- **URI de información del usuario**: `https://www.googleapis.com/oauth2/v3/userinfo`
- **URI de autenticación**: `https://accounts.google.com/o/oauth2/auth`

### Verbo HTTP a Utilizar
- **GET**: Utilizado para redirigir al usuario a la página de autorización de Google.
- **POST**: Utilizado para intercambiar el código de autorización por un token de acceso.

### Entradas y Salidas
#### 1. Redirección a la página de autorización de Google
- **Entradas**:
  - `response_type`: Tipo de respuesta, por ejemplo, `code`.
  - `client_id`: Identificador de la aplicación registrada.
  - `redirect_uri`: URL a la que se redirige al usuario después de la autorización.
  - `scope`: Permisos solicitados, como `https://www.googleapis.com/auth/userinfo.email` y `https://www.googleapis.com/auth/userinfo.profile`.
  - `access_type`: Tipo de acceso, por ejemplo, `offline` para acceso de largo plazo.
  - `prompt`: Solicitud de consentimiento, por ejemplo, `consent`.
- **Salida**:
  - Redirección a la `redirect_uri` con un parámetro `code` de autorización.

#### 2. Solicitud de token de acceso
- **Entradas**:
  - `code`: Código de autorización obtenido previamente.
  - `client_id`: Identificador de la aplicación.
  - `client_secret`: Secreto asociado al `client_id`.
  - `redirect_uri`: Mismo URI utilizado en la autorización inicial.
  - `grant_type`: Generalmente `authorization_code`.
- **Salida**:
  - JSON con:
    - `access_token`: Token de acceso.
    - `id_token`: Token JWT con información del usuario.
    - `expires_in`: Tiempo de expiración del token en segundos.
    - `token_type`: Tipo de token, por ejemplo, `Bearer`.

#### 3. Solicitud de información del usuario
- **Entradas**:
  - `access_token`: Token de acceso válido en la cabecera de autorización (`Authorization: Bearer {access_token}`).
- **Salida**:
  - JSON con datos del perfil, incluyendo:
    - `email`: Correo electrónico del usuario.
    - `given_name`: Nombre del usuario.
    - `family_name`: Apellido del usuario.
    - `picture`: URL de la imagen de perfil.

### Códigos de Respuesta
- **200 OK**: Solicitud exitosa.
- **400 Bad Request**: Error en los parámetros de la solicitud.
- **401 Unauthorized**: Fallo en la autenticación debido a credenciales inválidas.
- **403 Forbidden**: El cliente no tiene permiso para acceder al recurso solicitado.
- **500 Internal Server Error**: Error del servidor en el proceso de autenticación.