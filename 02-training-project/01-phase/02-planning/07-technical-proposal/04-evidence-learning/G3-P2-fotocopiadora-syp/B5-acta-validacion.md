# B5 · Acta de validación con la contraparte

Validación **asíncrona por WhatsApp**. La contraparte no tenía tiempo para una reunión, así que el autor le envió un resumen escrito de la propuesta con 5 preguntas, y la contraparte respondió por escrito el 2026-12-04. La primera columna de la tabla de sugerencias copia **sus palabras textuales**. La clasificación, el requisito verificable y los efectos los propone el autor; al final se le envió un resumen de esas decisiones, y la contraparte lo confirmó por escrito. El chat queda como respaldo; aquí no se anotan nombres ni números de teléfono.

## Datos de la reunión

| Campo | Valor |
|---|---|
| Fecha | 2026-12-04 |
| Medio | WhatsApp (mensajes escritos; validación asíncrona) |
| Participantes | `Kevin81A` (autor) · contraparte: gerencia de Fotocopiadoras SyP (jefatura directa del autor), en el rol de cliente |
| Documentos presentados | Resumen escrito de la propuesta v1.1 antes del acta: alcance (tienda, pedidos por WhatsApp, servicio técnico con seguimiento y panel administrativo), precio $39.561.085 con IVA, pago 30 % · 30 % · 40 %, operación de unos $5,1 M al año desde el año 2, plazo de unas 8 semanas, disponibilidad 99,0 % y soporte de lunes a sábado de 8:00 a 18:00 con respuesta en 4 h |
| Preguntas hechas | 1) ¿La página muestra precios? 2) ¿Le sirve el 99 % de disponibilidad (unas 7 h de caída al mes)? 3) ¿Le sirve el soporte de lunes a sábado con respuesta en 4 h, o lo necesita los domingos o más rápido? 4) ¿Qué opina del precio y de la forma de pago? 5) ¿Quiere pedir algo más, como pago con tarjeta, factura electrónica o una app? |
| Confirmación escrita de la contraparte | **Confirmada** por escrito por WhatsApp el 2026-12-04: la contraparte confirmó, sin cambios, el resumen de la última sección |

## Sugerencias y objeciones

| # | Sugerencia u objeción (en palabras de la contraparte) | Requisito verificable en que se convierte | Clasificación | Justificación | Prioridad | Efecto en costo | Efecto en plazo |
|---|---|---|---|---|---|---|---|
| S1 | «Precios no. Cada cliente tiene su precio según el contrato, y si los publico, la competencia los ve y me llaman a reclamar los que pagan más. Que la gente vea el producto y le dé a un botón para pedir cotización por WhatsApp.» | Ninguna página pública muestra precios. Cada producto tiene un botón «Cotizar por WhatsApp» que abre el chat de ventas con el nombre del producto, y el carrito envía la lista de productos y cantidades por WhatsApp | **Aceptada** | Coincide con el pedido de la empresa del 2026-11-28, que ya estaba aplicado en la web y en la v1.1 (cambio C1). El acta lo ratifica | Alta | $0 (ya incluido en C1) | 0 días |
| S2 | «Lo del 99 % no lo entiendo bien. ¿7 horas caída? Eso es mucho. Si se cae un lunes por la mañana, que es cuando los colegios hacen pedidos, pierdo plata. Yo quiero que no se caiga nunca.» | Disponibilidad ≥ 99,0 % mensual, medida por el monitor externo cada 5 min (se mantiene). Mantenimientos y despliegues solo entre 22:00 y 5:00, nunca en horario del local (P4). Respuesta a incidentes críticos ≤ 2 h (P2). RTO 4 h | **Negociada** | Ningún sistema garantiza el 100 %. Subir a 99,5 % (3,65 h al mes) o a 99,9 % (43,8 min) exige 2 instancias y una base de datos gestionada. Con SQLite en un disco persistente, Render no deja escalar a más de una instancia, y cada despliegue deja el sitio sin servicio unos segundos ([documentación de discos de Render](https://render.com/docs/disks), consultada el 2026-12-04). Sería otra arquitectura, con más costo y más plazo. Se atiende el interés real de la contraparte, que es no perder pedidos el lunes en la mañana: los mantenimientos pasan a la noche, la respuesta baja a 2 h y los pedidos siguen entrando por WhatsApp aunque la página falle | Alta | +$840.000 directos al año por P2 (P4 cuesta $0) | 0 días |
| S3 | «El domingo ya se lo dije, eso queda.» | Soporte también los domingos de 8:00 a 13:00 (horario propuesto en el resumen y confirmado por la contraparte), con la misma respuesta ≤ 2 h (P1) | **Aceptada** | La contraparte ya le había pedido al autor el soporte dominical y lo ratifica. El equipo lo cubre con 4 h de soporte adicionales al mes | Media | +$1.680.000 directos al año (P1) | 0 días |
| S4 | «Si se dañan los datos, no quiero perder los pedidos de todo un día. Un día entero es mucho.» | RPO ≤ 1 h: copia de la base cada hora (más la diaria de las 02:00) en almacenamiento de otra región, con prueba de restauración mensual (P3) | **Aceptada** | Con una copia por hora se pierde como máximo 1 h de pedidos, y esos pedidos también quedan en el chat de WhatsApp de ventas. Las copias (48 horarias + 30 diarias ≈ 1,2 GB) caben en el supuesto de menos de 5 GB del almacenamiento de respaldo, así que su costo no cambia. Un RPO de 0 exigiría replicación síncrona con una base gestionada, es decir, otra arquitectura | Alta | $0 directo; la contingencia baja $150.000 porque baja el impacto de R4 | 0 días (se configura dentro de T10) |
| S5 | «El precio está alto pero lo entiendo. Lo que no me gusta es pagar el 30 % apenas firme sin ver nada. Prefiero 20 % al firmar y el resto repartido.» | Forma de pago: 20 % a la firma · 20 % en H2 (diseño aprobado, día 11) · 30 % en H3 (tienda funcional en pruebas, día 31) · 30 % en H5 (entrega, día 40) | **Aceptada** | Después del primero, cada pago llega cuando la contraparte ya vio un resultado: el diseño, la tienda en pruebas o la entrega. El equipo financia más trabajo antes de cobrar, pero el pago de H2 llega en el día 11 | Media | $0 | 0 días |
| S6 | «Quiero que me paguen con tarjeta desde el primer día.» | Desde la puesta en producción, ventas puede cobrar con tarjeta con un link de pago que genera en el panel de la pasarela y envía por WhatsApp junto con la cotización. El cobro integrado al checkout queda en la fase 2 | **Negociada** | Como los precios no se publican (S1), el checkout no tiene un valor fijo que cobrar: el valor sale de la cotización. Las pasarelas colombianas generan links de pago desde su panel, así que se puede cobrar con tarjeta sin desarrollo. La empresa abre su cuenta en la pasarela (con su RUT y su cuenta bancaria) y paga la comisión por transacción, que ya estaba excluida. Cómo generar el link se enseña dentro de la capacitación de 6 h | Alta | $0 | 0 días |
| S7 | «Que salga la factura electrónica de la DIAN automática.» | No se convierte en requisito de esta versión | **Rechazada** | Para emitir factura electrónica, la empresa tiene que estar habilitada ante la DIAN como facturador electrónico, con resolución de numeración, certificado de firma digital y un proveedor tecnológico (o la solución gratuita de la DIAN). Además, cada factura se valida ante la DIAN antes de entregarse: XML en formato UBL 2.1, firma digital y CUFE. Los trámites le corresponden a la empresa, y la integración es un proyecto aparte: estimación PERT de 103,3 h (O 60 · M 100 · P 160), unos 10 días hábiles más y +$5.810.175 en el precio con IVA. Con eso el precio supera los $45.000.000, que es el tope de la variante A. El valor final de cada venta sale de la cotización por WhatsApp, así que la factura se emite después, con el sistema con que la empresa factura hoy. Se propone como proyecto aparte (TR-7 sigue en «No cumple») | Baja en esta versión | $0 (se evitan +$3.616.667 directos) | 0 días (se evitan unos 10) |
| S8 | «Que esté en la Play Store como app, porque mis clientes buscan ahí.» | Fase 1: la web se instala en el celular como app desde el navegador (tiene manifiesto y service worker; se verifica con «Instalar app» en Chrome para Android). Fase 2: publicar en Google Play esa misma web empaquetada como app, sin app nativa | **Negociada** | Una app nativa sería otro desarrollo completo, y ya estaba excluida. Empaquetar la web para Google Play es poco trabajo, pero la cuenta de desarrollador debe quedar a nombre de la empresa, Google verifica su identidad y revisa la app antes de publicarla. Esos tiempos no dependen del equipo y podrían mover la entrega, por eso la publicación queda en la fase 2, con su costo estimado | Media | $0 en la fase 1. Fase 2: unos $520.000 directos (cuenta de Google Play de USD 25 de pago único = $100.000, más unas 12 h × $35.000) | 0 días en la fase 1 |

Resultado: 8 sugerencias, de las cuales 4 son aceptadas (S1, S3, S4 y S5), 3 negociadas (S2, S6 y S8) y 1 rechazada con argumento técnico (S7).

## Ajuste de parámetros técnicos

| # | Parámetro técnico | Antes (v1.0) | Después (v1.1) | Motivo (sugerencia que lo origina) | Impacto en costo | Impacto en plazo | Impacto en riesgo |
|---|---|---|---|---|---|---|---|
| P1 | Horario de soporte (ANS-3) | Lunes a sábado, 8:00 a 18:00 | Lunes a sábado, 8:00 a 18:00, **y domingo, 8:00 a 13:00** | S3 | +4 h de soporte al mes: 48 h × $35.000 = **+$1.680.000** directos al año (fila 12 de B2), que suben el precio con IVA en $2.698.920 (× 1,08 ÷ 0,8 × 1,19) | 0 días (el soporte empieza después de la entrega) | Baja el riesgo de que una caída del fin de semana quede sin atender. Sube la carga del equipo de 2 personas (R6), que se mitiga con la documentación |
| P2 | Respuesta a incidentes críticos (ANS-3) | ≤ 4 h hábiles | **≤ 2 h** dentro del horario de soporte | S2 | +2 h de reserva al mes: 24 h × $35.000 = **+$840.000** directos al año, que suben el precio con IVA en $1.349.460 | 0 días | El sitio pasa menos tiempo caído. Sube la probabilidad de pagar la compensación del ANS (5 % por caso fuera de plazo), que se controla con el monitor y sus alertas cada 5 min |
| P3 | RPO (ANS-4 y A5 #7) | 24 h (copia diaria a las 02:00) | **1 h** (copia cada hora, más la diaria de las 02:00) | S4 | $0 en la nube: las copias siguen dentro del supuesto de menos de 5 GB (la fila 9 no cambia). La contingencia baja **$150.000**, lo que baja el precio con IVA en $223.125 | 0 días (se configura en T10) | R4 (pérdida de datos): el impacto baja de $6.000.000 a $3.000.000 y el valor esperado de $300.000 a $150.000 |
| P4 | Ventana de mantenimiento (ANS-1) | Avisada con 48 h, máximo 4 h al mes, a cualquier hora | Avisada con 48 h, máximo 4 h al mes, **solo entre 22:00 y 5:00** (incluye los despliegues) | S2 | $0 | 0 días | Las paradas planeadas ya no caen en horario de pedidos, como el lunes en la mañana. Los despliegues, que con disco persistente dejan el sitio sin servicio unos segundos, también pasan a la noche |

## Efecto en las cifras (B2)

| Concepto | v1.1 antes del acta | v1.1 después del acta |
|---|---|---|
| Subtotal (directos + indirectos del 8 %) | 23.710.687 | 26.432.287 |
| Contingencia | 2.885.000 (12,2 %) | 2.735.000 (10,3 %) |
| Costo total del año 1 | 26.595.687 | 29.167.287 |
| Precio antes de IVA | 33.244.609 | 36.459.109 |
| **Precio con IVA** | 39.561.085 | **43.386.340** (+3.825.255; cabe en el tope de $45.000.000) |
| Operación anual desde el año 2 | ≈ 5.116.867 | ≈ 7.838.467 |
| Plazo | 40 días hábiles | 40 días hábiles |

Otra observación de la contraparte, sin cambio en el alcance: «El precio está alto pero lo entiendo». En el resumen se le muestra cuánto pesa el ajuste más caro: sin el soporte de los domingos, el precio con IVA sería $40.687.420.

## Resumen enviado a la contraparte para su confirmación

Respuesta de la contraparte: lo confirmó por escrito, sin cambios (WhatsApp, 2026-12-04).

1. **Precios:** la página no muestra precios; cada producto tiene un botón para pedir cotización por WhatsApp.
2. **Caídas:** se mantiene el 99 %, porque ninguna página está arriba el 100 %. Los mantenimientos se hacen solo de noche (10:00 p. m. a 5:00 a. m.), y si la página se cae, la respuesta llega en máximo 2 horas (antes 4). Los pedidos siguen entrando por WhatsApp.
3. **Domingo:** el soporte también cubre los domingos de 8:00 a. m. a 1:00 p. m.
4. **Datos:** copia de seguridad cada hora; si algo se daña, se pierde como máximo 1 hora.
5. **Pago:** 20 % al firmar, 20 % al aprobar el diseño, 30 % con la tienda funcionando en pruebas y 30 % en la entrega.
6. **Tarjeta:** desde el primer día, con un link de pago que ventas envía por WhatsApp con la cotización. El cobro automático dentro de la página queda para la fase 2.
7. **Factura electrónica DIAN:** no entra en este proyecto, porque exige la habilitación de la empresa ante la DIAN y una integración aparte que pasaría el precio del tope.
8. **Play Store:** la página ya se instala en el celular como app; la publicación en Play Store queda para la fase 2.
9. **Precio:** $43.386.340 con IVA (antes $39.561.085) y operación desde el año 2 de unos $7,8 M al año (antes $5,1 M).

Después de esta acta se actualizaron B2 (presupuesto), B6 (contrato y ANS), la versión 1.1 de la propuesta con su control de cambios (B7, cambios C2 a C8) y A5 del Producto 1 (RPO).
