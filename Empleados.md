`GET http://localhost:8000/employees/raw`


### Ver roles y departamentos disponibles
```bash
GET http://localhost:8000/employees/roles
GET http://localhost:8000/employees/departamentos
```

#### Crear un nuevo empleado
```POST http://localhost:8000/employees/
Content-Type: application/json

{
    "nom_emp": "Dr. Ana",
    "apellido_emp": "Pérez",
    "cedula": "1234567890",
    "email_emp": "ana.perez@hospital.com",
    "tel_emp": "300-123-4567",
    "fecha_nacimiento": "1985-03-15",
    "especialidad_medica": "Cardiología Preventiva",
    "numero_licencia": "MED-CARD-2024-001",
    "universidad_titulo": "Universidad de los Andes",
    "ano_graduacion": 2010,
    "turno_preferido": "MAÑANA",
    "id_dept": 1,
    "id_rol": 2
}
```


### Buscar el empleado recién creado
```
GET http://localhost:8000/employees/cedula/1234567890
```

### Listar todos los empleados
```
GET http://localhost:8000/employees/
```

### Actualizar información del empleado
```
PUT http://localhost:8000/employees/1
Content-Type: application/json

{
    "tel_emp": "300-999-8888",
    "especialidad_medica": "Cardiología Intervencionista"
}
```


### Buscar empleados por especialidad
```
GET http://localhost:8000/employees/especialidad/Cardiología
```

### "Eliminar" empleado (marcar como inactivo)
```
DELETE http://localhost:8000/employees/1
```

Método | Endpoint | Descripción
-- | -- | --
GET | /employees/ | Listar empleados con filtros
GET | /employees/{id} | Obtener empleado específico
GET | /employees/cedula/{cedula} | Buscar por cédula
GET | /employees/count | Contar empleados
POST | /employees/ | Crear nuevo empleado
PUT | /employees/{id} | Actualizar empleado
DELETE | /employees/{id} | Marcar como inactivo
GET | /employees/roles | Ver roles disponibles
GET | /employees/departamentos | Ver departamentos

