<!-- Translation of docs/realtime.md. English text translated: git blob 35a30112811e26d056b5a2b9ba556d425f691552 (make docs-es-status lists the pages whose English changed since) -->

# Sobre el tiempo de ciclo y jitter

El bus EtherCAT funciona mediante el intercambio periódico y continuo de
mensajes. Ese periodo es el ciclo del bus, y los más habituales son 10 ms,
8 ms, 4 ms, 2 ms, 1 ms, 500 µs, 250 µs y 125 µs. Otros periodos son posibles,
pero quedan fuera de especificación para muchos dispositivos (por ejemplo, a
125 µs muchos servos solo admiten los modos cíclicos CSP/CSV/CST).

Hay varios modos de "anclarse" al tiempo del bus:

- **Free-run**: el esclavo trabaja con su propio ciclo interno, sin
  sincronizarse con el bus; solo exige que las tramas lleguen antes de que
  salte su watchdog (típicamente 100 ms), o pone sus salidas en estado seguro.
- **SM-sync**: el instante exacto lo determina la llegada de la trama
  EtherCAT.
- **DC-sync**: un ajuste más complejo entre el master y los relojes internos
  de los esclavos mantiene una idea precisa de cuál es el tiempo común y en
  qué momento de él se encuentra cada esclavo (para sincronismo de ejes,
  levas, seguimiento en alta frecuencia, etc.).

Para cada aplicación existe un ciclo suficiente: un bus a 2 ms o 1 ms debería
cubrir la gran mayoría. Alargar el tiempo de ciclo puede ser útil en redes grandes, con
muchos dispositivos EtherCAT; acortarlo beneficia las tareas de sincronismo.
Mide con tu carga real antes de elegir un tiempo de ciclo o de contar con un
margen concreto. Nota: acortar el ciclo para poder "capturar" señales de
cierta frecuencia, como encóders, PWM y otras detecciones por flanco, es por
lo general mala idea: se debe emplear un dispositivo EtherCAT adecuado, que
haga la captura y exponga los datos al bus sin depender del ciclo de este.

El ciclo tiene, por tanto, dos parámetros: su periodo, y cuánto se desvía
cada ciclo de su instante previsto, el jitter. En OdyCAT, el engine es un
proceso que el kernel despierta en cada ciclo con un temporizador. El jitter
es el retraso con que el sistema operativo lo despierta, y depende de su
carga, de las interrupciones y de cómo esté configurado el kernel: es lo que
ajustan los pasos de esta página.

Al igual que el tiempo de ciclo, el determinismo del ciclo debe ser el
suficiente para la aplicación. Si la aplicación está dominada por E/S,
variadores de frecuencia o servos en modo punto a punto o velocidad, un ciclo
de 4 ms podría ser suficiente: toda la red EtherCAT recibirá un comando cada
4 ms, y un retraso puntual de 1 ms no debería estropear nada (modo free-run).

Ciertos esclavos EtherCAT requieren, además, un sincronismo más estricto,
para su cómputo interno o para asegurar el timing de su actuación y sus
medidas. Esto no significa menor tiempo de ciclo, sino que disminuye la
tolerancia a que el ciclo se repita fuera de su instante teórico. Especialmente
en DC-sync, hay que asegurar que el ciclo se repita a tiempo para no tener
paradas por ello. Los problemas de jitter se manifiestan como averías difíciles de
perseguir, pues la máquina "funciona" siempre, solo que cada 1 o 100 horas,
aleatoriamente, algún esclavo EtherCAT entra en error de sincronización (ver
más abajo "Qué hace un ciclo tardío en OdyCAT").

Esta página muestra cómo reducir el jitter del ciclo del bus en la máquina
Linux en la que corre el engine: léela si necesitas un ciclo más corto, o si
ves ciclos saltados o dispositivos que salen de OP.

## ¿El problema es la planificación?

Antes de cambiar el tiempo de ciclo o culpar al jitter, mira en esta tabla de
dónde viene el problema:

| Lo que ves | Causa probable | Dónde mirar |
|---|---|---|
| Working counter incorrecto (`bus.wkc_ok` a false, eventos `wkc_wrong` en la traza) | Revisa primero cableado, conectores, alimentación de los esclavos y sus estados; los fallos de temporización también pueden afectar a la comunicación | [troubleshooting.md](troubleshooting.md), `ethercat slaves` |
| Ningún ciclo saltado, pero las salidas cambian tarde o de forma irregular | Tu script: trabajo pesado, llamadas bloqueantes, hilos que compiten por el GIL. Si la traza muestra la salida en el cable a tiempo pero el dispositivo actúa tarde, mira el dispositivo y su cableado | [Scripts](#scripts) más abajo |
| Las salidas de un módulo de E/S se congelan al cabo de un rato; sigue en OP y el WKC está bien | El módulo ha retenido un error de sincronización tras ciclos tardíos (modo síncrono con el SM) | [troubleshooting.md](troubleshooting.md): free-run |
| Los drives con DC salen de OP (`0x7500`, un `DeviceLostError` que menciona DC), eventos `cycles_skipped`, o necesitas un ciclo más corto | Planificación: el engine se despierta tarde | El resto de esta página |

La comprobación rápida: observa `Trace.skipped_cycles` mientras la máquina
trabaja con su carga real. Si se queda en 0, el engine no se despierta
tarde. La traza registra las salidas tal como el engine las envió, así que
también te dice cuándo salió una salida del PC.

## Qué hace un ciclo tardío en OdyCAT

El engine se despierta una vez por ciclo sobre una rejilla de tiempo
absoluta: el instante de cada ciclo se cuenta desde el arranque del engine,
no desde el final del ciclo anterior, así que un ciclo tardío no retrasa los
siguientes. Si el engine **se despierta medio periodo tarde o más**, se salta
los huecos perdidos en lugar de enviar tramas una detrás de otra (ver
[architecture.md](architecture.md)). A 1 kHz (1 ms) el engine tiene 500 µs de
margen; a 2 kHz (500 µs), 250 µs. El trabajo del propio ciclo lleva unos diez
microsegundos: lo que se come el margen es el tiempo que tarda el sistema
operativo en dejar correr al engine.

Un ciclo saltado retrasa el siguiente intercambio de salidas y entradas. Su
efecto depende del esclavo y de la máquina: incluso con E/S, una respuesta
retrasada puede importar a la aplicación. En un esclavo con `dc_sync` puede
dejar un periodo de Sync0 sin datos nuevos: pasado el límite del esclavo,
puede salir de OP (los drives suelen indicar `0x7500`) y Python recibe un
`DeviceLostError`.

La traza cuenta cada salto (`Trace.skipped_cycles`, eventos
`cycles_skipped`) y el engine imprime el total al pararse.

Un working counter (WKC) incorrecto es un diagnóstico distinto de un hueco
saltado. Revisa primero el cableado, la alimentación de los esclavos y sus
estados, y después investiga la temporización si hace falta (ver
[troubleshooting.md](troubleshooting.md)).

## Pasos, por orden de efecto

Estas son las opciones para que el engine se despierte a tiempo (es decir,
para reducir el jitter de las tramas). Los pasos 2 a 5 se pueden probar con
la máquina en marcha, sin reiniciar, y se pierden al reiniciar: pruébalos,
mide, y haz permanentes los que te quedes (última sección).

### 1. Ejecuta el engine con planificación de tiempo real

`SCHED_FIFO` y memoria bloqueada: ejecútalo con `sudo`, o concede
`CAP_SYS_NICE` y `CAP_IPC_LOCK` (ver [getting-started.md](getting-started.md)).
Pon `"require_rt": true` en la configuración para que el engine se niegue a
arrancar sin ellos en lugar de solo avisar. Comprobación:

```sh
ps -o pid,cls,rtprio,psr,comm -C odycat     # CLS FF, RTPRIO 80
```

Si `SCHED_FIFO` se rechaza incluso como root, el kernel está compilado con
planificación de grupos de tiempo real (`CONFIG_RT_GROUP_SCHED`, por ejemplo
el de Armbian). Con cgroups v2 no da tiempo real a ningún proceso fuera del
cgroup raíz, incluidos un servicio de systemd o una sesión de usuario.
Arranca con `rt_group_sched=0` en la línea de comandos del kernel (Armbian:
`extraargs=` en `/boot/armbianEnv.txt`); entonces `chrt -f 80 true` funciona
y el engine obtiene tiempo real.

### 2. Expropiación completa del kernel

Un kernel estándar de Debian está compilado con `PREEMPT_DYNAMIC` (`uname -v`)
pero arranca en modo *voluntary*: mientras otro proceso ejecuta código del
kernel (una llamada al sistema, un fallo de página), el engine no puede tomar
la CPU hasta que ese código llega a un punto de expropiación. Con carga, esto
es lo que hace que los ciclos lleguen tarde. Cambia a *full* en caliente con:

```sh
sudo cat /sys/kernel/debug/sched/preempt        # el modo activo está entre paréntesis
echo full | sudo tee /sys/kernel/debug/sched/preempt
```

### 3. Un núcleo propio para el engine

Fija el engine a una CPU, deja libre el otro hilo hardware de ese núcleo
(SMT) y ejecuta los scripts de Python en los demás núcleos:

```sh
cat /sys/devices/system/cpu/cpu7/topology/thread_siblings_list   # p. ej. 7,15: un núcleo
sudo taskset -c 7 odycat machine.json
taskset -c 0-5,8-13 python3 app.py                               # los scripts, en otros
taskset -cp $(pgrep -x odycat)                            # comprobación: "7"
```

Elige uno de los últimos núcleos en lugar del núcleo 0, que el kernel y la
mayoría de las interrupciones usan por defecto.

Además de retrasos más cortos, el engine conserva sus cachés, porque ningún
otro proceso de ese núcleo compite por ellas.

### 4. La interrupción de la tarjeta de red, al lado

Con el driver genérico de IgH (`ec_generic`), cada trama pasa por la
interrupción de red de la tarjeta EtherCAT. Llévala a un núcleo vecino para
que el núcleo del engine quede libre:

```sh
grep MASTER0_DEVICE /etc/sysconfig/ethercat       # la tarjeta, a menudo como dirección MAC
ip -br link | grep -i 00:11:22:33:44:55           # esa MAC: el nombre de la tarjeta, p. ej. enp5s0
grep enp5s0 /proc/interrupts                      # el número o números de IRQ de la tarjeta, p. ej. 51
echo 6 | sudo tee /proc/irq/51/smp_affinity_list
cat /proc/irq/51/effective_affinity_list          # comprobación: "6"
```

`irqbalance`, si está en marcha, vuelve a mover las interrupciones: páralo o
excluye esa IRQ. Las tarjetas con varias colas tienen una IRQ por cola.

### 5. Una frecuencia de CPU fija

Con el governor por defecto, la CPU se ralentiza cuando tiene poco que hacer
y vuelve a acelerar cuando llega trabajo, así que un ciclo puede empezar en
un núcleo que todavía va lento. El governor `performance` mantiene los
núcleos del engine a plena velocidad:

```sh
for c in 6 7 14 15; do
    echo performance | sudo tee /sys/devices/system/cpu/cpu$c/cpufreq/scaling_governor
done
```

### 6. Si el margen sigue siendo corto

- **Núcleo aislado.** Aun sin tus scripts, los hilos del kernel y el tick del
  temporizador siguen corriendo en la CPU del engine. Arranca con
  `isolcpus=managed_irq,domain,7,15 nohz_full=7,15 rcu_nocbs=7,15`.
- **Kernel `PREEMPT_RT`.** Debian incluye uno (`linux-image-rt-amd64`). Los
  módulos del kernel de IgH tienen que compilarse para él, y algunos drivers
  propietarios no lo soportan (el de NVIDIA, por ejemplo): compruébalo antes
  de instalarlo en una máquina con escritorio; en una sin escritorio encaja
  bien.
- **Un driver nativo de IgH para la tarjeta** (`ec_r8169`, `ec_igb`,
  `ec_e1000e`...) en lugar de `ec_generic`, cuando IgH soporta tu tarjeta en
  tu kernel: las tramas no pasan por la pila de red de Linux. Necesitas una
  tarjeta cuyo chip soporte ese driver.

### Deshacer los cambios en caliente

```sh
echo voluntary | sudo tee /sys/kernel/debug/sched/preempt
echo 0-15 | sudo tee /proc/irq/51/smp_affinity_list          # todas las CPU (aquí, 16)
for c in 6 7 14 15; do
    echo schedutil | sudo tee /sys/devices/system/cpu/cpu$c/cpufreq/scaling_governor
done
```

y arranca el engine sin `taskset`. Un reinicio también los deshace.

## Cómo medir tu máquina

- En el lado del engine, `Trace.skipped_cycles` y los eventos
  `cycles_skipped` dicen si el margen aguanta con tu carga real; haz
  funcionar la máquina con sus scripts todo el tiempo que puedas.
- `cyclictest` (paquete `rt-tests`) mide la latencia que da la plataforma
  por sí sola, sin OdyCAT.

Cambia una sola cosa cada vez y mide después de cada cambio: así sabrás qué
pasos necesita tu máquina.

## Esclavos con DC

Sync0 tiene que ser un múltiplo entero del ciclo del bus. Cuando el engine no
puede obtener planificación de tiempo real, o el margen es corto, da a los
esclavos con DC un Sync0 de varios ciclos del bus (ver
[configuration.md](configuration.md#sync-modes-and-a-master-without-real-time-scheduling)).
Los pasos anteriores son los que permiten que un drive funcione con un Sync0
de un solo ciclo del bus.

## Scripts

El engine no espera a los scripts, así que un script lento o bloqueado no
frena directamente su bucle de ciclo. Aun así, el engine puede ir tarde por
el sistema operativo, el hardware u otra carga. Un script también puede
perder ciclos por su cuenta: si hace trabajo pesado con bibliotecas como
OpenCV o numpy, dibuja con matplotlib o PyQtGraph, o habla con una base de
datos como SQLite o una caché tipo Redis, puede perder ciclos en el lado de
Python. Mantén el control sensible al tiempo separado del trabajo pesado. Qué
ocurre cuando un script se bloquea o se para está en
[uso previsto](intended-use.md).

Por ejemplo, en nuestro banco de pruebas a 2 kHz, cada uno de 300 scripts de
prueba que corrían a la vez y leían cada ciclo perdió alrededor del 28 % de
ellos (el 1,5 % a 1 kHz). Deja los bucles por ciclo para los pocos scripts
que los necesitan, y usa `Events` o la traza para el resto.

## Mantener los ajustes

Para información más detallada sobre la planificación de tiempo real,
consulta la documentación de tu distribución y la del maestro EtherCAT de
IgH.

Para que los pasos anteriores se mantengan tras reiniciar:

| Ajuste | Forma permanente |
|---|---|
| Expropiación completa | `preempt=full` en la línea de comandos del kernel (`GRUB_CMDLINE_LINUX_DEFAULT` en `/etc/default/grub`, y luego `sudo update-grub`) |
| CPU del engine | `taskset -c` en el comando que arranca el engine, o `CPUAffinity=` en su unidad de systemd |
| IRQ de la tarjeta | Una unidad o script de arranque que escriba `/proc/irq/<n>/smp_affinity_list` (el número de IRQ puede cambiar entre arranques: búscalo por el nombre de la tarjeta) |
| Governor | `cpufreq.default_governor=performance` en la línea de comandos del kernel |
| Núcleo aislado | `isolcpus=`, `nohz_full=`, `rcu_nocbs=` en la línea de comandos del kernel |
