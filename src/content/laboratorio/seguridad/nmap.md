---
title: "Nmap: parámetros y escaneo"
description: "Mis apuntes de Nmap redactados mientras estudiaba la eJPT."
status: "Apuntes · provisional, se ampliará"
---
Estos son los apuntes que redacté cuando estaba estudiando la eJPT, con los parámetros de Nmap que más uso y un par de ejemplos. Los dejo aquí como base de la sección de seguridad; la ampliaré con más herramientas y prácticas a medida que avance.

## Parámetros de nmap

- **-sn**: realiza un barrido ping para comprobar los equipos conectados a la red (los sistemas Windows probablemente no aparecerán), especificándole una dirección de broadcast con la máscara de subred en notación CIDR (192.168.1.0/24).
- **-PS**: realiza un **SYN PING** para comprobar si el host objetivo está activo o no, pero **NO** realiza un escaneo de puertos. Lo usaremos en conjunción con el parámetro **-sn** para indicar precisamente que queremos realizar un host discovery.
- **-PA**: realiza un ACK PING, consistente en el envío de un paquete TCP con la flag ACK activa, aunque no es muy recomendable porque este tipo de paquetes son bloqueados en muchas configuraciones de red.
- **-PE**: realiza únicamente un barrido ping o ICMP Echo Request, eliminando todo otro tipo de paquetes enviados como por ejemplo ARP o TCP SYN. Se debe utilizar en conjunto con **-sn** para el descubrimiento de hosts.
- **-Pn**: deshabilita el host discovery, que principalmente realiza un ping al objetivo para comprobar si está disponible.
- **-p**: especifica un puerto o rango de puertos a escanear, por ejemplo -p 80. En caso de que queramos escanear todo el rango de puertos disponible, podemos utilizar **-p-** o **-p 1-65535**.
- **-F**: realiza un *fast scan* lo cual quiere decir que únicamente escanea los 100 puertos más comunes.
- **-f**: se utilizan paquetes fragmentados para el escaneo, para evitar la detección por parte de los IDS.
- **-O**: sirve para que nmap intente discernir qué sistema operativo está corriendo el host objetivo. Si añadimos el parámetro **--osscan-guess** nmap hará una detección más agresiva del sistema operativo del host objetivo.
- **-sV**: indica a nmap que muestre las versiones de los servicios que se están ejecutando en los puertos abiertos del host objetivo. Si añadimos el parámetro **--version-intensity 0-9** nmap realizará una detección más precisa de la versión del servicio que corre en un determinado puerto, siendo 0 la intensidad menor y 9 la mayor. Por supuesto, cuanto más preciso queramos que sea, más tiempo tardará en realizar el escaneo.
- **-sU**: indica a nmap que se quiere realizar un escaneo de los puertos UDP en lugar de los TCP.
- **-sC**: ejecuta una lista de los scripts por defecto de nmap en los puertos abiertos, con el objetivo de obtener más información sobre los servicios que corren en los puertos abiertos del host objetivo.
- **-sS**: con este parámetro se realiza un escaneo TCP SYN sigiloso.
- **-sT**: TCP Connect Scan, en este caso se completa el three way handshake, haciendo el escaneo mucho más ruidoso, por lo que es preferible realizar el TCP SYN Scan.
- **-sA**: ACK Scan, en el que nmap envía un paquete con la flag ACK activa al host objetivo, lo cual permite a nmap decirnos cuando un puerto está abierto y/o no filtrado.
- **-D**: sirve para especificar una dirección IP distinta a la nuestra como atacantes, por ejemplo la del router o gateway de la red, para enmascarar nuestra presencia.
- **-A**: básicamente agrupa los parámetros -sV, -sC y -O en un único parámetro. Estas son las opciones de escaneo agresivo por defecto (Aggressive Scan Options).
- **-T0-5**: este parámetro puede acompañarse de un valor que va desde 0 a 5. El parámetro -T indica el "timing" del escaneo, siendo 0 el más lento y 5 el más rápido. Asimismo tienen nombres asignados, de menor a mayor agresividad: paranoid, sneaky, polite, normal, aggressive e insane. Así, un T menor será más lento pero aumentará la seguridad del escaneo en pos de no ser detectados por sistemas de detección de intrusiones en el host objetivo.
- **-oN (fichero.txt)**: guarda el resultado del escaneo en formato normal, usualmente un fichero .txt, que le indicaremos seguidamente, y se guardará en el directorio de trabajo actual.
- **-oX (fichero.xml)**: guarda el resultado del escaneo en formato xml en un fichero de extensión .xml que le indicaremos y se guardará en el directorio de trabajo actual.
- **-oG**: guarda el resultado del escaneo en formato grepeable, por si lo tenemos que pasar como argumento de entrada a grep para filtrar los datos obtenidos.
- **-oS**: formato script kiddie, es de coña y no lo vamos a usar xD.
- **-oA**: guarda el output en los tres formatos principales de salida de nmap.
- **-v**: este parámetro es el *verbose* de nmap, que hace que la aplicación vaya mostrando información por pantalla según va descubriéndola. Se puede aumentar la "verbosidad" añadiendo más "v", por ejemplo -vv o -vvv. Este parámetro se suele indicar al final del comando.

## Ejemplo de escaneo rápido

```shell
nmap -sn -PS 21,22,25,80,445,3389,8080 -T4 IPobjetivo
```

Este es un escaneo muy rápido (estamos usando la plantilla de tiempo T4) para el descubrimiento de hosts, que nos dirá si un host está activo o los hosts que están activos dentro de una red o un rango de IPs que especifiquemos. Por supuesto, podemos personalizar los puertos escaneados y el resto de opciones, como por ejemplo añadir el parámetro **-PU** que realizará un escaneo de los puertos UDP sobre los que corren algunos servicios como netbios, DNS, etc.

## Mi regla

Todo lo que pruebo, sólo sobre **sistemas míos o con autorización explícita**. Escanear a terceros por curiosidad no es aprender seguridad, es meterse en un problema.

## Próximo paso

Montar máquinas de laboratorio y publicar ahí ejemplos reales de escaneo con mi interpretación de los resultados.