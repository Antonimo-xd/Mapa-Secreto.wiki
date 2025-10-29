# 🏗️ Arquitectura y Stack Tecnológico

## 1. Paradigma de Arquitectura: Desacoplada (Headless)

Se opta por una arquitectura de API desacoplada (o *headless*). El Backend y el Frontend son proyectos completamente independientes que se comunican vía API REST (JSON).

* [cite_start]**Backend (Servidor):** Se desarrolla como una API 100% agnóstica de la interfaz[cite: 55]. [cite_start]Expone *endpoints* (ej: `/api/tiendas`) para que cualquier cliente (web o móvil) los consuma[cite: 58].
* [cite_start]**Frontend (Cliente):** Se desarrolla como una Aplicación de Página Única (SPA)[cite: 61]. [cite_start]Se ejecuta en el navegador del usuario y gestiona toda la renderización visual, poblando la interfaz con datos obtenidos de la API[cite: 62, 65].

## 2. Stack Tecnológico

* [cite_start]**Backend:** **Django** (Python) [cite: 54] [cite_start]con **Django Rest Framework (DRF)** [cite: 108] para construir la API REST.
* [cite_start]**Frontend (Web):** **React** (JavaScript)[cite: 54, 60].
* **Base de Datos:** **PostgreSQL**. [cite_start]Se utilizará **Supabase** [cite: 52] como proveedor de Base de Datos como Servicio (DBaaS) por su compatibilidad nativa con PostgreSQL.
* [cite_start]**Mapas (Librería):** **Leaflet.js**[cite: 50], por ser una solución de código abierto, robusta y sin costos iniciales.
* [cite_start]**Frontend (Móvil - Futuro):** **React Native**[cite: 66]. Se elige por la sinergia tecnológica y reutilización de lógica con el frontend web de React.