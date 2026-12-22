# voice-connector

Voice bot conectado a un agente de código (OpenCode, Freebuff o demo).

## Servidor MCP (stdio)

`dist/mcp-main.js` es un servidor MCP por stdio con una herramienta:

- `voice_ask`: recibe `{ "text": "..." }`. Si es charla, responde el voice bot; si pide programación, delega en el agente de código configurado y devuelve su resultado.
  - Mientras el agente trabaja envía notificaciones de progreso (`notifications/progress`).
  - Si el cliente cancela la petición, se aborta el trabajo en curso (barge-in).

Compila y prueba:

```bash
npm ci
npm run build
npm run mcp
```

Configuración en un cliente MCP (ruta absoluta al `dist` del proyecto):

```json
{
  "mcpServers": {
    "voice-connector": {
      "command": "node",
      "args": ["/ruta/a/voice-connector/dist/mcp-main.js"],
      "env": {
        "AGENT": "demo",
        "DEMO_DELAY_MS": "1800"
      }
    }
  }
}
```

Variables: `AGENT` (`demo`, `opencode` o `freebuff`), `DEMO_DELAY_MS`, `OPENCODE_URL`, `FREEBUFF_MCP_COMMAND`, `FREEBUFF_MCP_ARGS`, `FREEBUFF_CWD`.

Empaquetar:

```bash
npm pack
```

El paquete incluye solo `dist/`, `package.json` y este README. El ejecutable es `voice-connector`.

## Endpoints HTTP y modo de voz

- `npm run demo`: arranca los dos endpoints en un proceso (endpoint 1 voice bot en `:3002`, endpoint 2 agente en `:3001`) y la página web en `http://127.0.0.1:3002/`.
- `npm run worker` / `npm run voice`: arranca cada endpoint por separado.
- `npm start`: modo voz/texto en vivo (requiere VAD/Whisper/TTS local).
