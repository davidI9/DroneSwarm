# DroneSwarm

Enjambre de drones simulados sobre ROS 2 que, sin coordinador central, replica en tiempo real la forma de una mano. Cada dron se mueve por descenso de gradiente sobre una teselación de Voronoi centroidal (CVT).

Esta es la rama `main`: la red usa DDS (Fast DDS, el RMW por defecto de ROS 2) sobre un overlay VXLAN montado encima de Tailscale, para que el descubrimiento multicast de DDS llegue del portátil a las VMs de la torre. La rama `zenoh-version` resuelve el mismo problema con `rmw_zenoh_cpp` y un router en cada extremo. La teoría está en `docs/teoria.md` y el montaje de la red, paso a paso, en `VIRTUALNETWORK.md`.

La mano la publica la mano falsa (`fake_hand`), estática o abriendo y cerrando el puño. El nodo de visión con cámara (issue #7) no está implementado.

## Requisitos

- [pixi](https://pixi.sh) en cada máquina que ejecute algún proceso: el cliente y cada VM (y el host de la torre, si ejecuta nodos). Pixi instala ROS 2 y las demás dependencias.
- Tailscale en el cliente y en el host de la torre, los dos en el mismo tailnet. Las VMs no lo necesitan.
- En la torre, un hipervisor (libvirt, VirtualBox…) cuyas VMs se puedan conectar a un bridge del host.

En cada máquina, una vez clonado el repositorio:

```bash
pixi run build
```

## La red: overlay VXLAN sobre Tailscale

Tailscale transporta IP unicast, pero no el multicast que DDS usa para descubrir a los demás participantes. Por eso se monta encima una red de capa 2 con VXLAN, en la que el portátil, el host de la torre y las VMs están en la misma LAN virtual, `10.200.0.0/24`, con MTU 1230 (los 1280 de Tailscale menos los 50 de VXLAN).

| Máquina | Interfaz del overlay | IP |
|---|---|---|
| Torre (host) | `br-swarm` (bridge, con `vxlan0` dentro) | 10.200.0.1 |
| Portátil | `vxlan0` | 10.200.0.2 |
| VM 1, VM 2, … | la NIC conectada a `br-swarm` (`ens3`…) | 10.200.0.11, .12, … |

Los scripts necesitan las IPs de Tailscale de las dos máquinas (`tailscale ip -4` en cada una). Ninguno toca Tailscale ni el cortafuegos: si UFW está activo y le falta una regla, el script la escribe en un aviso.

**Torre**, primero:

```bash
sudo scripts/red-servidor.sh <ip_tailscale_torre> <ip_tailscale_portatil>          # up
sudo scripts/red-servidor.sh <ip_tailscale_torre> <ip_tailscale_portatil> status
```

Crea `br-swarm` y el extremo VXLAN hacia el portátil. El bridge tiene que existir antes de arrancar las VMs que lo usan.

**Cada VM**: una NIC conectada al bridge `br-swarm` (en libvirt, `<interface type='bridge'>` con `<source bridge='br-swarm'/>` y `<mtu size='1230'/>`), y dentro de la VM:

```bash
sudo ip addr add 10.200.0.11/24 dev ens3   # .12, .13… en las siguientes
sudo ip link set ens3 mtu 1230
sudo ip link set ens3 up
```

**Portátil**:

```bash
sudo scripts/red-cliente.sh <ip_tailscale_portatil> <ip_tailscale_torre>           # up
sudo scripts/red-cliente.sh <ip_tailscale_portatil> <ip_tailscale_torre> status
```

Crea `vxlan0` con la IP 10.200.0.2 y lleva el multicast por él.

Para comprobar que el multicast cruza: `pixi run ros2 multicast receive` en una VM y `pixi run ros2 multicast send` en el portátil. La VM debe recibir el mensaje de 10.200.0.2.

Para desmontar, la acción `down` de cada script. Nunca tira Tailscale.

Los detalles (cortafuegos del bridge, NIC NAT de las VMs, medir el MTU, la alternativa con WireGuard) están en `VIRTUALNETWORK.md`.

### Perfil de Fast DDS (opcional)

DDS anuncia todas las IPs de la máquina. Si una VM conserva su NIC NAT (192.168.122.x en libvirt), el portátil intenta hablar con ella por esa IP, que no alcanza, y el síntoma es que `ros2 topic list` ve los topics pero `ros2 topic echo` no recibe datos. El perfil `config/fastdds_overlay.xml` restringe el tráfico UDP de DDS a las interfaces del overlay. Se activa en cada terminal, antes de `pixi run …`:

```bash
export FASTDDS_DEFAULT_PROFILES_FILE="$PWD/config/fastdds_overlay.xml"
```

- Nombra `vxlan0`, `br-swarm` y `ens3`; cada máquina usa la que tiene. Si en tu VM la NIC del overlay se llama de otra forma (`ip -br addr`, la que tiene la 10.200.0.x), cambia `ens3` en el XML.
- Actívalo solo con el overlay ya levantado. Si Fast DDS escribe `All whitelist interfaces were filtered out`, esa máquina no tiene ninguna de las interfaces del perfil y sus nodos no se comunican con nadie.
- Sin el perfil todo funciona igual si las VMs no tienen otra NIC con IP.

## Levantar cada máquina

Todas las máquinas con el mismo `ROS_DOMAIN_ID` (o ninguna lo define). Cada proceso va en su propia terminal.

### VM

```bash
pixi run drone 3                                          # un dron, en su terminal
pixi run drone 3 "-p spawn_x:=1.0 -p spawn_y:=0.0 -p spawn_z:=1.0"
scripts/launch_swarm.sh 10 100                            # drones 100..109 de golpe
```

Varios drones conviven en la misma VM, cada uno con su nodo `drone_<id>`. Los `drone_id` tienen que ser únicos en todo el enjambre: si dos drones comparten id, terminan con un error fatal en cuanto reciben el estado del otro. `launch_swarm.sh` deja los logs en `log/drones/` y cierra todos sus drones con Ctrl+C.

### Cliente (portátil)

```bash
pixi run fake-hand animated     # o `static`
pixi run swarm-view
pixi run rviz                   # en Arch y similares: pixi run rviz-arch
```

Los drones solo publican su estado. Las esferas que pinta RViz2 las publica la vista del enjambre (`swarm-view`) en el propio portátil: sin ella, RViz2 muestra la mano pero no los drones.

Con muchos drones conviene agrandar la mano, porque dos drones nunca se acercan a menos de `r_safe` (0.3 m): `pixi run fake-hand animated "-p scale:=8.0"`.

## Probar todo en el portátil, sin torre

No hace falta el overlay ni el perfil de Fast DDS: en una sola máquina, DDS se descubre solo.

```bash
pixi run fake-hand animated
scripts/launch_swarm.sh 5       # drones 0..4, en segundo plano
pixi run swarm-view
pixi run rviz
```

## Guion de la defensa

Con el cliente mostrando el enjambre en RViz2 y los drones ya sobre la mano (en el despliegue real o en el portátil). Cada dron suelto va en su propia terminal.

1. **Dron caído: su hueco se rellena.** Lanza un dron aparte, espera a que se coloque y ciérralo con Ctrl+C:

   ```bash
   pixi run drone 99
   ```

   Pasado `neighbor_timeout` (0.5 s), los demás lo dan por caído y se reparten su parte de la mano. Para tirar una VM entera, apágala: el efecto es el mismo con todos sus drones.

2. **Dron tardío: se integra en la figura.** Con el enjambre ya formado, lanza uno nuevo:

   ```bash
   pixi run drone 100
   ```

   Recibe la última mano nada más conectarse (la QoS de `/hand/landmarks` es TRANSIENT_LOCAL), se dirige a ella y el enjambre se reorganiza para hacerle sitio.

3. **Dos drones en el mismo punto: se separan.** Lanza dos drones con el mismo spawn:

   ```bash
   pixi run drone 200 "-p spawn_x:=0.0 -p spawn_y:=0.0 -p spawn_z:=1.0"
   pixi run drone 201 "-p spawn_x:=0.0 -p spawn_y:=0.0 -p spawn_z:=1.0"
   ```

   La ruptura de simetría los desplaza unos centímetros en direcciones distintas, derivadas de su id, y la capa de seguridad no deja que se acerquen a menos de `r_safe`.

4. **`drone_id` duplicado (extra).** Lanza un dron con un id que ya existe, por ejemplo `pixi run drone 0` con `launch_swarm.sh` en marcha: los dos drones con id 0 terminan con un error fatal.

## Tests

```bash
pixi run test          # gtest del dron y pytest del cliente
```
