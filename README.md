# 📋 FormFlow Studio

**Creador de Formularios Móvil & Bóveda de Google Forms** — Aplicación web progresiva (PWA) ligera, rápida y sin servidor intermedio diseñada para crear encuestas, recopilar respuestas localmente, gestionar enlaces de Google Forms, generar códigos QR instantáneos y analizar resultados con exportación a CSV/Excel.

🌐 **Demo en GitHub Pages:** `https://dmdmx.github.io/forms_flow/`
   **Demo en Browser: ** `[![Live Demo](https://img.shields.io/badge/Live_Demo-Abrir_en_Navegador-2EA44F?style=for-the-badge&logo=google-chrome&logoColor=white)](https://dmdmx.github.io/forms_flow/)`

---

## ✨ Características Principales

### 1. 🛠️ Creador de Formularios Nativos
* **Constructor visual táctil:** Crea y reordena formularios desde celular o computadora con colores de acento personalizables.
* **7 tipos de preguntas:** Texto corto, párrafo, opción múltiple, casillas de verificación, lista desplegable, escala lineal (1–5 o 1–10) y fecha.
* **Vista previa en vivo:** Modo encuestado con validación de campos obligatorios, desplazamiento automático al primer error y pantalla de confirmación.
* **Analítica Resumen + Individual:** Gráficos de barras con porcentajes por pregunta, listado de respuestas abiertas y vista individual envío por envío.
* **Exportación segura a CSV / Excel:** Descarga con codificación UTF-8 (`\uFEFF`) y protección frente a inyección de fórmulas en hojas de cálculo.

### 2. 🔗 Bóveda de Google Forms + Generador QR
* **Organizador centralizado:** Guarda enlaces públicos (`/viewform` o `forms.gle`) y de edición (`/edit`) organizados por proyecto/cliente y categoría.
* **Búsqueda y filtros rápidos:** Filtra por categoría (`Clientes`, `Encuestas`, `Eventos`, `Interno`) o busca en tiempo real por nombre, cliente o URL.
* **Códigos QR al instante:** Genera códigos QR en alta resolución y descárgalos en formato **PNG** listos para compartir o imprimir.

### 3. 🔒 Privacidad Local-First, Respaldo JSON y PWA Offline
* **Sin servidores intermediarios:** Todos los formularios, enlaces de la bóveda y respuestas se guardan exclusivamente en el `localStorage` del navegador.
* **Copia de seguridad (JSON):** Exporta e importa un respaldo completo en `.json` para conservar o migrar tus datos entre dispositivos.
* **Soporte offline (PWA):** Incluye `manifest.webmanifest`, `sw.js` e `icon.svg` para instalarlo en pantalla de inicio y seguir usándolo sin conexión después de la primera visita.
* **Confirmaciones seguras:** Modales de confirmación antes de eliminar formularios, enlaces, respuestas o sobrescribir respaldos.

---

## 🚀 Despliegue e Instalación

### Alojar en GitHub Pages
1. Sube `index.html`, `manifest.webmanifest`, `sw.js` e `icon.svg` a la raíz de la rama `main`.
2. Ve a **Settings → Pages**.
3. En **Source**, selecciona **Deploy from a branch**, rama `main` (carpeta `/ (root)`) y guarda los cambios.
4. Abre `https://dmdmx.github.io/forms_flow/` en tu navegador.

### Instalar como App en el teléfono (iOS / Android)
1. Abre la URL del sitio en **Chrome** (Android) o **Safari** (iPhone).
2. Abre el menú del navegador y selecciona **"Agregar a la pantalla principal"**.
3. Se creará un acceso directo para usar FormFlow Studio en pantalla completa.

---

## 📊 Conexión opcional con Google Sheets (Webhook)

Si deseas enviar una copia de cada respuesta de tus formularios nativos directamente a una hoja de cálculo de Google:

1. Crea una hoja nueva en [sheets.new](https://sheets.new).
2. Ve a **Extensiones → Apps Script** y pega el siguiente código:

```javascript
function doPost(e) {
  var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var payload = JSON.parse(e.postData.contents);
  var data = payload.data || {};
  var keys = Object.keys(data);

  if (sheet.getLastRow() === 0) {
    sheet.appendRow(['Fecha'].concat(keys));
  }

  var row = [payload.submittedAt].concat(keys.map(function(k) { return data[k]; }));
  sheet.appendRow(row);

  return ContentService.createTextOutput(JSON.stringify({ status: 'ok' }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

3. Haz clic en **Implementar → Nueva implementación → Aplicación web**.
4. Configura *"Quién tiene acceso"* como **Cualquier usuario**, implementa y copia la URL `/exec`.
5. En **FormFlow Studio**, abre tu formulario, entra a **Respuestas**, pega la URL en **Conectar Webhook** y guarda.

---

## 📁 Estructura del Repositorio

* `index.html` — Aplicación completa (interfaz, constructor, vista previa, analítica y bóveda).
* `manifest.webmanifest` — Manifiesto PWA configurado con rutas relativas para GitHub Pages.
* `sw.js` — Service Worker para caché y uso sin conexión tras la primera carga.
* `icon.svg` — Ícono vectorial de la aplicación.
* `README.md` — Documentación del proyecto.
* `LICENSE` — Licencia del repositorio.

---

## 🛠️ Tecnologías Utilizadas

* **HTML5 & JavaScript (Vanilla ES6+)** — Arquitectura ligera sin pasos de compilación.
* **Tailwind CSS** — Diseño responsivo con paleta oscura (Dracula Theme).
* **Lucide Icons** — Iconografía vectorial limpia.
* **QRCode.js** — Generación de códigos QR del lado del cliente.
