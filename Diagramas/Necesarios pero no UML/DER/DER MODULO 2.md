// Sección 2: comunidades, zonas seguras y salidas planeadas
Table usuario {
  id_usuario uuid [pk]
  nombre varchar
  Note: 'Viene de la Sección 1'
}

Table comunidad {
  id_comunidad uuid [pk]
  nombre_grupo varchar
  codigo_invitacion varchar [unique]
  max_integrantes int
  fecha_creacion timestamp
}

Table integrante_comunidad {
  id_comunidad uuid
  id_usuario uuid
  es_admin_grupo boolean
  visible_para_grupo boolean
  fecha_union timestamp

  indexes {
    (id_comunidad, id_usuario) [pk]
  }
}

Table zona_segura {
  id_zona uuid [pk]
  id_usuario uuid
  nombre varchar
  latitud_centro float
  longitud_centro float
  radio_metros float
  activa boolean
}

Table salida_planeada {
  id_salida uuid [pk]
  id_usuario uuid
  destino varchar
  hora_inicio timestamp
  hora_estimada_regreso timestamp
  recordatorio_enviado boolean
  llegada_confirmada boolean
}

Ref: integrante_comunidad.id_usuario > usuario.id_usuario
Ref: integrante_comunidad.id_comunidad > comunidad.id_comunidad
Ref: zona_segura.id_usuario > usuario.id_usuario
Ref: salida_planeada.id_usuario > usuario.id_usuario