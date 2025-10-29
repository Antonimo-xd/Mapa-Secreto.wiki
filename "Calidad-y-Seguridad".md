# 🛡️ Principios de Calidad y Seguridad

Este proyecto se adhiere a las buenas prácticas de la ingeniería de software como pilar fundamental, alineándose con los principios de estándares como ISO 25010 (Calidad) e ISO 27001 (Seguridad).

## 1. Calidad del Código y Mantenibilidad

* **Clean Code:** Se seguirán los principios **SOLID, DRY** (Don't Repeat Yourself) y **KISS** (Keep It Simple, Stupid).
* **Consistencia (Linters):** Uso obligatorio de `Flake8`/`Black` para Python y `ESLint` para React para garantizar un estilo de código unificado.
* **Control de Versiones:** Uso estricto de **Git** con un flujo de trabajo basado en *branches* (ramas) y *Pull Requests*.

## 2. Fiabilidad (Testing)

El testing es una práctica no negociable.

* **Pruebas Unitarias:** Se usarán `pytest` (Django) y `Jest` (React)] para verificar que las funciones y componentes individuales operen como se espera.
* **Pruebas de Integración:** Se validará que el Frontend (React) y el Backend (Django) se comuniquen correctamente.

## 3. Seguridad (Security by Design)

La seguridad es un pilar central, siguiendo las directrices de **OWASP Top 10**.

* **Cifrado:**
    * **En Tránsito:** Uso obligatorio de **HTTPS (SSL/TLS)**.
    * **En Reposo:** Las contraseñas se gestionarán exclusivamente mediante los mecanismos de *hashing* de Django (nunca en texto plano).
* **Autenticación y Autorización (AA):**
    * **Autenticación:** Se implementará vía **Tokens (Simple JWT)**, gestionados por Django Rest Framework.
    * **Autorización:** Se definirán permisos estrictos a nivel de API para asegurar que un usuario solo pueda acceder y modificar los recursos que le pertenecen.
* **Protecciones de Framework:** Se confiará en las protecciones nativas de Django contra ataques comunes como **Inyección SQL** (vía el ORM), **XSS** y **CSRF**.
* **Minimización de Datos:** En línea con los principios legales, solo se solicitarán y almacenarán los datos estrictamente necesarios para el funcionamiento de la app.
* **Manejo de Dependencias:** Se utilizarán herramientas (ej: Dependabot de GitHub) para monitorear y actualizar librerías con vulnerabilidades conocidas.