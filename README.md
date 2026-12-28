# springai-mcp-client

Cliente **MCP** hecho con **Spring AI 2.1**. Es una API REST con un `ChatClient` (OpenAI) que se conecta a un servidor
MCP, descubre sus tools y deja que el modelo decida cuándo llamarlas para responder preguntas del clima.

> Servidor MCP que necesita: [springai-mcp-server](https://github.com/roviacuna/springai-mcp-server)

## Cómo funciona

```
 curl / navegador
        │  GET /api/weather/ask?question=...
        ▼
┌──────────────────────┐   tools/list, tools/call    ┌──────────────────────┐
│  springai-mcp-client │ ───────────────────────────▶│  springai-mcp-server │
│  puerto 8080         │      Streamable HTTP        │  puerto 8081         │
│  ChatClient + OpenAI │◀─────────────────────────── │  @McpTool            │
└──────────────────────┘          /mcp               └──────────────────────┘
```

1. Al arrancar, el cliente se conecta al servidor MCP y pide su lista de tools.
2. Spring AI las expone como un bean `ToolCallbackProvider`, que se registra en el `ChatClient` con
   `defaultTools(...)` (ver `AiConfig.java`).
3. Cuando el usuario pregunta por el clima, el modelo decide llamar a una tool, el cliente la ejecuta contra el servidor
   y el modelo redacta la respuesta.

## Stack

- Java 25
- Spring Boot 4.2.0
- Spring AI 2.1.0 (`spring-ai-starter-mcp-client`, OpenAI)
- Maven

## Requisitos

- JDK 25
- Una API key de OpenAI
- El servidor [springai-mcp-server](https://github.com/roviacuna/springai-mcp-server) corriendo en
  `http://localhost:8081`

## Ejecutar

1. Crea el archivo de variables de entorno:

   ```bash
   cp .env.example .env
   ```

   Edita `.env` y pon tu clave:

   ```
   OPENAI_API_KEY=tu-clave-aqui
   ```

   El `.env` está en el `.gitignore` y no debe subirse nunca.

2. Arranca **primero el servidor MCP** (puerto 8081).

3. Arranca el cliente:

   ```bash
   ./mvnw spring-boot:run
   ```

   Queda en `http://localhost:8080`. El cliente se conecta al servidor al iniciar, así que si el servidor no está
   arriba, el arranque falla.

## Probarlo

```bash
# Usa una tool
curl --get --data-urlencode "question=¿Qué temperatura hay en Bogotá?" \
  http://localhost:8080/api/weather/ask

# Usa las dos tools
curl --get --data-urlencode "question=¿Cómo está el clima en París y qué ropa llevo?" \
  http://localhost:8080/api/weather/ask

# Ciudad sin datos: debe decir que no tiene información, no inventarla
curl --get --data-urlencode "question=¿Qué temperatura hay en Quito?" \
  http://localhost:8080/api/weather/ask
```

## Configuración relevante

```properties
# Conexión al servidor MCP (url base, el endpoint /mcp se añade por defecto)
spring.ai.mcp.client.streamable-http.connections.weather-server.url=http://localhost:8081
spring.ai.mcp.client.request-timeout=60s
# OpenAI (clave desde .env)
spring.config.import=optional:file:.env[.properties]
spring.ai.openai.api-key=${OPENAI_API_KEY}
```

## Seguridad

- Las claves van solo en `.env`, que está ignorado por git. En el repo solo existe `.env.example`, sin valores.
- El servidor MCP de ejemplo no tiene autenticación: es solo para uso local.

## Estructura

```
src/main/java/com/roviacuna/springaimcpclient/
├── config/AiConfig.java                  # ChatClient con las tools MCP
├── controller/WeatherController.java     # GET /api/weather/ask
└── service/
    ├── WeatherAiService.java
    └── WeatherAiServiceImpl.java         # system prompt + llamada al modelo
```