## NeoCare-Health-Testing-y-Calidad-de-Software
## Autor: Raquel Martín Esbec
### 🛠 Tecnologías y Herramientas

    Backend: FastAPI, SQLAlchemy, JWT, Pydantic
    
    Frontend: React, dnd-kit (Drag & Drop)
    
    Testing: Pytest (unitarios e integración), Playwright (E2E), Postman (manual/automatizado)
    
    Contenedores: Docker, Docker Compose
    
    Control de versiones: GitHub

### 🏗 Arquitectura y Diseño

  Backend modular:

      Endpoints REST con autenticación JWT.
      
      Persistencia mediante SQLAlchemy (SQLite en dev, PostgreSQL en producción).
      
      Reglas de negocio validadas con Pydantic.

  Frontend reactivo:

      Tableros Kanban con Drag & Drop.
      
      Actualización instantánea sin recarga.
      
      CRUD de tarjetas y registro de horas.

  Base de datos dual:

      DB independiente para tests (SQLite en memoria).
      
      Datos de pruebas no afectan entorno real.
      
      Cada test inicia con base limpia y datos controlados.

  Borrado en cascada:

      Eliminación completa de usuarios y entidades asociadas.
      
      Garantiza entorno limpio y reproducible para cada ejecución.

### 📊 Cobertura de Testing
    Tipo de test	Qué valida	Herramienta	Nº de tests
    Unitarios	Modelos, rutas, autenticación, CRUD	Pytest	75
    Integración	Flujos API + persistencia + permisos	Pytest	40
    E2E Frontend	Login, CRUD tarjetas, Drag & Drop, Worklogs	Playwright	13
    Manual/Automatizado	Flujos completos	Postman	15
🔍 Principales Logros
    
    Desarrollo, testing y documentación realizados individualmente.
    
    Tests unitarios, integración, E2E y Postman con 100% éxito.
    
    Cobertura real de usuario: flujos y casos de error.
    
    Buenas prácticas: DB dual, borrado en cascada, JWT seguro.

### 📌 Tests más importantes
  CRUD de tarjetas

      Crear, editar, borrar y reordenar tarjetas.
      
      Casos clave: test_crear_tarjeta_ok, test_editar_tarjeta_ok, test_crud_tarjeta_dragdrop, test_no_puede_ver_tarjeta_de_otro_usuario.
      
      Registro de horas (Worklogs)

  CRUD y totales por usuario.

      Casos clave: test_create_worklog_success, test_cannot_edit_other_user_worklog, test_my_hours_summary.
  
      Informe semanal
      
      Validar métricas correctas y exportables.
      
      Casos clave: test_report_integration.py, test_report_services.py, test_report_routes.py.
  
      Autenticación y seguridad
      
      Login, registro, hashing de contraseñas, JWT y permisos.

      Casos clave: test_login_valido, test_login_invalido, test_token_invalid, test_usuario_inexistente.

🧪 Testing End-to-End

      Playwright: login, CRUD, Drag & Drop, registro de horas.
      
      Postman: flujo completo API (registro → login → tarjetas → worklogs → informe semanal).

### 💡 Buenas prácticas implementadas

      DB dual: desarrollo y testing separados.
      
      Borrado en cascada: limpieza automática.
      
      Cobertura completa: unitarios, integración, E2E y Postman.
      
      Reporte de incidencias y seguimiento en GitHub.
