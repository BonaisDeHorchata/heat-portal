# HEAT · Código fuente

Tienda en línea de prototipo (Mercadotecnia G5C, Equipo 5, ITH). Es un sitio estático: HTML, CSS y JavaScript, sin dependencias ni paso de compilación.

## Enlaces de entrega

- **Portal publicado:** https://startling-syrniki-c6484d.netlify.app/
- **Repositorio:** https://github.com/BonaisDeHorchata/heat-portal/tree/main/heat-rediseno%20(2)

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Página principal: tienda, carrito, pedido en 4 pasos, cuenta, seguimiento y chatbot. |
| `zona-docente.html` | Documentación comercial, indicadores, instrucciones para el agente de IA y registro de pedidos (vista de la empresa). |
| `politicas.html` | Privacidad, términos, entregas, devoluciones y garantías. |
| `productos.json`, `llms.txt` | Catálogo y guía de uso para agentes de IA. |
| `img/` | Imágenes de producto y logo. |

## Cómo ejecutarlo

1. **Directo:** abrir `index.html` en el navegador.
2. **Servidor local (recomendado):** en la carpeta del proyecto, `python3 -m http.server 8000` y abrir `http://localhost:8000`.
3. **Publicado:** arrastrar la carpeta a Netlify Drop (app.netlify.com/drop). El formulario `pedido-heat` queda activo y recibe una copia de cada pedido.

## Cómo probar un pedido

Datos de prueba, sin pagos reales ni datos personales:

- Nombre: Cliente de Prueba · Correo: prueba@ejemplo.com · Teléfono: 6620000000
- Dirección: Calle de Prueba 123, Colonia Centro, Hermosillo, Sonora
- Tarjeta de prueba: 4242 4242 4242 4242, vence 12/30, CVV 123 (botón "Usar tarjeta de prueba")

Pasos: agregar productos, abrir "Mi pedido", llenar entrega y pago, "Confirmar pedido" y anotar el folio.

## Cómo verificar el pedido

- **Cliente:** sección Seguimiento de `index.html` (folio y correo).
- **Empresa:** sección "Registro de pedidos" de `zona-docente.html`; ahí también se puede avanzar el estado.
- **Netlify:** formulario `pedido-heat` en el panel del sitio.

El registro de pedidos y las cuentas se guardan en el navegador (`localStorage`); por eso se verifica en el mismo navegador donde se hizo el pedido. No se procesan pagos ni se guarda el número de tarjeta.
