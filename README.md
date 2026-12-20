# IG Unfollow Radar

Herramienta **100% local y gratuita** para descubrir quién no te sigue de vuelta en Instagram y limpiar tus seguidos de forma rápida y segura desde tu computadora — **sin contraseñas, sin extensiones y sin instalar nada**.

> **Privacidad primero:** todo se procesa directamente en tu navegador. Ningún archivo sale de tu computadora ni se envía a ningún servidor.

## Cómo usarla en 1 minuto

1. **Pide tus datos oficiales en Instagram:**
   * Ve a **Configuración → Centro de cuentas → Tu información y permisos → Descargar tu información**.
   * Elige **Parte de tu información** y marca únicamente **Seguidores y seguidos**.
   * **Importante:** en *Intervalo de fechas* elige **Desde el principio** (no "Último año") y en *Formato* elige **JSON**.
2. **Abre la web en tu computadora** (GitHub Pages del repositorio).
3. **Arrastra el archivo `.zip`** que te llegó por correo directo a la página (**no hace falta descomprimirlo**).
4. **Limpia a tu ritmo:**
   * Usa **Triage (Teclado)** (`O` abrir perfil, `U` dejado de seguir, `K` mantener en Whitelist, `S` saltar, `Z` deshacer) o **Lista Rápida** con apertura en lotes de 5 perfiles.
   * Tu progreso se guarda automáticamente en el navegador (`localStorage`) y puedes exportar/importar respaldos JSON cuando quieras.

## Funciones principales

* **Lectura directa de `.zip` en el navegador** (usando `JSZip`, sin descomprimir manualmente).
* **Detector automático de exportación incompleta:** te avisa si descargaste solo el último año o formato HTML para que no borres seguidores reales por error.
* **Lote diario seguro:** contador diario configurable (30 / 50 / 80 / 100 / 150) para evitar bloqueos temporales de Instagram.
* **Clasificación inteligente:** separa automáticamente cuentas personales, Tech/IA, marcas/medios y música/arte, además de filtrar por año.
* **Solicitudes sin aceptar:** detecta automáticamente tu lista de solicitudes de seguimiento pendientes (`pending_follow_requests.json`).

## Publicar tu propia copia en GitHub Pages

1. Sube este repositorio a GitHub.
2. Ve a **Settings → Pages**.
3. En **Build and deployment**, selecciona **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. ¡Listo! En ~1 minuto tendrás tu URL pública lista para compartir.
