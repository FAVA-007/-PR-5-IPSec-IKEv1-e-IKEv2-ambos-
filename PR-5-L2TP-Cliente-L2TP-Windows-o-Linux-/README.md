# PR-5 L2TP Cliente L2TP Windows o Linux

## Introducción del laboratorio

Este laboratorio documenta una VPN Client‑to‑Site basada en L2TP sobre IPSec. Se muestra cómo un cliente remoto (Windows o Linux) se conecta de forma segura a la red interna de la empresa a través de Internet, obteniendo acceso a recursos internos como si estuviera local.

## Topología de red

La topología consiste en:

- Un **servidor VPN** (router o dispositivo dedicado) en la red de la empresa.
- Un **cliente remoto** que puede ser un equipo con Windows o Linux.
- Un router **ISP** simulando Internet entre ambos.
- Una LAN interna detrás del servidor para la cual se proporciona acceso.

### Dispositivos utilizados

- Router/CPE actuando como servidor L2TP.
- Cliente Windows o Linux con soporte nativo de L2TP/IPSec.
- Router ISP.

## Configuración implementada

- **VPN Client‑to‑Site** usando L2TP sobre IPSec con IKEv1.

## Explicación técnica

### ¿Qué es una VPN Client‑to‑Site?

Es una VPN que permite a un cliente individual (usuario remoto) conectarse a la red corporativa. A diferencia de una VPN site‑to‑site, que une dos redes, la client‑to‑site autentica y cifra el tráfico de un único dispositivo.

### ¿Cómo funciona L2TP?

L2TP (Layer 2 Tunneling Protocol) crea un túnel de capa 2 entre el cliente y el servidor. No proporciona cifrado por sí mismo; por ello se combina con IPSec para proteger la capa 3. L2TP encapsula tramas PPP y puede transportar múltiples protocolos.

### ¿Por qué L2TP se combina con IPSec?

IPSec añade seguridad (confidencialidad, integridad) al túnel L2TP. El proceso L2TP/IPSec emplea IKE para negociar las claves y luego crea un túnel L2TP dentro de la conexión IPSec. Esto aprovecha la facilidad de configuración de L2TP y la robustez de IPSec.

### Proceso de conexión del cliente al servidor VPN

1. El cliente inicia una negociación IKEv1 con el servidor IPSec utilizando autenticación (pre‑shared key o certificados).
2. Se establece la SA IPSec y se crea el túnel seguro.
3. Sobre este túnel, se inicia la sesión L2TP, que pide credenciales PPP al servidor.
4. Una vez autenticado, el cliente recibe una dirección IP de la LAN remota y puede acceder a recursos internos.

### Diferencias entre VPN Client‑to‑Site y Site‑to‑Site

- **Client‑to‑Site**: une un solo dispositivo a la red; el tráfico pasa a través de un servidor central. Requiere autenticación individual y suele utilizar protocolos como L2TP, SSL/TLS o IKEv2.
- **Site‑to‑Site**: conecta dos redes completas y es transparente para los usuarios finales, que no requieren configuración individual.

### Casos de uso en empresas

- Teletrabajo y acceso remoto de empleados.
- Usuarios móviles que necesitan conectarse a la red corporativa.
- Sucursales pequeñas sin infraestructura permanente.

## Pasos generales de configuración

1. Configurar IKEv1 en el servidor con la clave pre‑compartida y políticas de transform.
2. Habilitar L2TP en el servidor, definir pool de direcciones para clientes y métodos de autenticación PPP.
3. Configurar el firewall/NAT para permitir UDP 500, 4500 y 1701.
4. En el cliente, crear una conexión VPN L2TP/IPSec apuntando a la IP pública del servidor y usar credenciales.
5. Verificar que el túnel se establece correctamente y el cliente obtiene una IP.

## Funcionamiento de los protocolos utilizados

- **L2TP**: establece un túnel de capa 2 que transporta PPP.
- **IPSec**: proporciona cifrado del túnel y se encarga de la negociación de claves mediante IKEv1.

## Galería

Agregar aquí las imágenes de la topología y configuraciones del laboratorio.

![Topología](images/topologia.png)

## Tecnologías Utilizadas

- L2TP
- IPSec
- IKEv1

## Conclusión técnica del laboratorio

La VPN Client‑to‑Site es una solución efectiva para proporcionar acceso remoto seguro. L2TP sobre IPSec combina facilidad de configuración con seguridad robusta, permitiendo a los clientes autenticarse y conectarse rápidamente. Esta arquitectura es ideal para teletrabajo y usuarios móviles que requieren acceso a la red interna sin establecer una infraestructura de sitio permanente.

---

## Instrucciones para subir a GitHub

```bash
git init
git add .
git commit -m "Documentación del laboratorio VPN"
git branch -M main
git remote add origin https://github.com/FAVA-007/-PR-5-L2TP-Cliente-L2TP-Windows-o-Linux-
git push -u origin main
```
