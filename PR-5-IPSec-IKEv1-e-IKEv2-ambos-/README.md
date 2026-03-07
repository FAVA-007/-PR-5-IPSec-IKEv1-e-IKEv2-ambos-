# PR-5 IPSec IKEv1 e IKEv2 - ambos

## Introducción del laboratorio

En este laboratorio se documenta la configuración de diferentes variantes de VPN site‑to‑site entre routers. El objetivo es comparar implementaciones basadas en políticas, enrutamiento y el uso de túneles GRE protegidos, utilizando tanto IKEv1 como IKEv2. Se busca comprender sus diferencias operativas y de rendimiento.

## Topología de red

La topología emplea:

- Dos routers en extremos de la VPN que actúan como peers.
- Un router ISP simulando Internet.
- LANs detrás de cada peer para generar tráfico.

Cada par de routers establece un túnel IPSec a través del ISP, protegiendo el tráfico entre sus respectivas LANs.

### Dispositivos utilizados

- Routers Cisco (peers).
- Router ISP.
- Switches/hosts en cada LAN.

## Configuraciones implementadas

1. **VPN Site‑to‑Site punto a punto basada en políticas** usando IPSec con IKEv1.
2. **VPN Site‑to‑Site punto a punto basada en políticas** usando IPSec con IKEv2.
3. **VPN Site‑to‑Site basada en enrutamiento** usando IPSec (protocolo de enrutamiento dinámico sobre el túnel).
4. **VPN Site‑to‑Site con túnel GRE protegido con IPSec**.

## Explicación técnica

### ¿Qué es una VPN Site‑to‑Site?

Es una red privada virtual que conecta dos redes físicas distintas de manera permanente, permitiendo que dispositivos de una LAN accedan a la otra como si estuvieran en la misma red local.

### ¿Cómo funciona IPSec?

IPSec proporciona confidencialidad, integridad y autenticación mediante encapsulado de paquetes IP. Consiste en dos modos principales: *transport* y *tunnel*; en VPNs se usa generalmente *tunnel* para encapsular todo el paquete IP.

### Diferencias entre IKEv1 e IKEv2

- **IKEv1**: versiones antiguas con fases 1 y 2, más configuraciones manuales y vulnerabilidades conocidas.
- **IKEv2**: simplifica la negociación, soporta movilidad y multihoming, mayor resiliencia y menos instrucciones de configuración.

### VPN basada en políticas vs enrutamiento

- **Basada en políticas**: el tráfico protegido se define con listas de acceso (ACL) que especifican qué pares de direcciones deben cifrarse. Es estática y no aprende rutas.
- **Basada en enrutamiento**: utiliza un protocolo de enrutamiento dinámico (e.g., OSPF, EIGRP) sobre el túnel; las rutas se aprenden automáticamente, lo que facilita el escalamiento.

### Funcionamiento de un túnel GRE

GRE (Generic Routing Encapsulation) es un protocolo de tunelización que encapsula paquetes de distinto tipo dentro de un encabezado IP. Al crear un túnel GRE entre dos routers, se puede transportar tráfico de múltiples protocolos.

### ¿Por qué GRE se combina con IPSec?

IPSec no soporta multicast o protocolos de enrutamiento dinámico por sí mismo; al encapsular tráfico en GRE, se puede proteger dicho tráfico con IPSec, permitiendo que protocolos de enrutamiento, IPv6 o cualquier otro tipo de paquete atraviesen la VPN.

### Ventajas y desventajas de cada método

| Método | Ventajas | Desventajas |
|--------|----------|-------------|
| Políticas IKEv1 | Compatibilidad amplia, configuración simple | Menos seguro, no aprende rutas dinámicas |
| Políticas IKEv2 | Mejor seguridad, negociación más rápida | Requiere equipos modernos |
| Enrutamiento dinámico | Convergencia automática, escalable | Mayor complejidad de configuración |
| GRE + IPSec | Soporta multicast/protocolos, flexibilidad | Overhead adicional, más configuración |

## Pasos generales de configuración

1. Establecer direcciones IP en interfaces físicas.
2. Definir listas de acceso para tráfico protegido (políticas).
3. Configurar los parámetros de IKEv1/IKEv2 (ISAKMP, versiones, autenticación).
4. Configurar transform sets o proposals y crypto maps.
5. Si se usa enrutamiento, habilitar un protocolo dinámico sobre el túnel.
6. Para GRE, crear la interfaz tunnel, asignarle IP y encapsulación, luego aplicar IPSec.

## Funcionamiento de los protocolos utilizados

- **IPSec** cifra y/o autentica los paquetes según las políticas definidas.
- **IKE** negocia SA y maneja autenticación entre pares.
- **Protocolos de enrutamiento dinámico** intercambian rutas a través del túnel.
- **GRE** encapsula paquetes de capa 3 para permitir múltiples protocolos y multicast.

## Galería

Agregar aquí las imágenes de la topología y configuraciones del laboratorio.

![Topología](images/topologia.png)

## Tecnologías Utilizadas

- IPSec
- IKEv1
- IKEv2
- GRE
- Protocolos de enrutamiento dinámico

## Conclusión técnica del laboratorio

Se ha analizado cómo distintas aproximaciones a VPN site‑to‑site afectan la operatividad de la red. Las políticas son sencillas pero rígidas, enrutamiento dinámico facilita el crecimiento y GRE amplía las capacidades al soportar más tipos de tráfico. IKEv2 aporta mejoras significativas de seguridad y administración, mientras que IKEv1 sigue útil en entornos legacy. Elegir la configuración adecuada depende de los requisitos de seguridad, escalabilidad y compatibilidad de la organización.

---

## Instrucciones para subir a GitHub

```bash
git init
git add .
git commit -m "Documentación del laboratorio VPN"
git branch -M main
git remote add origin https://github.com/FAVA-007/-PR-5-IPSec-IKEv1-e-IKEv2-ambos-
git push -u origin main
```