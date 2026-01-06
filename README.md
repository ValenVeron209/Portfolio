# Portfolio

# Valentina Veron — Portfolio

Soy estudiante avanzada de Ingeniería en Sistemas en UTN.BA (5º año), con sólida formación en desarrollo backend e Internet de las Cosas (IoT). Experiencia en proyectos académicos con estructuras de datos, IA y desarrollo full-stack, trabajando con tecnologías como Java, Golang y SQL. :contentReference[oaicite:1]{index=1}

## Skills
- Lenguajes: Java, C++, Golang, Haskell, Prolog :contentReference[oaicite:2]{index=2}
- Web: HTML, CSS, JavaScript :contentReference[oaicite:3]{index=3}
- Bases de datos: MySQL, PostgreSQL, SQL Server :contentReference[oaicite:4]{index=4}
- Frameworks / Tools: Spring Boot, Hibernate, Maven :contentReference[oaicite:5]{index=5}
- Herramientas: GitHub, Postman, Excel, Word :contentReference[oaicite:6]{index=6}
- APIs: conocimientos básicos de REST :contentReference[oaicite:7]{index=7}
- Inglés: B2 (FCE) :contentReference[oaicite:8]{index=8}

## Proyectos destacados

## Proyectos destacados

### 1) Sistema de Gestión Inteligente para Heladeras (UTN BA) — Full Stack: 
**Período:** Mar 2024 – Dic 2024  
**Qué es:** Plataforma web para gestionar heladeras comunitarias y optimizar la distribución de alimentos en zonas vulnerables.

**Mi aporte / qué implementé:**
- Backend en **Java (Javalin)** con persistencia en **Hibernate** y **SQL Server**.
- Frontend con **HTML/CSS/JavaScript** + **Leaflet** para visualizar heladeras y ubicaciones en mapas.
- Sistema de **suscripción y notificaciones** para colaboradores.
- **Monitoreo** de disponibilidad y estado operativo de heladeras.
- Integración con **API externa** para recomendar ubicaciones óptimas según densidad poblacional y flujo de personas.
- Módulo de **reportes** con precálculo de métricas para mejorar performance.

**Desafíos técnicos (lo que resolví):**
- Sincronización eficiente con un servicio REST externo **sin usar caché**.
- Persistencia de sesiones para mejorar la experiencia de usuario.
- Optimización del rendimiento en generación de reportes.

**Stack:** Java, Javalin, Hibernate, SQL Server, HTML, CSS, JavaScript, Leaflet, REST

---

### 2) Marketplace — Rediseño de BD + Migración + Modelo BI (SQL Server): https://github.com/santi-p98g/GODD
**Qué es:** Simulación de implementación de un nuevo sistema de marketplace (publicaciones, ventas, pagos, envíos y facturación), incluyendo:
1) **Modelo transaccional** (normalizado) + **migración** desde una tabla maestra desorganizada  
2) **Modelo de BI** (dimensional) + vistas/indicadores para tablero gerencial

**Mi aporte / qué implementé:**
- Diseño de **modelo de datos normalizado** con claves primarias/foráneas, constraints e índices.
- **Stored Procedures** para migrar datos desde la tabla maestra al nuevo esquema.
- Manejo de **inconsistencias** típicas de migración (datos duplicados, fechas invertidas, registros inconsistentes) sin modificar el origen.
- Construcción de modelo **BI (dimensional)** con dimensiones mínimas (Tiempo, Ubicación, Rango etario, Rango horario, Medio de Pago, Tipo de Envío, Rubro/Subrubro).
- Creación de **vistas** para indicadores de negocio (ventas promedio, volumen de ventas, cumplimiento de envíos, facturación por concepto/provincia, etc.).

**Stack:** SQL Server, modelado relacional, stored procedures, vistas, modelado dimensional (BI)

> Nota: Si este proyecto está en repo privado, lo ideal es crear un repo público “case-study” y subir DERs, capturas y un resumen técnico (sin código sensible).

---

### 3) Validador de correlatividades — Proyecto público
**Repositorio:** https://github.com/ValenVeron209/Validador-de-Inscripciones-seg-n-Correlatividades  
**Qué es:** Validador de inscripciones según correlatividades (reglas académicas), para verificar si una inscripción cumple requisitos previos.

**Mi aporte / qué implementé:**
- Implementación de reglas de correlatividad y validación de condiciones.
- Enfoque en claridad del dominio y casos borde.
- Uso de Java

---

## Contacto
- GitHub: https://github.com/ValenVeron209
- LinkedIn: www.linkedin.com/in/valentina-veron-4835b12a8
- Email: Valen.veron8@gmail.com
