# 🏥 Sistema de Historia Clínica Unificada y Alta Disponibilidad (HCE)

> **Interoperabilidad, Seguridad y Experiencia de Usuario en Salud Digital.**

Este proyecto implementa una solución robusta para la gestión de Historias Clínicas Electrónicas (HCE), diseñada para operar en entornos de múltiples sedes con alta disponibilidad. El sistema asegura la integridad de los datos, la interoperabilidad mediante estándares **HL7 FHIR R4**, y ofrece interfaces modernas y responsivas para los diferentes actores del ecosistema hospitalario.

---

## 🚀 Características Principales

### 1. 🌐 Interoperabilidad y Estándares
- **HL7 FHIR R4**: Integración nativa con servidores FHIR (HAPI FHIR) para el intercambio estandarizado de información clínica.
- **Terminologías Médicas**: Uso de estándares internacionales como **LOINC** (Observaciones), **ICD-10** (Diagnósticos) y **SNOMED CT**.

### 2. 🔐 Seguridad y Acceso
- **Autenticación Robusta**: Implementación de **OAuth2** con tokens **JWT** (JSON Web Tokens).
- **RBAC (Role-Based Access Control)**: Control de acceso estricto basado en roles (Paciente, Médico, Admisionista, Auditor).
- **Encriptación**: Contraseñas aseguradas con algoritmos de hashing (Bcrypt).

### 3. 💻 Experiencia de Usuario (UX/UI)
- **Dashboards Especializados**: Interfaces diseñadas específicamente para cada rol con flujos de trabajo optimizados.
- **Diseño Moderno**: Interfaz limpia, intuitiva y responsiva ("Mobile First").
- **Visualización de Datos**: Líneas de tiempo para historiales clínicos y gráficos (preparado) para signos vitales.

### 4. ☁️ Arquitectura y Despliegue
- **Microservicios**: Arquitectura modular contenerizada con **Docker**.
- **Base de Datos**: PostgreSQL para persistencia relacional robusta.
- **Middleware FastAPI**: Backend de alto rendimiento en Python.

---

## 👥 Gestión de Usuarios y Roles (Credenciales de Prueba)

El sistema viene preconfigurado con usuarios para probar los diferentes flujos de trabajo.

| Rol | Usuario | Contraseña | Descripción |
| :--- | :--- | :--- | :--- |
| **👨‍⚕️ Médico** | `doctor_german` | `password123` | Acceso al Dashboard Médico. Puede buscar pacientes, crear encuentros clínicos y registrar signos vitales. |
| **🤒 Paciente** | `paciente_german` | `password123` | Acceso al Portal de Paciente. Puede ver su historial médico, signos vitales y descargar su HCE en PDF. |
| **📋 Admisionista** | `admin_german` | `password123` | Acceso al Módulo de Admisiones. Puede registrar nuevos pacientes y actualizar datos demográficos. |

> **Nota:** Todos los usuarios están vinculados a la "Sede Principal" para efectos de demostración.

---

## 🛠️ Stack Tecnológico

- **Backend**: Python 3.11, FastAPI, Pydantic.
- **Base de Datos**: PostgreSQL 15.
- **Frontend**: HTML5, CSS3 (Variables CSS, Flexbox/Grid), JavaScript (Vanilla ES6+), Jinja2 Templates.
- **Infraestructura**: Docker, Docker Compose.
- **Integración**: HAPI FHIR Server.

---

## 📖 Guía de Uso Rápida

### 1. Dashboard del Médico (`doctor_german`)
1. Inicie sesión.
2. Use la barra de búsqueda para encontrar un paciente (ej. "German").
3. Seleccione al paciente para ver su resumen.
4. En la pestaña **"Nuevo Encuentro"**, registre una consulta.
5. Una vez creado el encuentro, agregue **Observaciones** (Signos vitales como Presión Arterial, Temperatura, etc.).

### 2. Dashboard del Paciente (`paciente_german`)
1. Inicie sesión.
2. Visualice sus **Signos Vitales** más recientes en el panel lateral.
3. Revise su **Historial de Consultas** en la línea de tiempo central.
4. Haga clic en **"Descargar Historia Clínica"** para obtener un reporte en PDF.

### 3. Dashboard de Admisiones (`admin_german`)
1. Inicie sesión.
2. Use el botón **"Nuevo Ingreso"** para registrar un paciente.
3. El sistema generará credenciales temporales automáticamente.
4. Puede buscar y editar información de pacientes existentes.

---

## 📦 Instalación y Despliegue

1. **Clonar el repositorio**:
   ```bash
   git clone <url-del-repositorio>
   ```

2. **Iniciar servicios con Docker Compose**:
   ```bash
   docker-compose up -d --build
   ```

3. **Acceder a la aplicación**:
   - Web: `http://localhost:8000`
   - Documentación API (Swagger): `http://localhost:8000/docs`

---

## 📄 Licencia y Créditos

Desarrollado como parte del proyecto de **Historia Clínica Unificada**.
Todos los derechos reservados © 2025.

**Equipo de Desarrollo:**
- Ronaldo Sierra Viloria
- Carlos Llanos Arrieta
- German Diaz Mestra
