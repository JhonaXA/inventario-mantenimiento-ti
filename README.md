# Activo TI — Sistema de Inventario y Mantenimiento de Equipos Informáticos

Aplicación de gestión de activos tecnológicos orientada a laboratorios de cómputo y áreas de soporte TI. Permite organizar el inventario, consultar el estado de los equipos y planificar o documentar mantenimientos preventivos y correctivos.

**Alcance de este repositorio:** demostración interactiva del frontend. La implementación integral con PHP y MySQL se preparó por separado; no está alojada en GitHub Pages y queda pendiente su validación de integración.

## Funcionalidades

- Alta, consulta, actualización y eliminación de equipos (CRUD).
- Gestión de códigos de activo, tipos, componentes, ubicaciones y responsables.
- Control de estados: operativo, en mantenimiento y fuera de servicio.
- Registro y seguimiento de intervenciones preventivas y correctivas.
- Relación entre equipos e historial de mantenimiento.
- Búsqueda, filtros, indicadores de inventario y exportación CSV.
- Validación de códigos duplicados y protección del historial asociado.

## Stack tecnológico

| Capa | Versión integral | Demo web |
|---|---|---|
| Frontend | HTML5, CSS3 y JavaScript | HTML5, CSS3 y JavaScript |
| Backend | PHP 8.1+ y API JSON | Simulación en JavaScript |
| Datos | MySQL/MariaDB mediante PDO | Datos sintéticos y LocalStorage |
| Integridad | Claves primarias, foráneas y restricciones | Validaciones de lógica local |

## Arquitectura de la versión integral

```mermaid
flowchart LR
    A[Interfaz de inventario] --> B[API PHP / JSON]
    B --> C[(MySQL)]
    C --> D[Equipos]
    C --> E[Mantenimientos]
```

El diseño de datos relaciona cada intervención con su equipo mediante una clave foránea. El backend preparado implementa consultas PDO parametrizadas, validación de datos, protección CSRF y restricciones para impedir que se eliminen equipos con intervenciones asociadas.

## Probar la demostración

Abre `index.html` con un navegador moderno. Puedes registrar equipos ficticios, editarlos, crear intervenciones, filtrar los datos y exportar un reporte CSV.

## Despliegue y estado

La demo puede publicarse en GitHub Pages. La versión integral requiere PHP 8.1+, PDO MySQL y un servidor compatible, como XAMPP. Su código backend y esquema SQL se encuentran en la distribución independiente del proyecto; deben validarse en un entorno local antes de un despliegue real.

El sitio de demostración usa datos ficticios y almacenamiento local; no ejecuta el backend ni comparte información entre usuarios. No introducir datos reales.

## Competencias aplicadas

Desarrollo web, CRUD, bases de datos relacionales, integridad referencial, consumo de API JSON, gestión de activos informáticos y mantenimiento TI.
