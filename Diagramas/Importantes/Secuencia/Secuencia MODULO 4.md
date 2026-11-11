[[Secuencia MODULO 3]]
@startuml Sec_Auth_1_PrimerFactor
' Secuencia Auth 1/2: credenciales y envío de OTP (pasos 1-12)
autonumber
skinparam responseMessageBelowArrow true
skinparam maxMessageSize 150
actor "Usuario / Operador" as User
participant "App Movil / Web" as Client
participant "API / Node.js" as Backend
database "PostgreSQL / Supabase" as DB
participant "Servicio Email / SMS (SES)" as EmailSms

== 1. Autenticación de Primer Factor (Credenciales) ==
User -> Client: Ingresa email y contrasena
Client -> Backend: POST /api/auth/login (email, password)
activate Backend
Backend -> DB: Consultar usuario por email
DB --> Backend: Retorna datos de usuario y hash de contrasena
Backend -> Backend: Validar hash de contrasena (Bcrypt)
alt Credenciales Invalidas
  Backend --> Client: 401 Unauthorized (Credenciales incorrectas)
  Client --> User: Mostrar mensaje de error
else Credenciales Validas
  Backend -> Backend: Generar codigo OTP de 6 digitos (Expiracion 5 min)
  Backend -> DB: Guardar OTP temporal y timestamp
  Backend -> EmailSms: Enviar codigo OTP al correo o telefono
  EmailSms --> User: Recibe mensaje con codigo 2FA
  Backend --> Client: 200 OK (Requiere 2FA, token temporal)
end
deactivate Backend
@enduml