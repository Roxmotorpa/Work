# Registro de cambios y versiones

Formato: `vX.Y.Z · AAAA-MM-DD · autor · cambio · archivos`. Versionado semántico: **X** cambio estructural mayor, **Y** cambios de reglas de marca/claims, **Z** ajustes de contenido de registros. La versión vigente es la más reciente de este archivo y debe coincidir con `README.md` y `config/rox-intelligence.yml`. Todo cambio de reglas visuales o claims requiere aprobación de ROX.

## v0.3.0 · 2026-12-18 · Claude (a solicitud de ROX)
- Feishu (`reglas_fabrica_feishu_ES.md`, leído 17-dic) como fuente principal; prevalece sobre el PDF y el calendario.
- Hashtags reemplazados por los de Feishu (`#ROX` + vehículo; `#ROX_[Lugar]`, `#ROXowners`, `#ROXService` condicionales); `#ROXMotor`, `#GlidingLuxury` y `#ROXPanama` ya no son automáticos.
- Claims: 13 aprobados por Feishu (§A) y el resto pendiente (§B); prohibiciones de Feishu añadidas.
- Pendientes: registro oficial de `@roxpanama`; ROX VI Guidelines v2.1 (reglas visuales no definitivas); artes de fábrica sin localizar.
- Nuevo `04-operacion/diferencias-calendario-vs-feishu.md` (diferencias, artes de fábrica, borradores de Navidad 24-dic y Año Nuevo 1-ene; sin publicar).
- Archivos: brand-brain, idioma-y-copy, claims, reglas-visuales, fuentes, pendientes, riesgos (R18–R22), control de calidad, calendario-editorial, config.
- Aprobó (nombre, fecha): pendiente de ROX.

## v0.2.1 · 2026-12-17 · Claude (a solicitud de ROX)
- Alcance confirmado: solo ROX, ROX 01 y ROX ADAMAS. Quitadas frases genéricas de «grupo» en `fuentes-oficiales.md` y `claims-candidatos-y-prohibidos.md`.

## v0.2.0 · 2026-12-16 · Claude (a solicitud de ROX, tras revisión del PR #2)
- `marca/guia-de-marca.md` archivada como obsoleta en `archivo/obsoleto/guia-de-marca-v1.md`; en `marca/` queda un puntero sin menciones a otras marcas ni claims.
- Eliminadas de `rox-intelligence/` las menciones nominales a otras marcas; alcance: solo ROX, ROX 01 y ROX ADAMAS.
- «Claims permitidos» renombrado a «Candidatos pendientes de verificación» (`claims-candidatos-y-prohibidos.md`); retirado todo claim sin fuente confirmada.
- Versión unificada en 0.2.0 (README, CHANGELOG, config). Frase «pendiente de verificación» para todo lo que depende de Feishu.
- README raíz con fila de `rox-intelligence/` y `archivo/`; plantilla de calendario con modelo, pilar, hashtags, activo y aprobador.
- Verificado: el PR muestra 22 archivos = 20 en `rox-intelligence/` + `README.md` raíz + guía de marca.

## v0.1.1 · 2026-12-15 · Claude (a solicitud de ROX)
- Decisión de ROX: solo se maneja ROX; no se mencionan otras marcas. Actualizados claims, riesgos (R7), pendientes (#9), permisos y Brand Brain.

## v0.1.0 · 2026-12-15 · Claude (a solicitud de ROX)
- Creación de la estructura base `rox-intelligence/` (gobernanza, Brand Brain, productos, activos, operación, config).
- Creación de las páginas espejo en Notion bajo «ROX Master Hub».
- Sin contenido, diseños ni campañas. Sin cambios en archivos originales ni en Drive.
- Pendiente: acceso a Feishu (reglas visuales ⏳).

## Plantilla de entrada
```
## vX.Y.Z · AAAA-MM-DD · autor
- Qué cambió y por qué (fuente)
- Archivos:
- Aprobó (nombre, fecha):
```
