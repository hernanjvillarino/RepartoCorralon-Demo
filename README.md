# RepartoCorralon-Demo

Demo interactiva de la plataforma de reparto para corralones de materiales (Del Viso y Pilar, zona norte).
Todo está en un solo archivo: `index.html`. Se abre en el navegador y no necesita servidor.

- Arranca en **Hacer un pedido**: el cliente elige materiales y cantidades, la obra, la franja, la descarga y el pago, y el pedido entra al panel del corralón (Pedidos › Mañana), donde se programan los recorridos del día siguiente.
- Después, **Ver el reparto en vivo**: una vista a la vez entre panel del corralón, app del cliente (con "Pedir más" y saldo de pallets y bolsones) y app del chofer. Arranca a ×30 y se puede acelerar.
- Pensada también para el celular: el reparto en vivo no traba el desplazamiento y los mapas no capturan el dedo (se usan los botones + y − o el pellizco).
- Materiales con sus unidades reales: cemento y cal en bolsas, arena y piedra en bolsón de 1 m³ o a granel, ladrillo hueco por pallet, hierro por barra de 12 m y tosca por m³.
- Dos camiones: el Camión 03 con hidrogrúa (pallets, bolsones y bolsas, con la carga a bordo en toneladas) y el Camión 01 volcador, que hace una entrega de áridos a granel por viaje y vuelve al corralón a cargar.
- Panel con módulos navegables: operación en vivo, pedidos, clientes, flota y recorridos, pallets y bolsones, reportes y ajustes.
- Mapa real (fondo de Esri World Street Map sobre datos de OpenStreetMap, Leaflet embebido). Las direcciones se ajustan a calles reales de Del Viso y Pilar
  y los recorridos siguen las calles con el servicio público de OSRM. Si ese servicio no responde, la demo sigue funcionando con trazos rectos.

Corralón El Hornero, los clientes, pedidos y montos son ficticios.
