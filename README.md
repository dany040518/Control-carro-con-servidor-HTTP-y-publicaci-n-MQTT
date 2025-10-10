# Control-carro-con-servidor-HTTP-y-publicaci-n-MQTT
Proyecto de control de carro con ESP32 mediante peticiones HTTP. Permite enviar comandos de movimiento con velocidad y duración, incluye endpoint de estado y conexión a servidor MQTT para publicar instrucciones y cliente IP. Documentación y ejemplos en Postman.

## Integrantes de trabajo
- Danna Alejandra Sanchez Monsalve

## Funcionalidades principales
- Control del carro mediante peticiones HTTP (`/move`).
- Publicación automática de los comandos recibidos en un servidor MQTT.
- Almacenamiento de credenciales WiFi en memoria persistente (NVS).
- Portal cautivo (modo AP) para configuración de red.
- Endpoint `/status` para verificar la conexión y estado general del sistema.

## Explicación breve del código
- **WiFi.h:** administra la conexión en modo STA o AP.
- **WebServer.h:** gestiona el servidor HTTP y las rutas.
- **DNSServer.h:** implementa el portal cautivo para configurar WiFi.
- **Preferences.h:** guarda SSID y contraseña de manera persistente.
- **PubSubClient.h:** maneja la comunicación MQTT con el broker.
- **ArduinoJson.h:** procesa las peticiones JSON entrantes.

### Flujo del sistema:
1. Verifica si hay credenciales WiFi guardadas.
2. Si las hay, intenta conectarse a la red.
3. Si falla, levanta el modo AP (`ESP32_Config`) y muestra una interfaz de configuración.
4. Una vez conectado, inicia el servidor HTTP y el cliente MQTT.
5. Escucha peticiones en `/move` y publica las instrucciones en MQTT.

## Endpoints HTTP

### `GET /status`
Devuelve el estado actual de la conexión WiFi.

**Ejemplo de respuesta:**
```json
{
  "connected": true,
  "ssid": "MiRed",
  "ip": "192.168.1.204"
}
