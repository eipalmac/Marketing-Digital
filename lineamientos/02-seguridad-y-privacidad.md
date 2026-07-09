# 02. Seguridad y Privacidad

## Propósito

Establecer controles mínimos para proteger datos, activos digitales, cuentas, usuarios y entregables de WAYRA-LAB y sus clientes.

## Principios

- Seguridad desde el diseño.
- Mínimo privilegio.
- No exponer secretos en código.
- Validar entradas de usuario.
- Proteger datos personales.
- Mantener trazabilidad de cambios.
- Separar ambientes cuando el proyecto lo requiera.

## Datos sensibles

Se consideran sensibles:

- Nombres, correos, teléfonos y direcciones.
- Credenciales.
- Tokens de API.
- Información financiera.
- Datos de campañas.
- Listas de clientes o prospectos.
- Reportes internos del cliente.

## Reglas mínimas

- No guardar contraseñas en archivos `.md`, `.html`, `.js` o capturas.
- No subir tokens ni claves a repositorios.
- Usar variables de entorno cuando existan integraciones.
- No compartir accesos personales; usar cuentas de negocio.
- Activar doble factor de autenticación en cuentas críticas.
- Revisar permisos de Meta Business, Google Ads, Google Analytics y hosting.
- Usar formularios con validación y mensajes claros.
- Evitar recopilar datos que no se van a usar.

## Seguridad en SPA y landing pages

- Usar HTTPS en producción.
- Evitar scripts externos innecesarios.
- Validar formularios en cliente y servidor si existe backend.
- Usar `rel="noopener noreferrer"` en enlaces externos con nueva pestaña.
- Optimizar imágenes para evitar carga lenta.
- Evitar mostrar correos o teléfonos privados si no son canales oficiales.

## Seguridad en IA

- No enviar datos confidenciales del cliente a herramientas de IA sin autorización.
- Anonimizar información sensible cuando sea posible.
- Validar respuestas generadas por IA antes de entregarlas.
- No aceptar recomendaciones legales, financieras o técnicas críticas sin revisión humana.
- Documentar qué herramienta de IA se usó y para qué.

## Riesgos frecuentes

| Riesgo | Control recomendado |
|---|---|
| Claves expuestas | Variables de entorno y revisión antes de publicar |
| Formulario inseguro | Validación y endpoint confiable |
| Accesos compartidos | Usuarios con roles definidos |
| Datos de cliente en prompts | Anonimización y autorización |
| Campañas mal configuradas | Revisión por agente comercial y de seguridad |
| Sitio lento | Optimización de imágenes y CSS |

## Checklist mínimo de seguridad

- [ ] No hay claves ni contraseñas en el código.
- [ ] Los canales de contacto son oficiales.
- [ ] Los formularios piden solo datos necesarios.
- [ ] Las cuentas críticas tienen doble factor.
- [ ] Los permisos de herramientas digitales están revisados.
- [ ] La publicación usa HTTPS.
- [ ] Se revisó el contenido generado por IA.

