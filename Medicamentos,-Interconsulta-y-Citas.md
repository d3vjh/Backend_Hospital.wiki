<html>
<body>
<!--StartFragment--><html><head></head><body><h1></h1>
<p>Documentación de los endpoints implementados para Citas, Interconsultas y Farmacia.</p>
<h2>🌐 URL Base</h2>
<pre><code>http://localhost:8000
</code></pre>
<h2>📖 Documentación Interactiva</h2>
<pre><code>http://localhost:8000/docs
</code></pre>
<hr>
<h2>📅 Endpoints de Citas</h2>
<h3>GET <code>/appointments/</code></h3>
<p>Listar todas las citas con filtros opcionales.</p>
<p><strong>Parámetros de consulta:</strong></p>
<ul>
<li><code>skip</code> (int): Registros a saltar (default: 0)</li>
<li><code>limit</code> (int): Límite de registros (default: 20, max: 100)</li>
<li><code>departamento_id</code> (int): Filtrar por departamento</li>
<li><code>fecha</code> (string): Filtrar por fecha específica (YYYY-MM-DD)</li>
<li><code>fecha_desde</code> (string): Fecha desde (YYYY-MM-DD)</li>
<li><code>fecha_hasta</code> (string): Fecha hasta (YYYY-MM-DD)</li>
<li><code>estado</code> (string): Filtrar por estado (PROGRAMADA, CONFIRMADA, EN_CURSO, COMPLETADA, CANCELADA, NO_ASISTIO)</li>
<li><code>paciente_id</code> (int): Filtrar por paciente</li>
<li><code>empleado_id</code> (int): Filtrar por empleado</li>
<li><code>prioridad</code> (string): Filtrar por prioridad</li>
</ul>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl "http://localhost:8000/appointments/?departamento_id=1&amp;estado=PROGRAMADA&amp;limit=5"
</code></pre>
<h3>POST <code>/appointments/</code></h3>
<p>Crear una nueva cita médica.</p>
<p><strong>Body (JSON):</strong></p>
<pre><code class="language-json">{
  "cod_pac": 1,
  "id_emp": 1,
  "id_tipo_cita": 1,
  "id_dept": 1,
  "fecha_cita": "2025-07-15",
  "hora_inicio": "10:30",
  "hora_fin": "11:15",
  "motivo_consulta": "Consulta general",
  "sintomas_principales": "Dolor de cabeza",
  "observaciones_cita": "Paciente refiere molestias",
  "prioridad": "NORMAL"
}
</code></pre>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:8000/appointments/ \
  -H "Content-Type: application/json" \
  -d '{
    "cod_pac": 1,
    "id_emp": 1,
    "id_tipo_cita": 1,
    "id_dept": 1,
    "fecha_cita": "2025-07-15",
    "hora_inicio": "10:30",
    "motivo_consulta": "Consulta general"
  }'
</code></pre>
<h3>GET <code>/appointments/today</code></h3>
<p>Obtener citas del día actual.</p>
<p><strong>Parámetros de consulta:</strong></p>
<ul>
<li><code>departamento_id</code> (int): Filtrar por departamento</li>
<li><code>empleado_id</code> (int): Filtrar por empleado</li>
<li><code>estado</code> (string): Filtrar por estado</li>
</ul>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl "http://localhost:8000/appointments/today?departamento_id=1"
</code></pre>
<h3>GET <code>/appointments/{cita_id}</code></h3>
<p>Obtener una cita específica por ID.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/appointments/10
</code></pre>
<h3>PUT <code>/appointments/{cita_id}</code></h3>
<p>Actualizar una cita existente.</p>
<p><strong>Body (JSON):</strong></p>
<pre><code class="language-json">{
  "diagnostico_preliminar": "Hipertensión arterial",
  "sintomas_principales": "Dolor de cabeza, mareos",
  "observaciones_cita": "Paciente estable",
  "estado_cita": "EN_CURSO",
  "requiere_seguimiento": true,
  "fecha_seguimiento": "2025-07-22"
}
</code></pre>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl -X PUT http://localhost:8000/appointments/10 \
  -H "Content-Type: application/json" \
  -d '{
    "diagnostico_preliminar": "Dolor precordial atípico",
    "estado_cita": "COMPLETADA"
  }'
</code></pre>
<h3>DELETE <code>/appointments/{cita_id}</code></h3>
<p>Cancelar una cita (cambiar estado a CANCELADA).</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl -X DELETE http://localhost:8000/appointments/10
</code></pre>
<h3>GET <code>/appointments/types/</code></h3>
<p>Obtener tipos de citas disponibles.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/appointments/types/
</code></pre>
<h3>GET <code>/appointments/stats/</code></h3>
<p>Obtener estadísticas de citas.</p>
<p><strong>Parámetros de consulta:</strong></p>
<ul>
<li><code>fecha_desde</code> (string): Fecha desde (YYYY-MM-DD)</li>
<li><code>fecha_hasta</code> (string): Fecha hasta (YYYY-MM-DD)</li>
<li><code>departamento_id</code> (int): Filtrar por departamento</li>
</ul>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl "http://localhost:8000/appointments/stats/?fecha_desde=2025-07-01&amp;fecha_hasta=2025-07-31"
</code></pre>
<hr>
<h2>Endpoints de Interconsultas</h2>
<h3>GET <code>/interconsultas/</code></h3>
<p>Listar interconsultas con filtros.</p>
<p><strong>Parámetros de consulta:</strong></p>
<ul>
<li><code>skip</code> (int): Registros a saltar</li>
<li><code>limit</code> (int): Límite de registros</li>
<li><code>estado</code> (string): PENDIENTE, EN_PROCESO, RESPONDIDA, CANCELADA</li>
<li><code>urgente</code> (bool): Filtrar por urgencia</li>
<li><code>empleado_id</code> (int): Filtrar por empleado solicitante</li>
<li><code>fecha_desde</code> (string): Fecha desde (YYYY-MM-DD)</li>
</ul>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl "http://localhost:8000/interconsultas/?urgente=true&amp;estado=PENDIENTE"
</code></pre>
<h3>POST <code>/interconsultas/</code></h3>
<p>Crear nueva interconsulta.</p>
<p><strong>Body (JSON):</strong></p>
<pre><code class="language-json">{
  "cod_pac": 1,
  "id_cita_origen": 10,
  "id_emp_solicitante": 1,
  "dept_destino_nombre": "Cardiología",
  "motivo_interconsulta": "Evaluación de soplo cardíaco",
  "hallazgos_relevantes": "Soplo sistólico grado II/VI",
  "pregunta_especifica": "¿Requiere ecocardiograma?",
  "urgente": false,
  "fecha_respuesta_esperada": "2025-07-20"
}
</code></pre>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:8000/interconsultas/ \
  -H "Content-Type: application/json" \
  -d '{
    "cod_pac": 1,
    "id_emp_solicitante": 1,
    "dept_destino_nombre": "Electrofisiología",
    "motivo_interconsulta": "Evaluación de arritmias cardíacas",
    "urgente": false
  }'
</code></pre>
<h3>GET <code>/interconsultas/{interconsulta_id}</code></h3>
<p>Obtener una interconsulta específica.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/interconsultas/1
</code></pre>
<h3>PUT <code>/interconsultas/{interconsulta_id}/responder</code></h3>
<p>Responder una interconsulta.</p>
<p><strong>Body (JSON):</strong></p>
<pre><code class="language-json">{
  "respuesta_interconsulta": "Paciente requiere ecocardiograma de control en 2 semanas",
  "nombre_respondente": "Dr. María González - Cardióloga"
}
</code></pre>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl -X PUT http://localhost:8000/interconsultas/1/responder \
  -H "Content-Type: application/json" \
  -d '{
    "respuesta_interconsulta": "Soplo funcional. Ecocardiograma normal.",
    "nombre_respondente": "Dr. Carlos Mendoza"
  }'
</code></pre>
<h3>GET <code>/interconsultas/stats/</code></h3>
<p>Estadísticas de interconsultas.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/interconsultas/stats/
</code></pre>
<hr>
<h2> Endpoints de Farmacia</h2>
<h3>GET <code>/farmacia/medicamentos/buscar</code></h3>
<p>Buscar medicamentos en el inventario.</p>
<p><strong>Parámetros de consulta:</strong></p>
<ul>
<li><code>nombre</code> (string): Buscar por nombre</li>
<li><code>principio_activo</code> (string): Buscar por principio activo</li>
<li><code>categoria</code> (string): Buscar por categoría</li>
<li><code>solo_disponibles</code> (bool): Solo medicamentos disponibles (default: true)</li>
<li><code>limit</code> (int): Límite de resultados (default: 50)</li>
</ul>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl "http://localhost:8000/farmacia/medicamentos/buscar?nombre=atorvastatina&amp;solo_disponibles=true"
</code></pre>
<h3>GET <code>/farmacia/solicitudes-prescripcion</code></h3>
<p>Listar solicitudes de prescripción.</p>
<p><strong>Parámetros de consulta:</strong></p>
<ul>
<li><code>skip</code> (int): Registros a saltar</li>
<li><code>limit</code> (int): Límite de registros</li>
<li><code>estado</code> (string): ENVIADA, RECIBIDA_FARMACIA, PROCESADA, DISPENSADA</li>
<li><code>urgente</code> (bool): Filtrar por urgencia</li>
<li><code>empleado_id</code> (int): Filtrar por médico prescriptor</li>
<li><code>fecha_desde</code> (string): Fecha desde</li>
</ul>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl "http://localhost:8000/farmacia/solicitudes-prescripcion?estado=ENVIADA&amp;urgente=true"
</code></pre>
<h3>POST <code>/farmacia/solicitudes-prescripcion</code></h3>
<p>Crear solicitud de prescripción a farmacia.</p>
<p><strong>Body (JSON):</strong></p>
<pre><code class="language-json">{
  "cod_pac": 1,
  "cod_hist": 1,
  "id_cita": 10,
  "id_emp_prescriptor": 1,
  "diagnostico": "Hipertensión arterial esencial",
  "observaciones_medicas": "Paciente con presión arterial elevada",
  "urgente": false,
  "medicamentos": [
    {
      "nombre_medicamento": "Losartán",
      "principio_activo": "Losartán potásico",
      "concentracion": "50mg",
      "forma_farmaceutica": "Tableta",
      "dosis": "1 tableta",
      "frecuencia": "Cada 24 horas",
      "duracion_dias": 30,
      "cantidad_solicitada": 30,
      "instrucciones_especiales": "Tomar en ayunas",
      "via_administracion": "Oral"
    }
  ]
}
</code></pre>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl -X POST http://localhost:8000/farmacia/solicitudes-prescripcion \
  -H "Content-Type: application/json" \
  -d '{
    "cod_pac": 1,
    "cod_hist": 1,
    "id_emp_prescriptor": 1,
    "diagnostico": "Cefalea tensional",
    "medicamentos": [
      {
        "nombre_medicamento": "Ibuprofeno",
        "dosis": "400mg",
        "frecuencia": "Cada 8 horas",
        "duracion_dias": 5,
        "cantidad_solicitada": 15
      }
    ]
  }'
</code></pre>
<h3>GET <code>/farmacia/solicitudes-prescripcion/{solicitud_id}</code></h3>
<p>Obtener una solicitud específica.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/farmacia/solicitudes-prescripcion/1
</code></pre>
<h3>PUT <code>/farmacia/solicitudes-prescripcion/{solicitud_id}/estado</code></h3>
<p>Actualizar estado de solicitud.</p>
<p><strong>Body (JSON):</strong></p>
<pre><code class="language-json">{
  "estado": "PROCESADA",
  "observaciones_farmacia": "Medicamentos preparados para dispensación"
}
</code></pre>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl -X PUT http://localhost:8000/farmacia/solicitudes-prescripcion/1/estado \
  -H "Content-Type: application/json" \
  -d '{
    "estado": "DISPENSADA",
    "observaciones_farmacia": "Medicamentos entregados al paciente"
  }'
</code></pre>
<h3>GET <code>/farmacia/categorias</code></h3>
<p>Obtener categorías de medicamentos.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/farmacia/categorias
</code></pre>
<h3>GET <code>/farmacia/laboratorios</code></h3>
<p>Obtener laboratorios farmacéuticos.</p>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl http://localhost:8000/farmacia/laboratorios
</code></pre>
<h3>GET <code>/farmacia/stats/</code></h3>
<p>Estadísticas de farmacia.</p>
<p><strong>Parámetros de consulta:</strong></p>
<ul>
<li><code>fecha_desde</code> (string): Fecha desde</li>
<li><code>fecha_hasta</code> (string): Fecha hasta</li>
</ul>
<p><strong>Ejemplo:</strong></p>
<pre><code class="language-bash">curl "http://localhost:8000/farmacia/stats/?fecha_desde=2025-07-01"
</code></pre>
<hr>
<h2>🔗 Casos de Uso Completos</h2>
<h3>Flujo Completo de Atención Médica</h3>
<h4>1. Crear Cita</h4>
<pre><code class="language-bash">curl -X POST http://localhost:8000/appointments/ \
  -H "Content-Type: application/json" \
  -d '{
    "cod_pac": 1,
    "id_emp": 1,
    "id_tipo_cita": 1,
    "id_dept": 1,
    "fecha_cita": "2025-07-15",
    "hora_inicio": "10:30",
    "motivo_consulta": "Dolor de pecho"
  }'
</code></pre>
<h4>2. Actualizar Cita con Diagnóstico</h4>
<pre><code class="language-bash">curl -X PUT http://localhost:8000/appointments/10 \
  -H "Content-Type: application/json" \
  -d '{
    "diagnostico_preliminar": "Dolor precordial atípico",
    "sintomas_principales": "Dolor en pecho, palpitaciones",
    "estado_cita": "EN_CURSO"
  }'
</code></pre>
<h4>3. Crear Interconsulta</h4>
<pre><code class="language-bash">curl -X POST http://localhost:8000/interconsultas/ \
  -H "Content-Type: application/json" \
  -d '{
    "cod_pac": 1,
    "id_cita_origen": 10,
    "id_emp_solicitante": 1,
    "dept_destino_nombre": "Cardiología",
    "motivo_interconsulta": "Evaluación especializada",
    "urgente": false
  }'
</code></pre>
<h4>4. Prescribir Medicamentos</h4>
<pre><code class="language-bash">curl -X POST http://localhost:8000/farmacia/solicitudes-prescripcion \
  -H "Content-Type: application/json" \
  -d '{
    "cod_pac": 1,
    "cod_hist": 1,
    "id_cita": 10,
    "id_emp_prescriptor": 1,
    "diagnostico": "Dolor precordial - manejo sintomático",
    "medicamentos": [
      {
        "nombre_medicamento": "Ibuprofeno",
        "dosis": "400mg",
        "frecuencia": "Cada 8 horas",
        "duracion_dias": 5,
        "cantidad_solicitada": 15
      }
    ]
  }'
</code></pre>
<h4>5. Completar Cita</h4>
<pre><code class="language-bash">curl -X PUT http://localhost:8000/appointments/10 \
  -H "Content-Type: application/json" \
  -d '{
    "diagnostico_final": "Dolor precordial no específico",
    "estado_cita": "COMPLETADA",
    "recomendaciones": "Control en 1 semana"
  }'
</code></pre>
<hr>
<h2>Consultas Útiles</h2>
<h3>Dashboard de Citas del Día</h3>
<pre><code class="language-bash">curl http://localhost:8000/appointments/today
</code></pre>
<h3>Interconsultas Urgentes Pendientes</h3>
<pre><code class="language-bash">curl "http://localhost:8000/interconsultas/?urgente=true&amp;estado=PENDIENTE"
</code></pre>
<h3>Solicitudes de Farmacia Sin Procesar</h3>
<pre><code class="language-bash">curl "http://localhost:8000/farmacia/solicitudes-prescripcion?estado=ENVIADA"
</code></pre>
<h3>Estadísticas del Sistema</h3>
<pre><code class="language-bash"># Estadísticas de citas
curl http://localhost:8000/appointments/stats/

# Estadísticas de interconsultas  
curl http://localhost:8000/interconsultas/stats/

# Estadísticas de farmacia
curl http://localhost:8000/farmacia/stats/
</code></pre>
<hr>


<h2> Estados Válidos</h2>
<h3>Estados de Cita:</h3>
<ul>
<li><code>PROGRAMADA</code>, <code>CONFIRMADA</code>, <code>EN_CURSO</code>, <code>COMPLETADA</code>, <code>CANCELADA</code>, <code>NO_ASISTIO</code></li>
</ul>
<h3>Estados de Interconsulta:</h3>
<ul>
<li><code>PENDIENTE</code>, <code>EN_PROCESO</code>, <code>RESPONDIDA</code>, <code>CANCELADA</code></li>
</ul>
<h3>Estados de Solicitud de Farmacia:</h3>
<ul>
<li><code>ENVIADA</code>, <code>RECIBIDA_FARMACIA</code>, <code>PROCESADA</code>, <code>DISPENSADA</code></li>
</ul>
<hr>
</html><!--EndFragment-->
</body>
</html>