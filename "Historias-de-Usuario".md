# 🎭 Historias de Usuario

Estas historias definen las funcionalidades clave del sistema desde la perspectiva de sus usuarios.

## 1. Rol: Administrador (Moderador/Explorador)
*Objetivo: Construir, mantener y asegurar la calidad del mapa.*

* **[A1] Rastreo de Exploración:**
    > **Como** administrador,
    > **quiero** ver una capa privada en el mapa que muestre las calles coloreadas (rojo/amarillo/verde),
    > **para** saber visualmente qué zonas ya he revisado y cuáles me faltan por explorar.
* **[A2] Panel de Moderación:**
    > **Como** administrador,
    > **quiero** acceder a un panel de "Sugerencias Pendientes" con todos los envíos de los usuarios,
    > **para** poder revisar la información antes de que se publique en el mapa.
* **[A3] Control de Calidad:**
    > **Como** administrador,
    > **quiero** tener botones de "Aprobar", "Editar" y "Rechazar" en cada sugerencia,
    > **para** mantener la alta calidad y precisión de los datos del mapa.
* **[A4] Gestión Manual (CRUD):**
    > **Como** administrador,
    > **quiero** poder añadir, editar y borrar pines (tiendas) directamente en el mapa,
    > **para** corregir datos o añadir lugares que yo mismo descubra.

## 2. Rol: Visitante (Usuario No Registrado)
*Objetivo: Consumir información y descubrir lugares.*

* **[V1] Ver Mapa:**
    > **Como** visitante,
    > **quiero** ver un mapa interactivo con pines que muestren las tiendas,
    > **para** descubrir nuevos locales y comercios.
* **[V2] Ver Detalles:**
    > **Como** visitante,
    > **quiero** poder hacer clic en un pin (tienda),
    > **para** que se abra una ventana con los detalles (nombre, qué vende, fotos, descripción).
* **[V3] Filtrar:**
    > **Como** visitante,
    > **quiero** poder filtrar las tiendas por categorías (ej: "Comida", "Ferretería"),
    > **para** encontrar rápidamente el tipo de local que necesito.

## 3. Rol: Colaborador (Usuario Registrado)
*Objetivo: Contribuir al mapa con su conocimiento local.*

* **[C1] Botón de Sugerencia:**
    > **Como** colaborador,
    > **quiero** encontrar un botón fácil de ver que diga "Sugerir un Lugar",
    > **para** poder enviar una tienda que descubrí y que no está en el mapa.
* **[C2] Formulario Simple:**
    > **Como** colaborador,
    > **quiero** poder marcar un punto en el mapa (o usar mi ubicación actual) y rellenar un formulario simple,
    > **para** enviar la sugerencia al administrador de forma rápida.
* **[C3] Ver Estado de Sugerencias:**
    > **Como** colaborador,
    > **quiero** ver mis sugerencias enviadas y su estado (pendiente, aprobada, rechazada),
    > **para** saber que mi contribución fue recibida y motivarme a seguir ayudando.