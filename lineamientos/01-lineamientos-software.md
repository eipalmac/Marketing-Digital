# 01. Lineamientos de Creación de Software

## Propósito

Definir cómo WAYRA-LAB debe concebir, diseñar, construir, probar y entregar soluciones digitales.

## Principios de ingeniería

- Construir primero lo esencial para validar valor.
- Mantener el código simple, legible y mantenible.
- Evitar dependencias innecesarias.
- Separar estructura, estilo, datos y lógica cuando el proyecto crezca.
- Documentar decisiones importantes.
- Priorizar rendimiento, accesibilidad, seguridad y experiencia de usuario.
- No desarrollar funciones sin una historia, caso de uso o necesidad clara.

## Ciclo de desarrollo recomendado

1. Descubrimiento.
2. Definición del problema.
3. Historias de usuario.
4. Diseño de flujo o wireframe.
5. Implementación.
6. Pruebas.
7. Revisión de seguridad.
8. Validación con negocio.
9. Entrega.
10. Medición y mejora.

## Artefactos mínimos por proyecto

- Caso de uso.
- Alcance.
- Historias de usuario.
- Criterios de aceptación.
- Mapa de experiencia.
- Checklist de calidad.
- Evidencia de pruebas.
- Documento de entrega.

## Criterios para decidir tecnología

Elegir tecnología según:

- Necesidad real del cliente.
- Facilidad de mantenimiento.
- Costo de operación.
- Seguridad.
- Escalabilidad esperada.
- Capacidad del equipo.
- Tiempo disponible.

## Convenciones iniciales

- Usar nombres claros en archivos, variables, componentes y secciones.
- Mantener carpetas por responsabilidad.
- Evitar código duplicado cuando empiece a generar fricción.
- Mantener assets optimizados.
- Usar `README.md` por cada módulo importante.

## Estructura sugerida para sitios simples

```text
src/
├── index.html
├── styles.css
├── scripts.js
└── assets/
```

## Estructura sugerida para apps más grandes

```text
src/
├── app/
├── components/
├── data/
├── services/
├── styles/
├── assets/
└── tests/
```

## Definición de terminado técnico

- La funcionalidad cumple sus criterios de aceptación.
- La interfaz se revisó en desktop y mobile.
- No existen errores visibles en consola.
- El código está organizado.
- Los textos están revisados.
- Los enlaces y formularios funcionan.
- Los assets cargan correctamente.
- Se documentó la entrega.

