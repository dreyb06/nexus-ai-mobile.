# NEXUS AI — Mobile PWA v0.2

Primera entrega móvil, diseñada para instalarse en Android desde Chrome como una aplicación web progresiva (PWA).

## Incluye
- Interfaz móvil con chat, router, historial y ajustes.
- Manifiesto PWA e iconos.
- Service worker para disponibilidad offline de la interfaz.
- Conversaciones almacenadas localmente en el dispositivo.
- Clasificador inicial de programación, investigación, documentos, imágenes y consultas generales.
- Exportación JSON y borrado local con confirmación.

## Límite de esta versión
Esta es la base instalable de NEXUS AI. Todavía no genera respuestas con modelos de IA ni conecta proveedores externos. La clasificación local no equivale a una selección real de modelo. No solicita claves API ni genera cargos.

## Publicación e instalación
El repositorio está preparado para publicarse con GitHub Pages mediante GitHub Actions. Cuando el despliegue termine, abre la URL de Pages en Chrome para Android y selecciona **Instalar aplicación** o **Añadir a pantalla principal**.

## Privacidad
- Las conversaciones se guardan en el almacenamiento local del navegador.
- Las conversaciones no se envían al repositorio ni a GitHub Pages.
- No se deben incluir claves API ni secretos en el frontend público.

## Próximas etapas
1. Persistencia local versionada.
2. Conectores de modelos locales o gratuitos verificados.
3. Backend seguro para proteger credenciales y controlar costes.
4. Sincronización opcional entre teléfono y computador.
5. Benchmarks y evaluación continua del router.

## Desarrollo local
Ejecuta `python -m http.server 8080` en esta carpeta y abre `http://localhost:8080`. Para instalar la PWA en el teléfono se necesita HTTPS.
