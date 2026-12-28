# Resolución — Redes y Comunicaciones, 1er semestre, 1ra fecha (23/06/2026)

## Ejercicio 1) DNS

### a) Registros de la zona `empresa.com.ar`

```
empresa.com.ar.        NS    ns1.empresa.com.ar.
empresa.com.ar.        NS    ns2.empresa.com.ar.
empresa.com.ar.        MX 10 mail1.empresa.com.ar.
empresa.com.ar.        MX 20 mail2.empresa.com.ar.
www.empresa.com.ar.    A     185.100.0.100
ftp.empresa.com.ar.    CNAME www.empresa.com.ar.
mail1.empresa.com.ar.  A     185.100.0.50
mail2.empresa.com.ar.  A     185.100.0.51
ns1.empresa.com.ar.    A     185.100.0.1
ns2.empresa.com.ar.    A     185.100.0.2
sub.empresa.com.ar.    NS    ns.sub.empresa.com.ar.
ns.sub.empresa.com.ar. A     185.100.5.10   ← glue record
```

- El MX con número menor tiene mayor prioridad, por eso `mail1` (mayor prioridad) lleva 10 y `mail2` lleva 20.
- `ftp` usa CNAME porque es *el mismo servidor* que `www` (mismo recurso, no una IP distinta).
- El registro A de `ns.sub.empresa.com.ar` es un **glue record**: es obligatorio porque el nombre del servidor delegado cae *dentro* del dominio que se está delegando. Sin él habría una referencia circular: para resolver `sub.empresa.com.ar` haría falta la IP de `ns.sub.empresa.com.ar`, que está adentro de `sub.empresa.com.ar` — un candado cerrado con la llave adentro. Por eso la zona padre "adelanta" esa IP en su propia zona.

### b) ¿La consulta del resolver es iterativa o recursiva?

**Iterativa.** El cliente le hace una consulta *recursiva* a su resolver (8.8.8.8), pero como los servidores externos (root, `.ar`, `com.ar`, `ns1.empresa.com.ar`) no admiten recursión, el resolver tiene que ir bajando la jerarquía por su cuenta, preguntando de a un salto por vez.

- **Recursiva**: "resolveme todo, yo espero la respuesta final" (delega el trabajo).
- **Iterativa**: cada servidor contesta solo lo que sabe con certeza (respuesta final o una referencia a otro servidor), y quien preguntó sigue la cadena por su cuenta.

### c) ¿La respuesta al cliente es iterativa o recursiva? ¿Es autoritativa?

**Recursiva** (el cliente hizo una sola consulta y recibe la resolución final ya completa) y **no autoritativa** (8.8.8.8 no es el dueño de la zona `empresa.com.ar` — esos son `ns1`/`ns2` — es solo un resolver que fue a buscarla y la trae de segunda mano; el flag AA estaría en 0).

### d) IPv6

Registro **AAAA**.

### e) Línea de requerimiento HTTP

```
GET /login.html HTTP/1.1
```
(acompañada de la cabecera `Host: www.empresa.com.ar`, obligatoria en HTTP/1.1 para virtual hosting).

### f) Códigos HTTP

- Recurso no existe → **404 Not Found**
- Recurso movido permanentemente → **301 Moved Permanently**

---

## Ejercicio 2) TCP

Traza:
```
1. C→S: SYN, Seq=1000, MSS=1400
2. S→C: SYN-ACK, Seq=8000, Ack=1001, MSS=1400
3. C→S: ACK, Seq=1001, Ack=8001
4. C→S: PSH-ACK, Seq=1001, Ack=8001, Len=1000
5. S→C: ACK, Seq=8001, Ack=2001
6. C→S: PSH-ACK, Seq=2001, Ack=8001, Len=1400
7. C→S: PSH-ACK, Seq=3401, Ack=8001, Len=400
8. S→C: ACK, Seq=8001, Ack=2001
9. C→S: PSH-ACK, Seq=3801, Ack=8001, Len=1400
10. S→C: ACK, Seq=8001, Ack=2001
11. C→S: PSH-ACK, Seq=5201, Ack=8001, Len=1400
12. S→C: ACK, Seq=8001, Ack=2001
13. C→S: PSH-ACK, Seq=2001, Ack=8001, Len=1400
14. S→C: ACK, Seq=8001, Ack=6601
```

### a) ISN y MSS

- ISN cliente = **1000**, ISN servidor = **8000**.
- **MSS** (Maximum Segment Size): tamaño máximo de datos de aplicación (sin headers TCP/IP) que un extremo acepta recibir en un único segmento.

### b) ¿Qué situación se observa?

**Pérdida de un segmento** y recuperación por ACKs duplicados:
- Línea 6 (Seq=2001, Len=1400) se pierde en la red.
- Líneas 8, 10 y 12: el servidor sigue confirmando `Ack=2001` (ACKs duplicados) porque, aunque recibe fuera de orden los segmentos de las líneas 7, 9 y 11, le sigue faltando el byte 2001 para poder avanzar el ACK acumulativo (TCP no puede confirmar más allá del primer hueco).
- Línea 13: el cliente retransmite exactamente el segmento perdido (Seq=2001, Len=1400).
- Línea 14: el servidor confirma todo lo pendiente de una vez.

### c) Mecanismo de control

**Fast Retransmit**: al recibir 3 ACKs duplicados pidiendo el mismo byte, el emisor retransmite el segmento perdido sin esperar el timeout de retransmisión (RTO).

### d) ¿Por qué Ack=6601 en la línea 14?

Al llegar el segmento retransmitido (2001–3400), se completa el hueco. El servidor ya tenía bufferizados, fuera de orden: 3401–3800 (línea 7), 3801–5200 (línea 9) y 5201–6600 (línea 11). Con el hueco lleno, todo queda contiguo hasta el byte 6600, así que el Ack salta directo al próximo byte esperado: **6601**.

---

## Ejercicio 3) Subnetting + NAT

Bloque `10.100.0.0/22` = 1024 direcciones.

### a) VLSM (de mayor a menor tamaño)

| Red | Hosts necesarios | Máscara | Rango |
|---|---|---|---|
| Desarrollo | 400 | /23 (510 útiles) | 10.100.0.0 – 10.100.1.255 |
| Ventas | 180 | /24 (254 útiles) | 10.100.2.0 – 10.100.2.255 |
| Administración | 64 | /25 (126 útiles) | 10.100.3.0 – 10.100.3.127 |
| DMZ | 30 | /27 (30 útiles) | 10.100.3.128 – 10.100.3.159 |
| P2P #1 | 2 | /30 | 10.100.3.160 – 10.100.3.163 |
| P2P #2 | 2 | /30 | 10.100.3.164 – 10.100.3.167 |

**Regla clave de VLSM:** siempre se asigna primero la subred más grande y se va bajando — cada bloque tiene que arrancar en un múltiplo exacto de su propio tamaño (alineación binaria).

### b) Clase del bloque

**Clase A** (primer octeto 10, cae en el rango classful 1–126).

### c) Bloques libres (sumarizados con CIDR)

Usado: 512+256+128+32+4+4 = 936 de 1024 → libres 88 direcciones, de `10.100.3.168` a `10.100.3.255`:

- `10.100.3.168/29` (8 direcciones) — 168 es múltiplo de 8 pero no de 16
- `10.100.3.176/28` (16 direcciones) — 176 es múltiplo de 16 pero no de 32
- `10.100.3.192/26` (64 direcciones) — 192 es múltiplo de 64, cubre el resto exacto

### d) NAT

- **i)** El cliente externo no puede acceder porque la IP del servidor DMZ es **privada** (RFC 1918, dentro de `10.0.0.0/8`) — no es rutable en Internet. Ningún router del mundo tiene (ni puede tener) una ruta hacia ese bloque, porque está reservado y filtrado por convención en todos los routers de borde. El paquete se descarta mucho antes de llegar cerca de R1.
- **ii)** Mecanismo: **NAT estático / port forwarding (DNAT)**, configurado en **R1** (el único dispositivo con la IP pública). R1 mantiene una tabla de traducciones que mapea `IP pública:puerto → IP privada:puerto` del servidor real.
- **iii)** La IP destino que recibe R1 es **200.50.100.1** (la única IP pública) — el cliente externo no conoce ni puede usar la IP privada real.

---

## Ejercicio 4) Ruteo

Topología: ISP–R1 (`200.50.100.0/24`), R1–Red E (`172.16.0.0/24`), R1–R2 (`10.0.0.0/30`), R1–R3 (`10.0.0.4/30`), R2–Red B (`10.10.0.0/24`), R2–R3 (`10.0.8.0/30`), R2–R4 (`10.0.0.8/30`), R3–Red A (`192.168.10.0/26`), R4–Red C (`10.20.0.0/25`).

### a) Tabla de rutas de R2

| Red destino | Next-hop | Vía |
|---|---|---|
| 10.0.0.0/30, 10.10.0.0/24, 10.0.8.0/30, 10.0.0.8/30 | — | directamente conectadas |
| 10.20.0.0/25 (Red C) | 10.0.0.10 | R4 (1 salto) |
| 192.168.10.0/26 (Red A) | 10.0.8.1 | R3 (1 salto, más corto que vía R1) |
| 172.16.0.0/24 (Red E) | 10.0.0.1 | R1 |
| 200.50.100.0/24 | 10.0.0.1 | R1 |
| 10.0.0.4/30 (R1-R3) | 10.0.0.1 | R1 (empate con vía R3) |
| 0.0.0.0/0 (Internet) | 10.0.0.1 | R1 (requisito del enunciado) |

### b) Tabla de R4 (mínima cantidad de entradas)

R4 solo tiene **una** salida física (hacia R2). Como cualquier destino que no sea Red C se alcanza siempre por el mismo next-hop, alcanza con:
- Red C: directamente conectada
- `0.0.0.0/0` → next-hop `10.0.0.9` (R2)

**Justificación:** al no haber caminos alternativos, la ruta por defecto cubre tanto Internet como el resto de la topología sin pérdida de alcance, sin necesidad de 8 rutas específicas.

### c) DHCP

- Protocolo: **DHCP**.
- Datos que recibe la PC: **IP, máscara de subred, gateway por defecto, servidor(es) DNS** (y tiempo de lease).

---

## Ejercicio 5) Verdadero/Falso

**a) Verdadero.** `Connection: close` obliga al cliente a no reutilizar la conexión — debe cerrarla tras recibir la respuesta.

**b) Verdadero.** El Discover de DHCP se manda por broadcast porque el cliente no tiene IP todavía; TCP requiere una conexión punto a punto contra una IP conocida y no soporta broadcast.

**c) Falso.** El TTL de IP es un **contador de saltos** (cada router lo decrementa en 1), no una medida de tiempo en segundos — eso es una confusión con el TTL de los registros DNS, que sí se mide en segundos pero es un concepto distinto.

**d) Falso.** El servidor SMTP de origen consulta el MX del dominio destino y entrega el correo al SMTP de ese dominio; no puede escribir directo en el buzón sin pasar por ningún otro servidor.

**e) Falso.** Esa sincronización entre dispositivos es de **IMAP**, no de POP3.
