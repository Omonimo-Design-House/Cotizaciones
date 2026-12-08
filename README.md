# Cotizaciones · Omónimo

Cada cotización es una carpeta con su propio `index.html` y se publica con GitHub Pages en
`https://omonimo-design-house.github.io/Cotizaciones/<carpeta>/`.

Nombre de carpeta: `cliente-servicio-AAAA-MM` (ej. `lauratat-branding-2026-12`).

## Nueva cotización de branding
1. Copiar `_plantilla-branding/` a una carpeta nueva.
2. Editar solo el bloque `window.COTIZACION` al inicio de `index.html`: cliente, fecha, descuento (0 para quitarlo), tasa USD, y por plan: precio, duración, fases del cronograma (semana inicio/fin), entregables con su semana de pago y el entregable de "mitad" para la opción de 3 pagos.
3. Commit a `main`. La página queda publicada en un minuto.

La raíz no lista las cotizaciones, para que un cliente no vea las de otros.

## Formas de pago del simulador
- 2 pagos: 50% al iniciar y 50% con la entrega de la identidad gráfica.
- 3 pagos: inicio, mitad (Benchmarking, o Naming si el plan no tiene benchmarking) y entrega de la marca.
- Por entregable: un pago igual con la firma y con cada entregable.

## Estructura de la página
Portada, introducción, paso a paso, inversión (tres planes en tarjetas) con el simulador como parte del mismo capítulo, cronograma con los pagos marcados, aviso y cierre. El menú flotante tiene Paso a paso, Inversión y Cronograma. Los pagos se nombran por entregable ("Al entregar el Naming"), no por semana.
