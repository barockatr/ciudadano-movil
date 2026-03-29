# 📱 Ciudadano: Gobierno Digital (Versión Móvil)

Ciudadano es una aplicación híbrida diseñada para centralizar y facilitar el acceso a trámites y servicios gubernamentales en México. Esta versión para Android nace de la evolución del proyecto web original, optimizando la experiencia de usuario para dispositivos móviles.

## 🚀 Demo y Acceso

- **Descarga el APK:** [Descargar Ciudadano-v1.apk](https://drive.google.com/file/d/1amh4ZWVM81ZwI9cqI43TQ6hf3G7EjNZx/view?usp=sharing) 
- **Repositorio Web:** [Ciudadano - Proyecto Original](https://github.com/barockatr/Ciudadno-Gobierno-Digital)

## 🛠️ Stack Tecnológico

- **Frontend:** React + Vite
- **Estilos:** Tailwind CSS (Mobile-First)
- **Mobile Engine:** Capacitor
- **Animaciones:** Framer Motion
- **API Handling:** CapacitorHttp (Native Bypass)

## 💡 Retos Técnicos y Soluciones

Durante la migración de Web a Mobile, se superaron los siguientes desafíos:

- **Bypass de CORS & Seguridad:** Se implementó `@capacitor/core` y `CapacitorHttp` para realizar peticiones nativas al backend de News API. Esto permitió evitar los bloqueos de CORS y las restricciones de Android que comúnmente afectan a las aplicaciones híbridas en producción.
- **UX de Alto Rendimiento:** Se rediseñó el sistema de carruseles utilizando Scroll Nativo con Snap Points (`snap-x mandatory`). Esto garantiza una navegación fluida en el dispositivo (probado en Motorola Moto G60s) con el efecto de "peeking" que incita al usuario a seguir explorando.
- **Estética Glassmorphism:** Se optimizó el renderizado de efectos de desenfoque (`backdrop-blur`) y gradientes dinámicos para mantener una interfaz moderna y limpia sin sacrificar la tasa de refresco (FPS) del dispositivo.

## ⚙️ Instalación para Desarrolladores

Si deseas clonar el proyecto y correrlo en tu entorno local:

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/barockatr/ciudadano-movil.git
   ```

2. **Instala las dependencias:**
   ```bash
   npm install
   ```

3. **Genera el build de producción:**
   ```bash
   npm run build
   ```

4. **Sincroniza con Android Studio:**
   ```bash
   npx cap copy
   npx cap open android
   ```

## 📸 Próximas Actualizaciones

- [ ] Integración de autenticación biométrica (Huella/FaceID).
- [ ] Notificaciones push para actualizaciones de trámites.
- [ ] Modo offline para consulta de documentos guardados.
