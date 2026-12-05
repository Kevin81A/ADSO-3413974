# G3 · Propuesta técnica · README de entrega · Producto 2

> Repositorio público: me identifico con mi usuario de GitHub. Sin datos personales reales.

## 1. Identificación

| Campo | Valor |
|---|---|
| Producto | P2 Propuesta técnica y validación |
| Usuario de GitHub del autor | `Kevin81A` |
| Ficha | 3413974 |
| Variante del escenario asignada (A, B, C o D) | **A**, elegida según la necesidad del proyecto (1 sede en Neiva, unos 60 usuarios con cuenta, 99,0 % suficiente, tope $45 M realista para una pyme); justificación completa en el README de [G3-P1](../G3-P1-fotocopiadora-syp/README.md) |
| Caso de estudio (nombre del proyecto de mi fork) | SyP Web · Fotocopiadoras SyP (Neiva) |
| Fecha de la última actualización | 2026-12-04 |
| Plazo de entrega | A más tardar el sábado 5 de diciembre de 2026 a las 6:00 a. m. |

## 2. Qué reutilicé de mi trabajo del año

| Artefacto de este producto | Archivo de origen (ruta) | Cómo lo reutilicé |
|---|---|---|
| Diagrama de arquitectura y despliegue | `06-architecture/04-evidence-learning/G2-P1-fotocopiadora-syp/diagramas/A6-despliegue.drawio` | Lo ajusté: correo por API externa (Amazon SES en la v1.0, Brevo en la v1.1), pasarela en fase 2, dominio con costo y rubro del presupuesto en cada nodo |
| Riesgos | `03-execute/18-week/02-optional-activity/Plan de contingencia.png` | Base para la matriz de 6 riesgos con valor esperado |
| Presentación | `03-execute/14-week/02-optional-activity/SIGEV_Presentacion.pptx` (estructura de pitch) | Seguí el orden problema → beneficio → solución → costo → plazo |
| Esfuerzo y costos | Hoja A6 del Producto 1 | Horas PERT y precios trasladados al presupuesto |

## 3. Qué ajusté o construí desde cero

| Artefacto | Qué cambié o construí | Por qué |
|---|---|---|
| B1 Comparativo | 2 categorías × 3 alternativas reales, matriz de 5 criterios (100 %), TCO a 36 meses | C1 |
| B2 Presupuesto | Hoja con fórmulas: 6 categorías, directos e indirectos, únicos y recurrentes, contingencia = suma de valores esperados, margen e IVA, columna de nodo del diagrama, flujo a 36 meses | C2 |
| B3 Propuesta v1.0 | 12 secciones, diagrama ajustado, EDT de 11 tareas con ruta crítica, 6 riesgos | C3 |
| B4 Presentación | 10 diapositivas con propósito de negociación (ideal, mínima, MAAN) y 4 objeciones | C4 |
| B6 Contrato, términos de referencia y ANS | 14 elementos de contrato, 8 términos de referencia, ANS de 4 métricas | C7 |
| B5 Acta de validación | Validación asíncrona por WhatsApp: las sugerencias son las palabras textuales de la contraparte; cada una con clasificación, requisito verificable, justificación, prioridad y efecto en costo y plazo | C5 |
| B7 Propuesta v1.1 y control de cambios | 9 cambios (C0 a C8) con su efecto en costo, plazo y riesgo, propagados a B2, B6 y A5 | C6 |

## 4. Enlaces a los entregables

- [x] B1. Análisis comparativo de proveedores: [B1-comparativo-proveedores.md](B1-comparativo-proveedores.md) · [hoja](B1-comparativo-proveedores.xlsx)
- [x] B2. Presupuesto de software y hardware: [B2-presupuesto.xlsx](B2-presupuesto.xlsx)
- [x] B3. Propuesta técnica versión 1.0: [B3-propuesta-tecnica-v1.0.md](B3-propuesta-tecnica-v1.0.md) · diagrama [drawio](diagramas/arquitectura-despliegue-propuesta.drawio) · versión 1.1: [B3-propuesta-tecnica-v1.1.md](B3-propuesta-tecnica-v1.1.md) · diagrama [drawio v1.1](diagramas/arquitectura-despliegue-propuesta-v1.1.drawio)
- [x] B4. Presentación a la contraparte: [B4-presentacion.md](B4-presentacion.md)
- [x] B5. Acta de validación: [B5-acta-validacion.md](B5-acta-validacion.md) — por WhatsApp con la gerencia de SyP el 2026-12-04: 8 sugerencias (4 aceptadas, 3 negociadas, 1 rechazada) y 4 parámetros ajustados; resumen confirmado por escrito por la contraparte el 2026-12-04
- [x] B6. Lista para contrato, términos de referencia y ANS: [B6-contrato-tdr-ans.md](B6-contrato-tdr-ans.md)
- [x] B7. Propuesta ajustada v1.1 con control de cambios: [B7-control-cambios.md](B7-control-cambios.md) · [B3 v1.1](B3-propuesta-tecnica-v1.1.md) — cambios C0 (Brevo), C1 (catálogo sin precios y pedido por WhatsApp) y C2 a C8 (ajustes del acta B5)

## 5. Autoevaluación de mínimos

| Mínimo | Mi conteo |
|---|---|
| Alternativas por categoría / criterios que suman 100 % | 3 y 3 / sí |
| Riesgos en la matriz / tareas de la EDT | 6 / 11 con duración y predecesoras |
| Sugerencias clasificadas / ajustes de parámetros | 8 (4 aceptadas, 3 negociadas, 1 rechazada con argumento técnico) / 4 (P1 a P4) |
| Fecha del acta de validación | 2026-12-04 (respuesta escrita de la contraparte por WhatsApp) |
| Mis hojas de cálculo usan fórmulas | sí |

## 6. Historial de trabajo

| Fecha | Qué hice ese día | Commits |
|---|---|---|
| 2026-11-26 | Comparativo, presupuesto, propuesta v1.0, presentación, contrato, términos de referencia y ANS | (ver historial de la carpeta) |
| 2026-12-01 | Variante A justificada; precio de Brevo verificado en el navegador: el comparativo de correo recomienda ahora Brevo gratuito y el presupuesto se ajustó | (ver historial de la carpeta) |
| 2026-12-04 | Propuesta v1.1 con el cambio C0 (Brevo) en el texto, las cifras y un diagrama de despliegue v1.1; cambio C1: la v1.1 ya no promete precios públicos ni cobro en línea, igual que A3 y la web; TR-5 de B6 con la cifra de la v1.1; control de cambios con el efecto en costo, plazo y riesgo | (ver historial de la carpeta) |
| 2026-12-04 | Validación por WhatsApp con la gerencia de SyP: acta B5 con 8 sugerencias clasificadas y 4 parámetros ajustados; ajustes propagados a la v1.1 (C2 a C8), al presupuesto B2, a B6 (contrato, términos de referencia y ANS) y a A5 del Producto 1 | (ver historial de la carpeta) |

## 7. Fuentes consultadas

| Fuente (nombre y enlace) | Fecha de consulta | Para qué la usé |
|---|---|---|
| [Render pricing](https://render.com/pricing) | 2026-11-26 | Comparativo y presupuesto |
| [Railway pricing](https://railway.com/pricing) | 2026-11-26 | Comparativo |
| [DigitalOcean Droplets pricing](https://www.digitalocean.com/pricing/droplets) | 2026-11-26 | Comparativo |
| [Amazon SES pricing](https://aws.amazon.com/ses/pricing/) | 2026-11-26 | Comparativo y presupuesto |
| [Twilio SendGrid pricing](https://www.twilio.com/en-us/products/email-api/pricing) | 2026-11-26 | Comparativo |
| [Brevo pricing](https://www.brevo.com/pricing/) | 2026-12-01 | Comparativo y presupuesto (plan gratuito: 300 correos/día) |
| [Render · Persistent disks](https://render.com/docs/disks) | 2026-12-04 | Con disco persistente: una sola instancia y unos segundos sin servicio en cada despliegue (argumento de S2 y P4 en el acta B5) |

## 8. Uso de herramientas de IA (declaración)

| Herramienta | Para qué la usé | Qué parte del producto | Cómo verifiqué el resultado |
|---|---|---|---|
| Claude (Anthropic) en Claude Code | Consultar las páginas de precios, armar las hojas con fórmulas, calcular la ruta crítica, proponer la redacción de la propuesta, la presentación y el ANS, aplicar los cambios C0 y C1 en la v1.1, ordenar en el acta B5 la respuesta escrita de la contraparte (sus sugerencias se copiaron textuales; no se inventó ninguna), calcular el efecto de cada ajuste y propagarlo | B1 a B7 | Precios tomados de las páginas oficiales con fecha; revisé que las cifras de la propuesta, la presentación y el presupuesto coincidan. Las sugerencias del acta B5 son las palabras de la contraparte en su respuesta por WhatsApp del 2026-12-04; la clasificación y los ajustes los revisé uno por uno y recalculé las cifras nuevas en la hoja B2 |

## 9. Declaración de autoría

Declaro que este producto es de mi autoría, que lo elaboré reutilizando y ajustando el trabajo que realicé durante el año, que las fuentes están citadas, que los usos de IA están declarados arriba y que puedo explicar cada decisión y cada cálculo en la verificación oral del sábado 5 de diciembre de 2026. El caso es el del proyecto de equipo *Fotocopiadora-SyP*; las decisiones, cálculos y redacción de esta carpeta son míos.

Declaro además que no incluí datos personales reales ni documentos reales de terceros en este repositorio público.

Usuario de GitHub: `Kevin81A` · Fecha: 2026-12-04
