# 🏍️ MOTO TAPIA · Recepción Digital de Motos

Aplicación web conectada a base de datos (**PostgreSQL**) diseñada para gestionar la recepción digital de motocicletas en taller: registro de clientes, inventario físico, evidencia fotográfica, firma digital, presupuestos, historial de órdenes, generación de PDF y notificaciones directas por WhatsApp.

---

## ✨ Características principales

* 📋 **Recepción integral:** Registro de datos del cliente, vehículo (placas, color, kilometraje), falla principal, presupuesto y anticipo.
* 📸 **Evidencia y firma digital:** Captura de fotografías (con compresión automática) y firma del cliente en pantalla para respaldar el estado de entrega.
* 🔒 **Integridad de la orden:** Permite editar datos de contacto o presupuesto sin alterar el inventario, fotos ni la firma original del cliente.
* 👨‍🔧 **Gestión de equipo y WhatsApp:** Asigna órdenes a mecánicos registrados y envía los detalles del servicio por WhatsApp con un solo clic.
* 📄 **Historial y PDF:** Consulta órdenes anteriores y genera comprobantes en PDF listos para compartir.

---

## 📂 Estructura del proyecto

```text
├── public/     # Interfaz de la aplicación (optimizada para iPad / iPhone / Web)
└── api/        # Endpoints serverless para guardar y consultar datos en Postgres
```

---

## 🚀 Publicar en Vercel (10 minutos)

1. **Sube el código a GitHub:** Crea un repositorio nuevo (recomendado como **privado**) y sube los archivos del proyecto.
2. **Despliega en Vercel:** Entra a [vercel.com](https://vercel.com), ve a **Add New → Project**, selecciona tu repositorio y haz clic en **Deploy**.
3. **Conecta la base de datos:** Dentro de tu proyecto en Vercel, ve a **Storage → Create Database → Neon (Postgres)** y conéctalo al proyecto.
   > *Nota: Esto configurará automáticamente la variable de entorno `DATABASE_URL`. Las tablas se crearán solas la primera vez que se use la app.*
4. **Redespliega:** Ve a **Deployments → ⋯ → Redeploy** para que la aplicación tome la conexión a la base de datos.
5. **Instala en iOS (opcional):** Abre tu enlace `.vercel.app` en Safari desde tu iPhone o iPad, toca **Compartir → Agregar a pantalla de inicio** para usarla como app nativa.

---

## 📖 Guía de uso rápido

### 👨‍🔧 Equipo y mecánicos
1. Entra a la pestaña **Equipo** para dar de alta a tus mecánicos (nombre y número de WhatsApp).
2. Dentro de cualquier orden, selecciona al técnico en el apartado **Mecánico**.
3. Presiona **"Asignar y avisar por WhatsApp"** para abrir WhatsApp con un mensaje prellenado con los datos de la moto y la falla (solo debes confirmar el envío).

### ✏️ Edición de órdenes
* **Campos editables:** Teléfono, domicilio, correo, color, placas, kilometraje, falla principal, presupuesto, anticipo y excepción de garantía.
* **Campos bloqueados:** Inventario, estado general, fotografías y firma digital permanecen intactos para garantizar que la firma siga respaldando las condiciones exactas en las que se recibió la moto.

---

## ⚠️ Límites y consideraciones técnicas

* **Límite de carga (Vercel):** Cada guardado admite hasta **~4.5 MB** (equivalente a unas **12 fotos por orden**, ya que la app las comprime automáticamente).
* **Seguridad y acceso:** Actualmente la aplicación **no cuenta con inicio de sesión ni contraseña**; cualquier persona con el enlace puede ver, crear y editar recepciones. *(Se recomienda mantener el enlace privado o implementar autenticación con PIN/usuario en futuras versiones).*
