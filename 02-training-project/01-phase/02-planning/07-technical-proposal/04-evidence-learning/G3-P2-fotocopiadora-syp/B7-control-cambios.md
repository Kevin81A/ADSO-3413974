# B7 · Propuesta ajustada y control de cambios

| Versión | Fecha | Autor | Cambios | Archivo |
|---|---|---|---|---|
| 1.0 | 2026-11-26 | `Kevin81A` | Versión inicial presentada a la contraparte | [B3-propuesta-tecnica-v1.0.md](B3-propuesta-tecnica-v1.0.md) |
| 1.1 | 2026-12-04 | `Kevin81A` | Cambio C0 aplicado en el texto (§1, §4 y §8), en las cifras y en el diagrama de despliegue (archivo `-v1.1`). Cambio C1 aplicado en §1, §2, §3 y §6 (T6). Los ajustes del acta B5 (C2 en adelante) se registran en esta misma versión cuando se haga la reunión de validación | [B3-propuesta-tecnica-v1.1.md](B3-propuesta-tecnica-v1.1.md) · [diagrama v1.1](diagramas/arquitectura-despliegue-propuesta-v1.1.drawio) |

## Lista de cambios de la versión 1.1

> C0 y C1 ya están aplicados y no vienen del acta. C2 en adelante se llenan con los ajustes reales del acta B5. Cada cambio debe aparecer también en el presupuesto (B2) y, si toca la disponibilidad, los tiempos o el soporte, en el ANS (B6).

| # | Sección de la propuesta | Cambio | Origen (sugerencia del acta) | ¿Actualizado en B2? | ¿Actualizado en B6 (ANS)? |
|---|---|---|---|---|---|
| C0 | §1 (resumen), §4 (arquitectura, tabla de nodos y diagrama) y §8 (costos) | Correo transaccional: Amazon SES → **Brevo plan gratuito**. Efecto en cifras: costo del año 1 $26.598.798 → $26.595.687 (−$3.111 = 12 × USD 0,06 × 4.000 × 1,08); precio con IVA $39.565.711 → $39.561.085 (−$4.626); plazo y riesgo sin cambio | No viene del acta: verificación de precios del 2026-12-01 (ver [B1](B1-comparativo-proveedores.md)) | Sí (fila 8, $0) | No aplica (el ANS no depende del proveedor de correo) |
| C1 | §1 (resumen), §2 (necesidad), §3 (alcance) y §6 (nombre de T6) | El catálogo **no muestra precios** y la venta no se cobra en línea: el checkout captura el pedido, lo envía por WhatsApp a ventas, y ventas responde con la cotización (precio total con IVA y condiciones) y acuerda el pago por transferencia o contraentrega. Requisito verificable: ninguna página pública muestra precios y el botón del carrito abre WhatsApp de ventas con la lista de productos y cantidades. Efecto: costo $0 y plazo 0 (el módulo de checkout se conserva para capturar el pedido; T6 sigue con 10 días); riesgo: R1 (cambio de método de pago o pasarela) deja de afectar la fase 1, pero conserva su reserva porque la pasarela sigue prevista en la fase 2. Coincide con el referente de la Ley 1480 de A3 | No viene del acta: pedido real de la empresa del 2026-11-28, ya aplicado en la web y registrado en [A3](../G3-P1-fotocopiadora-syp/A3-referentes-tecnicos.md) | No cambia (costo $0) | No aplica (TR-3 ya figura como parcial: sin pago en línea en la fase 1) |
| C2 | | | S? | | |
| C3 | | | S? | | |
