// Sección 1: usuarios, perfil de salud, permisos, 2FA, dispositivos y soporte
Enum rol_usuario {
  ADMIN_GENERAL
  OPERADOR
  ADMIN_COMUNIDAD
  USUARIO
}

Table usuario {
  id_usuario uuid [pk]
  nombre varchar
  email varchar [unique, note: 'Identificador único; si ya existe se vincula la cuenta']
  telefono varchar
  fecha_nacimiento date
  rol rol_usuario
  activo boolean
  // Sin contrasena_hash: la V7 solo menciona correo + 2FA
}

Table perfil_salud {
  id_perfil uuid [pk]
  id_usuario uuid [unique]
  sexo varchar
  tipo_sangre varchar
  tiene_hipertension boolean
  tiene_diabetes boolean
  discapacidad_motora boolean
  domicilio varchar
  notas_medicas text
}

Table permisos_usuario {
  id_usuario uuid [pk]
  microfono boolean
  camara boolean
  llamadas boolean
  notificaciones boolean
  gps boolean [note: 'En una emergencia la ubicación se envía aunque esté en falso']
  modo_escucha_voz boolean
  palabra_clave varchar [default: 'Ayudame']
  dias_inactividad int [default: 3, note: 'Configurable por el usuario']
}

Table codigo_2fa {
  id_codigo uuid [pk]
  id_usuario uuid
  codigo varchar
  fecha_expiracion timestamp
  usado boolean
}

Table dispositivo {
  id_dispositivo uuid [pk]
  id_usuario uuid
  token_fcm varchar
  fecha_registro timestamp
}

Table solicitud_soporte {
  id_solicitud uuid [pk]
  id_usuario uuid
  id_operador uuid [note: 'Solo si lo atiende un operador humano']
  mensaje text
  resuelta_por_chatbot boolean
  fecha_creacion timestamp
  fecha_cierre timestamp
}

Ref: perfil_salud.id_usuario - usuario.id_usuario
Ref: permisos_usuario.id_usuario - usuario.id_usuario
Ref: codigo_2fa.id_usuario > usuario.id_usuario
Ref: dispositivo.id_usuario > usuario.id_usuario
Ref: solicitud_soporte.id_usuario > usuario.id_usuario
Ref: solicitud_soporte.id_operador > usuario.id_usuario