# Guía detallada: Asterisk intermedio (LAN) → AudioSocket → Nova (Railway)

Manual completo para conectar el conmutador **Grandstream UCM6302** con **Nova** (tu agente de voz IA en Railway), usando un **Asterisk intermedio** en la red local.

---

## 0. Resumen ejecutivo (TL;DR)

El UCM6302 tiene el firmware cerrado y **no incluye `app_audiosocket.so`**, así que no puede enviar el audio de una llamada a un socket externo. La solución es poner un **Asterisk propio en tu LAN** que sí tiene esa capacidad. El UCM le entrega la llamada por una **troncal SIP local**, y ese Asterisk abre el **AudioSocket** hacia tu Nova en Railway.

- **No se toca Nova** (ya quedó cableada AudioSocket→Gemini). Reusa tu TCP Proxy actual.
- Todo el SIP queda **dentro de la LAN** (sin abrir puertos a internet).
- Resultado: marcas un número en el UCM y **Nova contesta con voz**.

---

## 1. Panorama: por qué esta arquitectura

### 1.1 El problema
`AudioSocket` es una aplicación de Asterisk que toma el audio de una llamada y lo manda por un socket TCP crudo (perfecto para IA en tiempo real). Pero Grandstream compila su propio Asterisk **sin ese módulo** y **sin acceso a la consola** (`asterisk -r`) por SSH. Entonces, en el UCM directamente **no hay forma** de hacer AudioSocket ni dialplan personalizado con esa app.

### 1.2 La solución en una imagen

```
[ Teléfono 1001 ]
      │  (1) marca el número de Nova
      ▼
[ UCM6302  192.168.3.210 ]
      │  (2) Troncal SIP  (LAN, IP-peer, sin auth)
      ▼
[ Asterisk intermedio  192.168.3.50 ]   ◄── (3) aquí SÍ existe AudioSocket
      │  (4) TCP AudioSocket (conexión saliente a internet)
      ▼
[ Nova en Railway  turntable.proxy.rlwy.net:24459 → :9092 ]
      │  (5)
      ▼
[ Gemini Live ]  → responde con voz, y el audio vuelve por el mismo camino
```

### 1.3 Glosario rápido

| Término | Qué es |
|---|---|
| **SIP** | Protocolo que establece/cuelga llamadas (la "señalización"). Puerto típico UDP 5060. |
| **RTP** | El flujo de **audio** real de la llamada (va aparte del SIP). Rango de puertos UDP (ej. 10000–20000). |
| **Troncal SIP (SIP Trunk)** | Un "enlace" entre dos centrales para pasarse llamadas. Aquí, UCM ↔ Asterisk. |
| **Peer / IP auth** | Troncal que se identifica por **dirección IP** (sin usuario/contraseña). Cómodo y seguro **solo en LAN**. |
| **AudioSocket** | App de Asterisk que envía/recibe el audio de la llamada por un socket TCP (lo que Nova consume). |
| **slin / slin8** | Audio PCM lineal de 16 bits. `slin8` = 8 kHz (lo que espera Nova y luego resamplea a 16 kHz). |
| **Codec (ulaw/alaw)** | Compresión de voz a 8 kHz (telefonía clásica). Al transcodificar a `slin8` calza con Nova. |

---

## 2. Requisitos previos

- **Máquina Linux** en la **misma red** que el UCM (mini-PC, NUC, VM o Raspberry Pi 4). Con IP fija, ej. `192.168.3.50`.
- **Asterisk 18 o 20** con el módulo `app_audiosocket` disponible.
- Acceso de **administrador a la GUI del UCM6302** (`https://192.168.3.210`).
- Saber la **IP del UCM** (`192.168.3.210`) y elegir la **IP del Asterisk** (`192.168.3.50` en esta guía).
- El **host:puerto de tu TCP Proxy de Railway** (`turntable.proxy.rlwy.net:24459`).

> Sustituye las IPs de ejemplo por las tuyas donde corresponda.

---

## 3. Fase 1 — Preparar máquina y red

1. **IP fija** en el Asterisk (`192.168.3.50`), en la misma subred que el UCM.
2. **Conectividad:** desde el Asterisk, `ping 192.168.3.210` debe responder.
3. **Puertos en la LAN** (si tienes firewall local en la máquina): permite
   - `UDP 5060` (SIP)
   - `UDP 10000–20000` (RTP/audio)
   entre el UCM y el Asterisk.
4. **Salida a internet:** el Asterisk debe poder abrir TCP hacia `turntable.proxy.rlwy.net:24459` (es una conexión **saliente**, normalmente permitida).

---

## 4. Fase 2 — Instalar Asterisk con AudioSocket

### Opción A — Paquete de la distro (rápida)
```bash
sudo apt update
sudo apt install -y asterisk uuid-runtime
```
`uuid-runtime` te da el comando `uuidgen` (lo usa el dialplan).

### Opción B — Compilar (si el paquete no trae AudioSocket)
Al compilar, entra a `menuselect` y activa el módulo:
```
make menuselect
  → Applications → [*] app_audiosocket
```
Luego `make && sudo make install`.

### Verificación (paso crítico)
```bash
sudo systemctl enable --now asterisk
sudo asterisk -rx "core show application AudioSocket"
```
**Debe** mostrar la sinopsis de `AudioSocket`. Si dice "No such application", el módulo no está: repite con la Opción B (activar `app_audiosocket`).

> Este es el "gate" que el UCM no pasaba. En tu propio Asterisk sí debe pasar.

---

## 5. Fase 3 — Configurar el lado Asterisk

Asterisk moderno usa **PJSIP**. Editas dos archivos: `pjsip.conf` (la troncal) y `extensions.conf` (qué hacer con la llamada).

### 5.1 `pjsip.conf` — transporte + troncal con el UCM

```ini
;; --- Transporte UDP donde escucha el SIP ---
[transport-udp]
type=transport
protocol=udp
bind=0.0.0.0:5060

;; --- Endpoint que representa al UCM (define cómo hablamos con él) ---
[ucm]
type=endpoint
context=from-ucm          ; las llamadas del UCM entran a este contexto del dialplan
disallow=all
allow=ulaw                ; codec 8 kHz -> se transcodifica a slin8 para AudioSocket
allow=alaw
direct_media=no           ; el audio pasa por el Asterisk (necesario para AudioSocket)

;; --- AOR: dónde ubicar al UCM (su IP:puerto SIP) ---
[ucm]
type=aor
contact=sip:192.168.3.210:5060

;; --- Identify: reconoce las llamadas entrantes del UCM por su IP ---
[ucm]
type=identify
endpoint=ucm
match=192.168.3.210
```

Explicación de las líneas clave:
- `context=from-ucm`: manda las llamadas del UCM al contexto donde pondremos el AudioSocket.
- `allow=ulaw/alaw`: fuerza audio de 8 kHz → encaja con el resampleo de Nova.
- `direct_media=no`: obliga a que el audio atraviese el Asterisk (si no, AudioSocket no lo vería).
- `type=identify ... match=192.168.3.210`: como la troncal es "por IP", así el Asterisk sabe que quien llama es el UCM.

Recarga:
```bash
sudo asterisk -rx "pjsip reload"
sudo asterisk -rx "pjsip show endpoints"   # deberías ver el endpoint 'ucm'
```

### 5.2 `extensions.conf` — el dialplan que abre el AudioSocket

```ini
[from-ucm]
; 'X' o el patrón debe coincidir con el número que el UCM envía en la llamada.
exten => 1003,1,NoOp(=== Llamada del UCM hacia Nova ===)
 same => n,Answer()
 same => n,Wait(0.3)
 same => n,Set(MY_UUID=${SHELL(uuidgen | tr -d '\n')})   ; UUID válido (aquí SÍ hay SHELL)
 same => n,Verbose(1, AudioSocket UUID=${MY_UUID} -> Railway)
 same => n,AudioSocket(${MY_UUID},turntable.proxy.rlwy.net:24459)
 same => n,Hangup()
```

Explicación:
- `Answer()`: contesta la llamada para que empiece a fluir audio.
- `Set(MY_UUID=${SHELL(uuidgen ...)})`: genera un UUID único **por llamada** (necesario para AudioSocket). En **tu** Asterisk `SHELL` sí está disponible.
- `AudioSocket(uuid, host:puerto)`: abre el socket TCP a tu Nova en Railway y le entrega el audio.
- Al colgar o cerrarse el socket → `Hangup()`.

Recarga:
```bash
sudo asterisk -rx "dialplan reload"
sudo asterisk -rx "dialplan show from-ucm"
```

> **Variante Nova local:** si algún día mueves Nova a esta misma máquina/LAN, cambia el destino a `AudioSocket(${MY_UUID},127.0.0.1:9092)`. Baja latencia y habilita transferencias por AMI.

### 5.3 (Opcional) rango RTP — `rtp.conf`
```ini
[general]
rtpstart=10000
rtpend=20000
```
Recarga: `sudo asterisk -rx "module reload res_rtp_asterisk.so"`

---

## 6. Fase 4 — Configurar el UCM6302 (GUI)

### 6.1 Crear la troncal SIP hacia el Asterisk
`Extensión/Troncal → Troncales VoIP → Agregar`:
- Tipo: **SIP Peer** (troncal de par, **sin registro**).
- Nombre del proveedor: `AsteriskBridge`.
- Host / Servidor: `192.168.3.50`.
- Puerto de transporte: `5060` (UDP).
- Sin usuario/contraseña (se valida por IP).
- Códecs: deja **PCMU (ulaw)** y **PCMA (alaw)** habilitados.

### 6.2 Crear la ruta hacia la troncal
`Rutas de llamada → Rutas Salientes → Agregar`:
- Nombre: `A-Nova`.
- Patrón de marcado: el número que marcarán para hablar con Nova (ej. `1003`).
- Troncal: `AsteriskBridge`.
- (Sin prefijo a eliminar, salvo que ajustes el patrón en el Asterisk.)

### 6.3 Consideración crítica del número
> ⚠️ El número que uses **no debe existir ya como extensión local** en el UCM. Si `1003` es una extensión registrada, el UCM la **timbra localmente** y nunca la manda a la troncal.
> - Solución: usa un número libre (ej. `7003`) en la ruta saliente, y en el Asterisk cambia `exten => 1003` por `exten => 7003`.
> - Verifica el patrón: si el UCM manda el número con prefijo, ajusta el `exten =>` del dialplan para que coincida.

Al final: **Guardar** y **Aplicar cambios** (barra naranja).

---

## 7. Flujo de audio y codecs (por qué 8 kHz)

1. El teléfono habla en ulaw/alaw (8 kHz) → llega al Asterisk por la troncal.
2. El Asterisk **transcodifica** a `slin8` (PCM 16-bit, 8 kHz) para el AudioSocket.
3. `AudioSocket` envía frames de **320 bytes / 20 ms** (8 kHz) por TCP a Nova.
4. Nova (`audiosocket_server.py`) recibe, **resamplea 8 k → 16 k** y se lo pasa a Gemini.
5. Gemini responde en 24 kHz → Nova lo baja a 8 kHz → los devuelve por el mismo AudioSocket → Asterisk → UCM → teléfono.

Por eso forzamos ulaw/alaw: mantiene todo a 8 kHz y calza con el resampleo que Nova ya tiene. Si negocia g722/opus (16k+), oirás distorsión.

---

## 8. Fase 5 — Pruebas y verificación

Abre **tres ventanas** para ver todo el camino:

**A) Consola del Asterisk (verbose):**
```bash
sudo asterisk -rvvv
```
Al marcar, debes ver: `Executing [1003@from-ucm] ... AudioSocket(...)` conectando a `turntable.proxy.rlwy.net:24459`.

**B) Logs de Railway** (Nova). Al entrar la llamada:
```
AudioSocket: nueva conexión desde ...
Gemini iniciado para llamada telefónica ... (user_id=1)
Conectando sesión ... a Gemini Live
Sesión ... conectada a Gemini Live
```

**C) El teléfono:** desde la extensión `1001` marca el número → debes **escuchar a Nova saludar** y poder conversar.

---

## 9. Troubleshooting (síntoma → causa → solución)

| Síntoma | Causa probable | Solución |
|---|---|---|
| `core show application AudioSocket` no aparece | Módulo no compilado | Recompilar con `app_audiosocket` (Fase 2, Opción B) |
| El número timbra en un teléfono del UCM | El número es una extensión local | Usa un número libre (ej. `7003`) en la ruta saliente |
| El Asterisk no ve la llamada | `identify/match` mal, troncal mal en UCM, o firewall | Verifica IP en `match=`, `pjsip show endpoints`, y UDP 5060 abierto |
| Llamada conecta pero **sin audio** o **una sola vía** | RTP bloqueado / `direct_media` / codec | `direct_media=no`, abre RTP 10000–20000, revisa codecs |
| Audio **distorsionado/acelerado** | Codec no es 8 kHz (g722/opus) | Fuerza `ulaw/alaw` en troncal (UCM) y endpoint (Asterisk) |
| AudioSocket conecta pero **Nova no habla** | Falla del lado Nova/Gemini | Revisa logs Railway: `Gemini iniciado...`; valida `TELEPHONY_USER_ID` y su `source_type` |
| La llamada **se cae al instante** | UUID inválido | Usa `SHELL(uuidgen)`; confirma que `uuid-runtime` está instalado |
| Conecta al proxy pero cierra | Railway caído o puerto mal | Verifica que Nova arranca estable (sin `Errno 98`) y el TCP Proxy → 9092 |

---

## 10. Seguridad

- La troncal **IP-peer sin auth** es cómoda pero **solo segura en LAN**. **No** la expongas a internet ni hagas port forwarding del 5060.
- Mantén el Asterisk actualizado; limita `permit=` en el endpoint a la subred del UCM si quieres endurecer.
- El AudioSocket hacia Railway es saliente y sin autenticación por diseño; el puerto público del proxy queda expuesto — no lo publiques.

---

## 11. Latencia y rendimiento

- Ruta del audio: teléfono → UCM → Asterisk (LAN) → **Railway (nube)** → Gemini → regreso. Son dos saltos a la nube; notarás algo de retardo, sumado al del modelo.
- Para **mínima latencia**: mover Nova a la misma LAN (AudioSocket a `127.0.0.1:9092`).
- Una llamada = una conexión AudioSocket = una sesión de Gemini. Varias llamadas simultáneas: cada una es independiente (ya validado en Nova).

---

## 12. Roadmap (siguientes iteraciones)

1. **Nova on-prem (LAN):** menor latencia + habilita transferencias por AMI (Nova alcanza al UCM).
2. **Transferencias reales (`transfer_call`):** requieren Nova en la LAN o un túnel al UCM.
3. **Agente por número marcado (DID):** mapear `1003 → PMS`, `1004 → ventas`, etc., pasando distinto `user_id` según el número (hoy toda llamada usa `TELEPHONY_USER_ID`).
4. **Colgado proactivo** desde Nova (cerrar el socket al terminar la IA sin esperar frames).

---

## 13. Checklist final

- [ ] Máquina LAN con IP fija (`192.168.3.50`), ping OK al UCM
- [ ] Asterisk instalado; `core show application AudioSocket` **OK**
- [ ] `pjsip.conf`: `transport`, `endpoint`, `aor`, `identify` del UCM (match por IP)
- [ ] `pjsip show endpoints` muestra `ucm`
- [ ] `extensions.conf`: contexto `from-ucm` con `AudioSocket(...,turntable.proxy.rlwy.net:24459)`
- [ ] `rtp.conf`: rango 10000–20000 (opcional)
- [ ] UCM: troncal SIP peer → `192.168.3.50`, codecs ulaw/alaw
- [ ] UCM: ruta saliente del número (que **no** choque con una extensión local)
- [ ] Prueba: consola Asterisk + logs Railway + Nova contesta y conversa
