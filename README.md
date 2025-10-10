# Control-carro-con-servidor-HTTP-y-publicacion-MQTT
Proyecto de control de carro con ESP32 mediante peticiones HTTP. Permite enviar comandos de movimiento con velocidad y duración, incluye endpoint de estado y conexión a servidor MQTT para publicar instrucciones y cliente IP. Documentación y ejemplos en Postman.

## Integrantes de trabajo
- Danna Alejandra Sanchez Monsalve

## Funcionalidades principales
- Control del carro mediante peticiones HTTP (`/move`).
- Publicación automática de los comandos recibidos en un servidor MQTT.
- Almacenamiento de credenciales WiFi en memoria persistente (NVS).
- Portal cautivo (modo AP) para configuración de red.
- Endpoint `/status` para verificar la conexión y estado general del sistema.

### Explicación breve del código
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

---
## Endpoints HTTP
Algunos ejemplos de las

### `GET /status`
Devuelve el estado actual de la conexión WiFi.

**Ejemplo de respuesta:**
```json
{
    "connected": true,
    "ssid": "SpectrumSetup-A5E1",
    "ip": "192.168.1.204"
}
```
### `POST /move`
Recibe instrucciones de movimiento
```json
{
  "direction": "adelante",
  "speed": 600,
  "duration": 2000
}
```
**Respuesta:**
- Éxito:
```json
{
  "status": "ok"
}
```
- Error:
```json
{
  "status": "error",
  "message": "direction inválida"
}
```
### `POST /connect`
Cuando se prueba el endpoint `POST /connect` desde Postman, es posible que el ESP32 no devuelva el JSON esperado (`{"success": true, "ip": "..."}`) y en su lugar responda con el código HTML de la interfaz web.
Esto ocurre porque:
  1. El ESP32 ya está conectado a esa misma red WiFi.
    - En ese caso, el intento de reconexión no genera una nueva respuesta JSON, sino que redirige al portal cautivo (la página HTML del configurador WiFi).
    - Esto es intencional: el dispositivo detecta que la conexión ya existe y devuelve la interfaz web en lugar de procesar una nueva conexión.
  2. Si te desconectas de esa red WiFi, el ESP32 ya no será accesible en la misma IP (`http://<IP_DEL_ESP32>`), porque perderás la conexión al router que le asignó esa dirección.
     - Por eso, Postman no podría comunicarse con el ESP32 para recibir la respuesta JSON correcta.
En resumen:
  - Si estás ya conectada a la red, verás el HTML de configuración →  Comportamiento esperado.
  - Si no estás conectada y haces el proceso desde el Access Point “ESP32_Config”, el ESP32 responderá correctamente con el JSON, mostrando la IP asignada una vez se conecta a la red real.

**Request body:**
```json
{
  "ssid": "SpectrumSetup-A5E1",
  "pass": "novelagency144"
}
```

### `GET /scan`
Escanea las redes WiFi disponibles y devuelve los SSID.

**Ejemplo de respuesta:**
```json
[
  "Red1",
  "Red2",
  "Red3"
]
```
### `GET /forget`
Elimina las credenciales guardadas y reinicia el dispositivo.

**Respuesta:**
```json
Credenciales borradas. Reiniciando...
```
## 📦 Colección Postman
Dentro de la carpeta `/docs` se incluye el archivo:

`CarControl_HTTP_MQTT.postman_collection.json`

Esta colección contiene ejemplos de todas las peticiones HTTP implementadas:
- `GET /status`
- `POST /move`
- `POST /connect`
- `GET /scan`
- `GET /forget`
---
## Comunicación MQTT
- Broker: test.mosquitto.org
- Puerto: 1883
- Tópico: carro/instrucciones

Cada vez que se recibe una instrucción por HTTP, el ESP32 publica el mensaje en el broker.

**Ejemplo de mensaje publicado:**
```json
{
  "ip_cliente": "192.168.1.79",
  "direction": "adelante",
  "speed": 600,
  "duration": 2000
}
```
**Comando para escuchar los mensajes y guardarlos en un archivo .txt (desde PC):**
```json
mosquitto_sub -h test.mosquitto.org -t carro/instrucciones > mqtt_output.txt
```
**Salida esperada:**
```json
{"ip_cliente":"192.168.1.79","direction":"adelante","speed":600,"duration":2000}
{"ip_cliente":"192.168.1.79","direction":"atras","speed":600,"duration":2000}
{"ip_cliente":"192.168.1.79","direction":"izquierda","speed":600,"duration":2000}
{"ip_cliente":"192.168.1.79","direction":"derecha","speed":600,"duration":2000}
```
---
## Pruebas
Las pruebas se realizaron mediante:
- Postman: para enviar peticiones HTTP al ESP32.
- Mosquitto CLI: para observar la publicación de mensajes en el tópico MQTT.

**Ejemplo de comandos:**
```json
mosquitto_sub -h test.mosquitto.org -t carro/instrucciones
mosquitto_pub -h test.mosquitto.org -t carro/instrucciones -m "{\"direction\":\"adelante\",\"speed\":500,\"duration\":2000}"
```
---
## Diagramas
### Diagrama de componentes
![diagramaDeComponentes](https://github.com/dany040518/Control-carro-con-servidor-HTTP-y-publicaci-n-MQTT/blob/main/docs/Diagrama%20de%20componentes.png)

### Diagrama de estados
![DiagramaDeEstados](https://github.com/dany040518/Control-carro-con-servidor-HTTP-y-publicaci-n-MQTT/blob/main/docs/Diagrama%20de%20estados.png)

### Diagrama de secuencias
![diagramaUmlDeSecuencia](https://github.com/dany040518/Control-carro-con-servidor-HTTP-y-publicaci-n-MQTT/blob/main/docs/Diagrama%20UML%20de%20secuencia.png)
---
## GitHub Pages
Parte de la documentación y el diseño de la API fueron asistidos con ChatGPT.
[Ir a conversacion con chatGPT](https://chatgpt.com/share/68e9758c-5fe4-8011-bfee-113e7806d4f4)
[Ir a conversacion con chatGPT](https://chatgpt.com/share/68e975ad-8348-8011-8d16-cbaa8646524b)
