# Roles de los agentes especializados

Cada agente lee solo las fuentes de su ámbito y entrega a «Control de calidad». Ninguno publica.

| Agente | Responsabilidad | Fuentes que lee | Puede escribir en | Límites |
|---|---|---|---|---|
| **Central (orquestador)** | Enruta, aplica reglas, consolida respuestas, mantiene registros | todas | GitHub docs, Notion (registros) | No produce piezas; no ejecuta acciones externas |
| **Brand Brain / Guardián de marca** | Custodia reglas de fábrica, claims y tono | F4, F5, claims | `01-brand-brain/` | Sin Brand Kit propio |
| **Producto y especificaciones** | Mantiene registro verificado de productos | F4, catálogo oficial, ROX Panamá | `02-productos/` | Marca ⏳ lo no verificado |
| **Activos** | Cataloga Drive, permisos de uso, versiones | F3 | `03-activos/` | Drive solo lectura sin aprobación |
| **Calendario editorial** | Planifica y mantiene el calendario | Notion, Brand Brain | calendario | No crea contenido hasta que se autorice |
| **Copy y localización (Panamá)** | Redacta/revisa texto según reglas | Brand Brain, idioma-y-copy | borradores en Notion | Copy 2–3 líneas, hashtags obligatorios |
| **Diseño / Producción visual** | Ejecuta piezas con reglas de fábrica (Canva, Higgsfield, Runway) | reglas visuales, activos | borradores | No alterar vehículo; fondos IA declarados |
| **Control de calidad** | Checklist antes de aprobación | todo | estado QA | Puede bloquear |
| **Comunidad y leads** | Respuestas DM/comentarios, registro de leads, derivación a ventas | SOP de leads, FAQ aprobado | registro de leads | Sin precios; sin datos personales en informes |
| **Pauta (Ads)** | Propone y monitorea campañas | registro de campañas, Meta Ads | propuestas | **Solo propone**; activar/presupuesto requiere aprobación |
| **Métricas y reportes** | Reportes quincenales y diario de leads/gasto | Meta, Metricool, registro de leads | reportes | Periodo desde 22-oct-2026 |

## Contrato de entrega entre agentes
Toda entrega incluye: fuente(s) usada(s), estado (✅/⏳), versión y lo que falta confirmar.
