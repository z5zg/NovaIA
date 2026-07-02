# Plan: Conectar AudioSocket → Gemini (llamadas telefónicas)

> Estado: **planificación** — nada implementado todavía.
> Objetivo: que una llamada entrante por AudioSocket (marcar `1003` en el UCM) haga que **Nova conteste con voz**, usando el agente correcto.

---

## 1. El bug (causa raíz confirmada)

Cuando entra una llamada por AudioSocket, `telephony/audiosocket_server.py` crea la sesión, recibe el audio y emite el evento `asterisk_call_started`… pero **nadie arranca Gemini**:

- `gemini_client.start_session(...)` **solo** se llama desde el path web (`realtime/voice_ws.py:32`).
- El evento `asterisk_call_started` se emite (`audiosocket_server.py:57`) pero **no tiene ningún handler registrado** (`event_bus.on("asterisk_call_started", ...)` no existe en el proyecto).

**Resultado:** la llamada conecta, el audio entra a `session.audio_queue_in`, pero nada lo consume ni responde → el que llama escucha **silencio**.

---

## 2. Diagnóstico: lo que YA está bien (no hay que tocarlo)

| Pieza | Estado | Evidencia |
|---|---|---|
| Cableado de audio de entrada | ✅ | `audiosocket_server.py:82` mete el PCM (16kHz) en `session.audio_queue_in`, que es justo lo que lee `gemini_live._send_audio_loop`. |
| Cableado de audio de salida | ✅ | `gemini_live` escribe en `session.audio_queue_out`; `audiosocket_server._send_audio_to_asterisk` lo lee y convierte 24k→8k en frames de 320 bytes. |
| Resampleo de formatos | ✅ | `asterisk_to_gemini` (8k→16k) y `gemini_to_asterisk` (24k→8k) ya existen en `core/audio_processor.py`. |
| Saludo inicial | ✅ | `start_session` envía "Hola" al conectar → Nova saluda sola al contestar. |
| Concurrencia multi-línea | ✅ | `session.create_session` solo cierra duplicados cuando `source=="web"`; las sesiones `asterisk` son independientes → varias llamadas a la vez funcionan. |

**Conclusión:** la única pieza faltante es **arrancar `start_session` para la llamada telefónica**, con el **agente correcto**.

---

## 3. Diseño de la solución

1. El `AudioSocketServer` recibirá una referencia al `gemini_client`.
2. Al entrar cada llamada, lanzará `start_session(...)` como **tarea en segundo plano** (`asyncio.create_task`) para **no bloquear** el bucle de lectura del socket.
3. Al colgar (o error), **cancelará** esa tarea y cerrará la sesión.
4. El **agente telefónico** se define con una variable nueva `TELEPHONY_USER_ID` (default `1`).

### Detalle clave sobre el agente telefónico
`start_session(session, prompt_name="nova_default", user_id=<X>)` con `user_id` definido dispara, dentro de `prompt_loader.load()`, la carga de la **config de agente guardada de ese usuario** (modo builder en BD). Es decir:

- **Prompt** → el del agente activo del `user_id` (ej. recepcionista PMS del usuario 1).
- **Tools** → `_resolve_tools_config` resuelve por el `source_type` de **ese mismo** usuario.

→ Prompt y herramientas quedan **consistentes**, de la misma conexión. Por eso basta con pasar `user_id`; no hace falta un `prompt_name` especial.

---

## 4. Cambios exactos por archivo (4 archivos)

> ⚠️ Nota: un plan previo apuntaba a `main.py` para instanciar el AudioSocket. **Es incorrecto:** en este proyecto se instancia en `django_project/state.py`. Aquí va corregido y contra el código real.

### 4.1 `config/settings.py` — nueva variable del agente telefónico
Agregar junto a los campos de `audiosocket_*`:

```python
    telephony_user_id: int = Field(
        default=1,
        description="user_id cuyo agente (prompt + conexión) contesta las llamadas telefónicas por AudioSocket"
    )
```

### 4.2 `telephony/audiosocket_server.py` — recibir Gemini, arrancarlo y limpiarlo

**(a) Constructor** (`__init__`, ~línea 21) — recibir y guardar el cliente + el user telefónico:
```diff
-    def __init__(self, session_manager: SessionManager):
+    def __init__(self, session_manager: SessionManager, gemini_client=None):
         self._session_manager = session_manager
+        self._gemini_client = gemini_client
         self._server: asyncio.AbstractServer | None = None
         settings = get_settings()
         self.host = settings.audiosocket_host
         self.port = settings.audiosocket_port
+        self.telephony_user_id = settings.telephony_user_id
```

**(b) En `_handle_connection`** — declarar `gemini_task` antes del `try` (para que el `finally` lo vea) y arrancar Gemini justo después de emitir el evento (~línea 57):
```diff
         peer = writer.get_extra_info("peername")
         logger.info(f"AudioSocket: nueva conexión desde {peer}")
         session: CallSession | None = None
+        gemini_task: asyncio.Task | None = None
```
```diff
             await event_bus.emit("asterisk_call_started", session=session)
 
+            # Arrancar Gemini para ESTA llamada, con el agente telefónico configurado.
+            # En segundo plano para no bloquear el bucle de lectura del socket.
+            if self._gemini_client:
+                gemini_task = asyncio.create_task(
+                    self._gemini_client.start_session(session, user_id=self.telephony_user_id)
+                )
+                logger.info(
+                    f"Gemini iniciado para llamada telefónica {session.session_id} "
+                    f"(user_id={self.telephony_user_id})"
+                )
+            else:
+                logger.error("AudioSocket sin gemini_client: la llamada no tendrá IA.")
+
             while session.active:
```

**(c) En el bloque `finally`** (~línea 103) — cancelar la tarea de Gemini al colgar:
```diff
         finally:
             if session:
                 session.active = False
                 await session.audio_queue_in.put(None)
+
+                if gemini_task and not gemini_task.done():
+                    gemini_task.cancel()
+                    try:
+                        await gemini_task
+                    except (asyncio.CancelledError, Exception):
+                        pass
+
                 await self._session_manager.end_session(session.session_id, "asterisk_disconnect")
```

### 4.3 `django_project/state.py` — pasar el `gemini_client` (archivo correcto)
En el arranque `init_resources` (~línea 231-233), `gemini_client` ya se crea **antes** del AudioSocket:
```diff
         gemini_client = GeminiLiveClient(function_registry, prompt_loader)
 
-        audiosocket_server = AudioSocketServer(session_manager)
+        audiosocket_server = AudioSocketServer(session_manager, gemini_client)
         await audiosocket_server.start()
```

### 4.4 `.env.example` — documentar la variable
```diff
 AUDIOSOCKET_HOST=0.0.0.0
 AUDIOSOCKET_PORT=9092
+
+# user_id cuyo agente contesta las llamadas telefónicas (AudioSocket)
+TELEPHONY_USER_ID=1
```

**Total:** ~22 líneas nuevas, 2 modificadas, 0 borradas, en 4 archivos.

---

## 5. Casos borde (y cómo quedan cubiertos)

| Caso | Comportamiento |
|---|---|
| **Cuelga el que llama** | Llega `MSG_TYPE_HANGUP` o `IncompleteReadError` → sale del `while` → `finally` cancela `gemini_task` + `end_session`. ✅ |
| **Nova termina la llamada** (`end_call` o límite de tokens) | Gemini pone `session.active=False`. Como Asterisk manda frames de audio continuamente (~cada 20 ms), el `while session.active` se evalúa enseguida y sale → `finally` cierra el socket → `AudioSocket()` retorna → `Hangup()`. ✅ *(Mejora opcional: cerrar el `writer` proactivamente al detectar `active=False`, sin depender de que lleguen frames.)* |
| **Varias llamadas simultáneas** | Cada conexión = sesión `asterisk` independiente + su propia `gemini_task`. Sin override (ese solo aplica a `web`). ✅ |
| **Error/reintentos de Gemini** | `start_session` ya tiene su propio retry (3 intentos) y maneja `CancelledError`. ✅ |
| **UUID del dialplan** | Independiente de este cambio, pero recordar: `AudioSocket()` exige UUID válido; si `SHELL()` está deshabilitado en el UCM, usar UUID fijo para la primera prueba. |

---

## 6. Plan de pruebas

1. **Arranque local (`python main.py`, modo hybrid):** confirmar que sigue apareciendo `AudioSocket Server escuchando en 0.0.0.0:9092` sin errores.
2. **Simulación de llamada (opcional, sin UCM):** pequeño script cliente TCP que envíe `0x01`+UUID y luego frames `0x10` de audio 8k a `localhost:9092`; verificar en logs `Gemini iniciado para llamada telefónica ...` y `Sesión ... conectada a Gemini Live`.
3. **Railway (logs) al recibir llamada real:**
   ```
   AudioSocket: nueva conexión desde ...
   Gemini iniciado para llamada telefónica ... (user_id=1)
   Conectando sesión ... a Gemini Live
   Sesión ... conectada a Gemini Live
   ```
4. **Llamada real a 1003:** el que llama debe **escuchar a Nova saludar** y poder conversar.
5. **Colgar y volver a llamar:** verificar `asterisk_disconnect` en logs y que una segunda llamada arranca limpia.

---

## 7. Despliegue

```bash
git add config/settings.py telephony/audiosocket_server.py django_project/state.py .env.example
git commit -m "feat: conectar AudioSocket con Gemini para llamadas telefónicas (agente configurable)"
git push origin main   # Railway redeploya solo
```
Además, en **Railway → Variables**, agregar (opcional; default ya es 1):
```
TELEPHONY_USER_ID=1
```

---

## 8. Rollback

Revertir los 4 archivos:
```bash
git revert HEAD        # o: git restore config/settings.py telephony/audiosocket_server.py django_project/state.py .env.example
git push origin main
```
El cambio es aditivo (constructor con `gemini_client=None` por defecto), así que revertir no rompe nada más.

---

## 9. Checklist de ejecución

- [ ] 4.1 `settings.py`: agregar `telephony_user_id`
- [ ] 4.2a `audiosocket_server.py`: constructor recibe `gemini_client`
- [ ] 4.2b `audiosocket_server.py`: `gemini_task` declarado + arranque tras el evento
- [ ] 4.2c `audiosocket_server.py`: cancelación en `finally`
- [ ] 4.3 `state.py`: pasar `gemini_client` al `AudioSocketServer`
- [ ] 4.4 `.env.example`: documentar `TELEPHONY_USER_ID`
- [ ] `git commit` + `push` → Railway redeploy
- [ ] Verificar logs de arranque estable (sin `Errno 98`)
- [ ] (UCM) `core show application AudioSocket` + dialplan 1003
- [ ] Llamada real: Nova contesta y conversa

---

## 10. Fuera de alcance (siguiente iteración)

- **Colgado proactivo** desde Nova (cerrar `writer` al `active=False` sin esperar frames).
- **Selección de agente por número marcado (DID):** hoy toda llamada usa `TELEPHONY_USER_ID`; a futuro se podría mapear extensión → user_id (ej. 1003→PMS, 1004→ventas).
- **Transferencias reales** (`transfer_call` vía AMI): requieren que Nova alcance al UCM (on-prem o túnel), pendiente aparte.
- **UUID único por llamada** en el dialplan (si `SHELL()` no está disponible en el UCM).
