# B1 · Análisis comparativo de proveedores

Hoja con fórmulas: [B1-comparativo-proveedores.xlsx](B1-comparativo-proveedores.xlsx) (pestañas de matriz, TCO y evidencia). Todas las alternativas se comparan contra las **mismas fichas del Producto 1** y la misma cantidad: FT-HW-01 (1 vCPU, 2 GB RAM, 2 GB de disco persistente, ≥ 8 GB/mes de transferencia) y FT-SW-02 (≥ 1.000 correos/mes, TLS, SPF/DKIM). Precios consultados el **2026-11-26**, TRM 4.000, tarifa de 35.000 COP/h.

## Categoría 1 · Servidor de aplicación (FT-HW-01)

| Criterio | Peso | Render | Railway Hobby | DigitalOcean Droplet 2 GB |
|---|---|---|---|---|
| Costo total a 36 meses (TCO) | 30 % | 4 | 3 | 5 |
| Esfuerzo de operación (servicio administrado) | 25 % | 5 | 5 | 2 |
| Disponibilidad y reinicio automático | 20 % | 4 | 4 | 3 |
| Despliegue directo desde GitHub | 15 % | 5 | 5 | 2 |
| Disco persistente y respaldo | 10 % | 4 | 3 | 3 |
| **Puntaje ponderado (1 a 5)** | **100 %** | **4,40** | **4,00** | **3,20** |

**Justificación de los puntajes:** DigitalOcean tiene la infraestructura más barata (USD 12/mes), pero es un servidor autogestionado: hay que instalar y parchear el sistema, configurar TLS y el reinicio, y eso se cobra en horas (3 h/mes). Render y Railway despliegan desde GitHub con TLS gestionado. Render tiene precio fijo por instancia; en Railway el costo depende del consumo y para 2 GB de RAM resulta mayor.

**TCO a 36 meses (fórmulas en la hoja):**

| Rubro | Render (recomendado) | Railway (mejor descartado) |
|---|---|---|
| Infraestructura mensual | USD 25,50 (cómputo 25 + disco 2 × 0,25) | USD 40,30 (fee 5 + CPU 20 + RAM 2 × 10 + volumen 0,30 − crédito 5) |
| Infraestructura 36 meses | $3.672.000 | $5.803.200 |
| Configuración inicial (4 h) | $140.000 | $140.000 |
| Operación (0,5 h/mes × 36) | $630.000 | $630.000 |
| **TCO 36 meses** | **$4.442.000** | **$6.573.200** |

DigitalOcean: TCO $6.068.000 (infraestructura $1.728.000 + configuración de 16 h + operación de 3 h/mes).

**Recomendación:** **Render**. Tiene el menor TCO entre las opciones administradas y el mejor puntaje. Se descarta Railway porque, con el mismo servicio, su costo por consumo es 48 % mayor. Se descarta DigitalOcean porque su bajo precio se pierde en horas de administración y exige conocimientos de servidores que el equipo y el cliente no quieren asumir.

## Categoría 2 · Correo transaccional (FT-SW-02)

| Criterio | Peso | Amazon SES | Twilio SendGrid Essentials | Brevo (gratuito) |
|---|---|---|---|---|
| Costo total a 36 meses (TCO) | 30 % | 5 | 2 | 5 |
| Facilidad de integración con la API | 20 % | 3 | 5 | 4 |
| Entregabilidad y reputación | 20 % | 5 | 5 | 4 |
| Soporte en español / documentación | 15 % | 3 | 4 | 4 |
| Límite de envíos frente a la demanda (≈ 600/mes) | 15 % | 4 | 5 | 5 |
| **Puntaje ponderado (1 a 5)** | **100 %** | **4,15** | **3,95** | **4,45** |

**TCO a 36 meses:** Brevo plan gratuito (recomendado) = USD 0/mes + 4 h de configuración (dominio, SPF, DKIM y DMARC) × $35.000 = **$140.000** · Amazon SES (mejor descartado) = USD 0,06/mes × 36 × 4.000 + 6 h de configuración (incluye pedir la salida del *sandbox*) = **$218.640** · SendGrid = USD 19,95/mes × 36 × 4.000 + 3 h = **$2.977.800**.

**Recomendación (ajustada el 2026-12-01):** **Brevo, plan gratuito**. El 2026-11-26 su precio quedó pendiente porque la página no se pudo leer; el 2026-12-01 se verificó en el navegador: el plan gratuito envía **hasta 300 correos al día** (≈ 9.000 al mes), incluye correo transaccional por API y SMTP, y no cobra. Eso cubre de sobra los ≈ 600 correos/mes de SyP Web (≈ 20 al día) y la ficha FT-SW-02 (≥ 1.000/mes). Con el dato verificado, el TCO de Brevo pasa a 5 y su límite de envíos a 5, y su puntaje (4,45) supera al de Amazon SES (4,15); en TCO los dos sacan 5 porque la diferencia a 36 meses es de unos $79.000. Se descarta SES porque, aunque cuesta centavos, exige más configuración (salida del *sandbox* de AWS) y soporte solo en inglés. Se descarta SendGrid por su tarifa fija. **Condición a vigilar:** si algún día se superan 300 correos en un día, se pasa al plan Starter (USD 9/mes, desde 5.000 correos/mes, sin el logo de Brevo); ese costo queda como riesgo y no como gasto fijo. El cambio de proveedor se registra en el [control de cambios](B7-control-cambios.md).

## Evidencia

| Alternativa | Fuente | Fecha |
|---|---|---|
| Render | https://render.com/pricing | 2026-11-26 |
| Railway | https://railway.com/pricing | 2026-11-26 |
| DigitalOcean | https://www.digitalocean.com/pricing/droplets | 2026-11-26 |
| Amazon SES | https://aws.amazon.com/ses/pricing/ | 2026-11-26 |
| Twilio SendGrid | https://www.twilio.com/en-us/products/email-api/pricing | 2026-11-26 |
| Brevo | https://www.brevo.com/pricing/ | 2026-12-01 |
