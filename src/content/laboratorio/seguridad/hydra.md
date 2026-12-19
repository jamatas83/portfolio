---
title: "Hydra: fuerza bruta de credenciales"
description: "Mis apuntes sobre Hydra, herramienta de ataque de fuerza bruta a credenciales en servicios de red."
status: "Apuntes · provisional, se ampliará"
---
Hydra es una herramienta de línea de comandos para hacer **fuerza bruta de credenciales** contra servicios de red: prueba combinaciones de usuario y contraseña contra protocolos como SSH, RDP, SMB, FTP, MySQL o formularios web, hasta dar con una válida. Es de las que más se usan en pentesting porque cubre muchísimos protocolos y es rápida de configurar. La utilizo para comprobar si un servicio expuesto tiene credenciales débiles, siempre en entornos que yo controle.

Estos son los apuntes que redacté cuando estaba estudiando la eJPT. Más adelante ampliaré esta página con ejemplos de escaneos que haya hecho yo, con sus capturas y resultados, siempre en entornos controlados: máquinas de HackTheBox o TryHackMe, o laboratorios locales con máquinas virtuales.

## Parámetros que podemos especificar al usar la herramienta Hydra

* **-l**: usuario (solamente uno).
* **-L**: lista de usuarios en fichero .txt, con formato de un usuario por fila.
* **-p**: contraseña (solamente una).
* **-P**: lista de contraseñas en fichero .txt, con formato de una contraseña por fila.
* **-s**: puerto a atacar (si no lo ponemos, atacará el puerto por defecto del protocolo especificado).
* **-t**: número de tareas simultáneas, por defecto 16. Podemos reducir este número para causar un impacto menor en la máquina víctima, con el fin de evitar posibles errores en dicha máquina que puedan llegar a delatarnos como atacantes.

## Sintaxis

```shell
hydra -l usuario -p contraseña 10.10.10.10 smb -t 200 -s 445
```

```shell
hydra -L /usr/share/wordlists/common_users.txt -P /usr/share/wordlists/unix-passwords.txt -t 8 rdp 10.10.10.10 -s 3333
```

Estos son solo dos ejemplos de una posible sintaxis para Hydra, sin embargo habrá que adaptarla al contexto del ataque que estemos haciendo, la máquina víctima, el protocolo a atacar, etc etc.

## Mi regla

Solo contra **entornos míos o con autorización explícita**: HackTheBox, TryHackMe o laboratorios locales con máquinas virtuales. Nunca contra servicios de terceros.

## Próximo paso

Publicar aquí ejemplos de ataques que yo haya lanzado en esos entornos, con capturas de pantalla y los resultados comentados.