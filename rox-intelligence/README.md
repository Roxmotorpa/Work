# ROX Intelligence — estructura base

> Versión 0.3.0 · 2026-12-18 · Estado: **estructura documental con reglas de fábrica (Feishu). Sin contenido, diseños, publicaciones ni campañas.**
> Periodo de trabajo relevante: desde el **22-oct-2026**.

Sistema operativo de marketing de ROX Motor Panamá. Cada herramienta tiene un único rol:

| Herramienta | Rol | Qué vive ahí |
|---|---|---|
| **Feishu** (manual de fábrica) | Autoridad de fábrica | Identidad visual, reglas de composición, lineamientos globales |
| **Google Drive** | Fuente de activos | Fotos de estudio, manuales PDF, material crudo (solo lectura) |
| **GitHub** (este repo) | Documentación y configuración | Reglas, registros versionados, plantillas, historial de cambios |
| **Notion** (ROX Master Hub) | Centro operativo | Calendario, aprobaciones, campañas, tareas, métricas del día a día |

**Regla madre:** no se inventa información. Todo dato sin fuente verificable queda como `⏳ PENDIENTE DE CONFIRMAR`.
**No hay Brand Kit nuevo:** la identidad visual se deriva solo de fábrica (Feishu). Todo lo que depende de Feishu está en estado **pendiente de verificación** hasta tener acceso al manual.

## Árbol

```
rox-intelligence/
├── README.md
├── 00-gobernanza/
│   ├── fuentes-oficiales.md        # jerarquía y fuente oficial por tipo de dato
│   ├── reglas-agente-central.md
│   ├── roles-agentes.md
│   ├── permisos-y-aprobaciones.md
│   ├── pendientes-de-confirmar.md  # información faltante
│   ├── riesgos-y-contradicciones.md
│   └── CHANGELOG.md                # registro de cambios y versiones
├── 01-brand-brain/
│   ├── brand-brain.md
│   ├── reglas-visuales-fabrica.md
│   ├── claims-candidatos-y-prohibidos.md
│   └── idioma-y-copy-panama.md
├── 02-productos/registro-productos.md
├── 03-activos/biblioteca-de-activos.md
├── 04-operacion/
│   ├── calendario-editorial.md
│   ├── diferencias-calendario-vs-feishu.md
│   ├── flujo-de-aprobacion.md
│   ├── control-de-calidad.md
│   ├── registro-de-campanas.md
│   └── metricas-y-reporting.md
└── config/
    └── rox-intelligence.yml        # estados, roles, fuentes en formato máquina
```

Las carpetas previas del repo (`campanas/`, `contenido/`, `recursos/`, `reportes/`, `plantillas/`) se conservan; `plantillas/calendario-contenido.md` se actualizó. `marca/guia-de-marca.md` es ahora un puntero y la guía v1 quedó archivada como **obsoleta** en `archivo/obsoleto/guia-de-marca-v1.md` (no usar; ver `00-gobernanza/fuentes-oficiales.md`).

Leyenda de estado: ✅ verificado con fuente · ⏳ pendiente de confirmar · ⚠️ contradicción.
