# Arquitectura Backend Fazi

Fazi contara con una arquitectura por micro servicios desplegados en un contenedor de docker con persistencia en mongo db NoSql.

### 1. Accounts-service.

Accounts-service se encargara del manejo de cuenta, registro e inicio de sesion, control del dispositivo de inicio de sesion, verificacion de correo electronico, identidad y estado de cuenta.

Responsabilidades:

* Registro de usuarios
* Inicio de sesion
* Actualizacion de informacion basica
* Verificacion de correo
* Recuperacion de contraseña
* Manejo de estado de cuenta
* Soft delete
* Manejo de MFA habilitado o no

```
{
  "account_id": "ACC001",
  "email": "usuario@email.com",
  "password": "hashed_password",
  "name": "Felipe",
  "last_name": "Mendoza",
  "phone_number": "+573001112233",
  "account_status": "pending_verification",
  "is_email_verified": false,
  "is_phone_verified": false,
  "accepted_terms": true,
  "account_roles": [
    "customer"
  ],
  "primary_device_id": "DEV001",
  "mfa_enabled": false,
  "mfa_channel": "email",
  "deleted_at": null,
  "created_at": "2026-04-20T10:00:00Z",
  "updated_at": "2026-04-20T10:00:00Z"
}
```

```
POST   /accounts/register
POST   /accounts/login
GET    /accounts/{accountId}
PUT    /accounts/{accountId}
PATCH  /accounts/{accountId}/status
PATCH  /accounts/{accountId}/mfa
POST   /accounts/verify-email
POST   /accounts/forgot-password
POST   /accounts/reset-password
GET    /accounts/email/{email}
DELETE /accounts/{accountId}
```

### 2. Profiles-service.

Profiles-service permitira el manejo de perfiles de usuarios registrados como taskers. Una misma cuenta podra tener multiples perfiles dependiendo del oficio o servicio que ofrezca.

Responsabilidades:

* Crear perfiles tasker
* Editar perfiles tasker
* Manejar skills
* Manejar tarifa por hora
* Manejar descripcion
* Manejar ciudad
* Manejar disponibilidad
* Manejar años de experiencia
* Manejar estado de verificacion
* Manejar rating promedio y servicios completados

```
{
  "profile_id": "PRF001",
  "account_id": "ACC001",
  "service_type_id": "SRV001",
  "skills": [
    "Limpieza profunda",
    "Cocina",
    "Lavado de baños"
  ],
  "hourly_rate": 30000,
  "description": "Tengo 3 años de experiencia en limpieza residencial",
  "years_of_experience": 3,
  "city": "Bogotá",
  "is_available": true,
  "verification_status": "pending",
  "rating_average": 0,
  "completed_services": 0,
  "created_at": "2026-04-20T10:00:00Z",
  "updated_at": "2026-04-20T10:00:00Z"
}
```

```
POST   /profiles
GET    /profiles/{profileId}
PUT    /profiles/{profileId}
DELETE /profiles/{profileId}

GET    /profiles/search
GET    /profiles/service-type/{serviceTypeId}

PATCH  /profiles/{profileId}/availability
PATCH  /profiles/{profileId}/hourly-rate
PATCH  /profiles/{profileId}/verification-status

GET    /service-types
GET    /service-types/{serviceTypeId}
POST   /service-types
PUT    /service-types/{serviceTypeId}
DELETE /service-types/{serviceTypeId}
```

Coleccion service_types

```
{
  "service_type_id": "SRV001",
  "name": "Limpieza",
  "category": "Hogar",
  "is_active": true,
  "created_at": "2026-04-20T10:00:00Z",
  "updated_at": "2026-04-20T10:00:00Z"
}
```

### 3. Authorization-service.

Authorization-service orquestara el manejo de JWT tokens, expedicion, refresco e invalidacion de tokens, roles y permisos de usuario.

Responsabilidades:

* Generacion de access token
* Generacion de refresh token
* Refresh de sesion
* Logout
* Invalidacion de tokens
* Manejo de roles
* Manejo de permisos
* Validacion de autorizacion por endpoint

```
Coleccion de roles

{
  "role_id": "ROLE001",
  "name": "customer",
  "permissions": [
    "view_own_account",
    "edit_own_account",
    "create_profile",
    "view_own_profiles"
  ]
}

{
  "role_id": "ROLE002",
  "name": "admin",
  "permissions": [
    "manage_accounts",
    "manage_profiles",
    "manage_roles",
    "manage_service_types"
  ]
}
```

```
Coleccion de refresh tokens

{
  "token_id": "RT001",
  "account_id": "ACC001",
  "refresh_token": "encrypted_refresh_token",
  "device_id": "DEV001",
  "is_revoked": false,
  "expires_at": "2026-04-27T10:00:00Z",
  "created_at": "2026-04-20T10:00:00Z"
}

Coleccion de revoked tokens

{
  "revoked_token_id": "RVK001",
  "account_id": "ACC001",
  "jwt_id": "JWT001",
  "reason": "logout",
  "expires_at": "2026-04-20T10:15:00Z",
  "created_at": "2026-04-20T10:00:00Z"
}

Payload del JWT

{
  "sub": "ACC001",
  "email": "usuario@email.com",
  "roles": [
    "customer"
  ],
  "device_id": "DEV001",
  "jti": "JWT001"
}
```

```
POST   /authorization/token
POST   /authorization/refresh
POST   /authorization/logout
POST   /authorization/validate
POST   /authorization/revoke

GET    /authorization/roles
GET    /authorization/roles/{roleId}
POST   /authorization/roles
PUT    /authorization/roles/{roleId}
DELETE /authorization/roles/{roleId}

GET    /authorization/permissions
```

### 4. Authentication-service

Authentication-service manejara el doble factor de autenticacion para usuarios registrados, OTP para verificacion y recuperacion de contraseña.

Responsabilidades:

* Generar OTP
* Validar OTP
* Enviar OTP por email
* Enviar OTP por SMS
* Manejar MFA opcional
* Limitar intentos
* Invalidar OTP anteriores
* Recuperacion de contraseña
* Verificacion de correo
* Verificacion de telefono

```
{
  "otp_id": "OTP001",
  "account_id": "ACC001",
  "code": "123456",
  "channel": "email",
  "target": "usuario@email.com",
  "attempts": 0,
  "max_attempts": 3,
  "is_used": false,
  "expires_at": "2026-04-20T10:05:00Z",
  "created_at": "2026-04-20T10:00:00Z"
}
```

```
POST   /authentication/send-otp
POST   /authentication/validate-otp
POST   /authentication/resend-otp
POST   /authentication/send-mfa
POST   /authentication/validate-mfa
```

