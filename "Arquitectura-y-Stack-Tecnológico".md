# 🏗️ Arquitectura y Stack Tecnológico

## 1. Paradigma de Arquitectura: Desacoplada (Headless)

Se opta por una arquitectura de API desacoplada (o *headless*). El Backend y el Frontend son proyectos completamente independientes que se comunican vía API REST (JSON).

* **Backend (Servidor):** Se desarrolla como una API 100% agnóstica de la interfaz. Expone *endpoints* (ej: `/api/tiendas`) para que cualquier cliente (web o móvil) los consuma.
* **Frontend (Cliente):** Se desarrolla como una Aplicación de Página Única (SPA). Se ejecuta en el navegador del usuario y gestiona toda la renderización visual, poblando la interfaz con datos obtenidos de la API.

## 2. Stack Tecnológico

* **Backend:** **Django** (Python) con **Django Rest Framework (DRF)** para construir la API REST.
* **Frontend (Web):** **React** (JavaScript).
* **Base de Datos:** **PostgreSQL**. Se utilizará **Supabase** como proveedor de Base de Datos como Servicio (DBaaS) por su compatibilidad nativa con PostgreSQL.
* **Mapas (Librería):** **Leaflet.js**, por ser una solución de código abierto, robusta y sin costos iniciales.
* **Frontend (Móvil - Futuro):** **React Native**. Se elige por la sinergia tecnológica y reutilización de lógica con el frontend web de React.