# PR-5 DMVPN 1 Hub y 2 Spokes - Ambos

## Introducción del laboratorio

Este laboratorio tiene como objetivo demostrar la implementación de una red DMVPN (Dynamic Multipoint VPN) de nivel empresarial. Se configuraron dos variantes de la solución sobre la misma topología: fase 2 con IKEv1 y fase 3 con IKEv2. El propósito es comparar el comportamiento de los túneles, la escalabilidad y las mejoras de seguridad entre versiones de DMVPN.

## Topología de red

La estructura del laboratorio consta de:

- Un router central que actúa como **Hub**.
- Dos routers remotos como **Spokes**.
- Un router **ISP** que simula la red pública de Internet.
- Una LAN detrás de cada peer (Hub y Spokes) para generar tráfico de datos.

Cada peer se conecta al ISP y establece túneles DMVPN a través de la nube. La comunicación entre las LANs se protege con IPSec y se enruta dinámicamente.

### Dispositivos utilizados

- Routers Cisco (Hub y Spokes).
- Router ISP genérico (simulador).
- Switches/PCs en cada LAN (no representados en configuraciones de túnel).

## Configuraciones implementadas

1. **DMVPN Fase 2** con IKEv1 usando enrutamiento dinámico.
2. **DMVPN Fase 3** con IKEv2 usando enrutamiento dinámico.

Ambas configuraciones utilizan mGRE para crear interfaces multipunto, NHRP para resolución de direcciones y IPSec para cifrado de datos.

## Explicación técnica

### ¿Qué es DMVPN?

DMVPN es una arquitectura VPN que permite establecer conexiones IPsec dinámicas entre múltiples sitios (spokes) sin necesidad de configurar túneles de manera manual entre cada par. El Hub actúa como punto central para la señalización y la resolución, y los spokes pueden crear túneles directos (spoke‑to‑spoke) automáticamente cuando existe tráfico.

### Componentes de DMVPN

- **mGRE (multipoint GRE)**: Interfaz GRE que soporta múltiples destinos sobre la misma interfaz física, permitiendo que un router reciba tráfico de varios peers usando una sola IP.
- **NHRP (Next Hop Resolution Protocol)**: Protocolo utilizado por los spokes para registrar sus direcciones públicas en el hub y para resolver la dirección real de otro spoke cuando necesitan comunicarse directamente.
- **IPSec**: Protocolo de seguridad que cifra y autentica el tráfico GRE, protegiendo los datos mediante túneles seguros.

### Fase 2 vs Fase 3

- **Fase 2**: El hub continúa enviando el tráfico de inter‑spoke (túneles que cruzan el hub) usando una ruta *NBMA*. Los spokes normalmente usan una sola red mGRE, y el Hub reescribe la dirección de origen/destino para el intercambio.
- **Fase 3**: Mejora el encapsulado permitiendo rutas directas spoke‑to‑spoke sin intervención del hub una vez que NHRP ha resuelto la dirección. Usa un túnel mGRE con redireccionamiento en el hub, facilitando el uso de subredes diferentes entre spokes.

### Túneles directos entre Spokes

Cuando un spoke desea comunicarse con otro, solicita al hub la resolución NHRP de la dirección del otro spoke. El hub responde con la dirección pública real; a continuación, los spokes establecen un túnel IPSec GRE directo entre sí, reduciendo la latencia y la carga en el hub.

### IKEv2 vs IKEv1

IKEv2 es la versión más reciente del protocolo de intercambio de claves. Ofrece:

- Mejora en la negociación de SA (Security Association).
- Reconexión rápida y soporte nativo para movilidad.
- Seguridad reforzada y menos vulnerabilidades conocidas.

IKEv1 sigue siendo ampliamente soportado, pero IKEv2 es preferible en redes nuevas por su eficiencia y seguridad.

### Enrutamiento dinámico

Se emplea un protocolo de enrutamiento dinámico (por ejemplo, OSPF o EIGRP) sobre los túneles para permitir el aprendizaje automático de rutas entre las LANs. Esto simplifica la administración y mejora la convergencia en caso de cambios.

## Diferencias entre las configuraciones implementadas

- La fase 2 usa IKEv1 y presenta una topología donde los paquetes entre spokes pasan por el hub.
- La fase 3 usa IKEv2, permite túneles directos y soporta múltiples subredes sin reescritura IP.
- IKEv2 brinda mayor seguridad y flexibilidad, mientras que IKEv1 provee compatibilidad con equipos más antiguos.

## Pasos generales de configuración

1. Configurar direcciones IP en las interfaces de los routers y el ISP.
2. Crear las interfaces mGRE en Hub y Spokes, asignándoles direcciones virtuales.
3. Configurar NHRP en cada mGRE para registrar y resolver conocidos.
4. Establecer políticas de IPSec o mapas de transformaciones con IKEv1/IKEv2.
5. Configurar el protocolo de enrutamiento dinámico en todas las interfaces GRE.
6. Verificar estados de túneles, tablas NHRP y SAs IPSec.
7. Probar conectividad desde una LAN a otra.

## Funcionamiento de los protocolos utilizados

- **mGRE** encapsula paquetes IP dentro de GRE y los envía al destino, usando una única interfaz física.
- **NHRP** registra la dirección NBMA (normalmente la IP pública del spoke) en el hub; cuando otro spoke necesita comunicarse, usa NHRP para encontrar esa dirección.
- **IPSec** cifra el tráfico GRE según una política definida en IKE, proporcionando autenticación con certificados o claves pre‑compartidas.
- **IKEv1/v2** negocian las claves para IPSec, autenticando pares y acordando algoritmos de cifrado y hash.

## Galería

Agregar aquí las imágenes de la topología y configuraciones del laboratorio.

![Topología](images/topologia.png)

## Tecnologías Utilizadas

- IPSec
- IKEv1
- IKEv2
- DMVPN
- NHRP
- mGRE
- Enrutamiento dinámico (OSPF/EIGRP)

## Conclusión técnica del laboratorio

La implementación demuestra cómo DMVPN facilita la creación de VPN escalables y flexibles. La transición de fase 2 a fase 3 junto con IKEv2 reduce la complejidad del hub y mejora el rendimiento de la red. El uso de enrutamiento dinámico permite una administración más sencilla y una rápida adaptación a cambios de topología. DMVPN se posiciona como solución ideal para empresas con múltiples sucursales que necesitan comunicaciones seguras y de alto rendimiento.

---

## Instrucciones para subir a GitHub

```bash
git init
git add .
git commit -m "Documentación del laboratorio VPN"
git branch -M main
git remote add origin https://github.com/FAVA-007/-PR-5-DMVPN-1-Hub-y-2-Spokes---Ambos-
git push -u origin main
```
