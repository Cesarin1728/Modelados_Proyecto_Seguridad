[[Secuencia MODULO 4]]
@startuml Sec_Auth_2_SegundoFactor
' Secuencia Auth 2/2: verificación 2FA y emisión de JWT (pasos 13-23)
autonumber 13
skinparam responseMessageBelowArrow true
skinparam maxMessageSize 150
actor "Usuario / Operador" as User
participant "App Movil / Web" as Client
participant "API / Node.js" as Backend
database "PostgreSQL / Supabase" as DB

== 2. Verificación de Segundo Factor (2FA) ==
User -> Client: Ingresa codigo OTP de 6 digitos
Client -> Backend: POST /api/auth/verify-2fa (idUsuario, codigoOTP)
activate Backend
Backend -> DB: Consultar OTP activo del usuario
DB --> Backend: Retorna OTP y fecha de expiracion
alt Codigo Incorrecto o Expirado
  Backend --> Client: 400 Bad Request (Codigo invalido o expirado)
  Client --> User: Mostrar error y opcion de reintentar
else Codigo Valido
  Backend -> Backend: Generar JWT (Access Token y Refresh Token)
  Backend -> DB: Registrar inicio de sesion exitoso
  Backend --> Client: 200 OK (Tokens JWT y Datos del Rol)
  deactivate Backend
  Client -> Client: Almacenar Token de forma segura
  Client --> User: Redirigir a Pantalla Principal / Dashboard
end
@enduml