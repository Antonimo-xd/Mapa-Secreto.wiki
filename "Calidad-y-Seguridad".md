# 🛡️ Principios de Calidad y Seguridad

[cite_start]Este proyecto se adhiere a las buenas prácticas de la ingeniería de software como pilar fundamental, alineándose con los principios de estándares como ISO 25010 (Calidad) e ISO 27001 (Seguridad)[cite: 68, 69].

## 1. Calidad del Código y Mantenibilidad

* [cite_start]**Clean Code:** Se seguirán los principios **SOLID, DRY** (Don't Repeat Yourself) y **KISS** (Keep It Simple, Stupid)[cite: 71].
* [cite_start]**Consistencia (Linters):** Uso obligatorio de `Flake8`/`Black` para Python [cite: 80] [cite_start]y `ESLint` para React [cite: 80] para garantizar un estilo de código unificado.
* [cite_start]**Control de Versiones:** Uso estricto de **Git** con un flujo de trabajo basado en *branches* (ramas) y *Pull Requests*[cite: 82].

## 2. Fiabilidad (Testing)

[cite_start]El testing es una práctica no negociable[cite: 75].

* [cite_start]**Pruebas Unitarias:** Se usarán `pytest` (Django) y `Jest` (React) [cite: 76] [cite_start]para verificar que las funciones y componentes individuales operen como se espera[cite: 77].
* [cite_start]**Pruebas de Integración:** Se validará que el Frontend (React) y el Backend (Django) se comuniquen correctamente[cite: 78].

## 3. Seguridad (Security by Design)

[cite_start]La seguridad es un pilar central, siguiendo las directrices de **OWASP Top 10**[cite: 88, 101].

* **Cifrado:**
    * [cite_start]**En Tránsito:** Uso obligatorio de **HTTPS (SSL/TLS)**[cite: 96].
    * [cite_start]**En Reposo:** Las contraseñas se gestionarán exclusivamente mediante los mecanismos de *hashing* de Django (nunca en texto plano)[cite: 99, 100].
* **Autenticación y Autorización (AA):**
    * [cite_start]**Autenticación:** Se implementará vía **Tokens (Simple JWT)**[cite: 108], gestionados por Django Rest Framework.
    * [cite_start]**Autorización:** Se definirán permisos estrictos a nivel de API para asegurar que un usuario solo pueda acceder y modificar los recursos que le pertenecen[cite: 110].
* [cite_start]**Protecciones de Framework:** Se confiará en las protecciones nativas de Django contra ataques comunes como **Inyección SQL** (vía el ORM) [cite: 103][cite_start], **XSS** y **CSRF**[cite: 104, 106].
* [cite_start]**Minimización de Datos:** En línea con los principios legales [cite: 113][cite_start], solo se solicitarán y almacenarán los datos estrictamente necesarios para el funcionamiento de la app[cite: 114].
* [cite_start]**Manejo de Dependencias:** Se utilizarán herramientas (ej: Dependabot de GitHub) para monitorear y actualizar librerías con vulnerabilidades conocidas[cite: 117].