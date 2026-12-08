# Sistema de Gestión de Equipamiento e Insumos de Impresión

Aplicación web para administrar equipos informáticos, impresoras, stock de tóner, proveedores y comprobantes, desarrollada para una empresa del rubro automotriz (concesionario).

**Demo:** https://dashbord-equipos.vercel.app/

## Módulos

| Módulo | Función |
|---|---|
| Dashboard | Estadísticas generales y cambio de tema |
| Equipamientos | Alta, baja y modificación de equipos, con importación de archivos |
| Colaboradores | Personal y equipos asignados |
| Proveedores | Datos y categorías de proveedores |
| Comprobantes | Facturas, recibos, órdenes de compra, remitos y notas de crédito (ARS/USD) |
| Impresoras | Administración y mantenimiento |
| Inventario | Stock de tóner con alertas de stock bajo |
| Movimientos | Entregas, reposiciones, devoluciones y desechos |
| Reportes | Análisis y exportación en JSON |

## Características

- Importación desde CSV, Excel, Word y PDF, con validación y reporte de errores por fila.
- Búsqueda y filtros.
- Diseño responsive con tema claro y oscuro.

## Stack

React 18 · TypeScript · Vite · Tailwind CSS · Recharts · Lucide React · date-fns · xlsx · mammoth · pdfjs-dist

## Instalación

```bash
npm install
npm run dev      # desarrollo
npm run build    # producción
```

## Estructura

```
src/
├── components/   # Pantallas y componentes
├── context/      # Estado global, autenticación y tema
├── utils/        # Importadores CSV, Excel, Word y PDF
├── types.ts      # Tipos
└── data.ts       # Datos iniciales y constantes
```

## Documentación

- [Guía de importación](IMPORTACION_GUIA.md)
- [Tema claro y oscuro](TEMA_CLARO_OSCURO.md)

## Autoría

Desarrollado por Veronica Franceschini ([@VFranceschini-Dev](https://github.com/VFranceschini-Dev)) bajo la marca [Aditron Tech](https://aditron.com.ar).
