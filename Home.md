# Lunes, 30-nov-2026

* Cursos IA:

https://cs50.harvard.edu/ai/weeks/

* https://see.stanford.edu/Course/CS229

* TODO
* Iearobotics: Categoria. Arreglar probando servos
* La foto felicitando al nuevo doctor no se ve en el móvil: https://obijuan.github.io/iearobotics-site/wiki/2008-11-21_Bitacora_Lectura_Tesis.html
* Revisar página picbootloader: https://obijuan.github.io/iearobotics-site/wiki/PIC_Bootloader.html
  - No parece una wiki desde el móvil. Hay algo que no está bien...



# TODO

* BCDstr: nombre para indicar un numero formado por dígitos BCD donde cada uno ocupa 1 byte. Así, el número 203 se codifica en BCDstr como una lista de 3 bytes más uno adicional para indicar el final: 0x02, 0x00, 0x03, ox10
* sprint_bcdstr(cad, bcd) --> Imprimir cadena BCD en cadena destino
* Bin2BCDstr(num, tam)
* Bin2_to_BCDstr(num): Convertir un numero binarii de 2 bits a cadena BCD
* Bin4_to_BCDstr


# 2026-Sep-25

## Blog
- [x] Primera entrada blog: zola y tema terminal
- [x] Poner post con enlaces a blog antiguo, videoblog y noticias antiguas
- [x] Entrada sobre Jornadas profesionales URJC
- [x] Entrada sobre Mujoco
- [x] Entrada sobre Zen
- [x] Subir vídeo PP a youtube

## Mujoco
- [ ] Ejemplo visagra actuada
- [ ] Primer unimod vertical con cajas
- [ ] Primer modulo plano, en configuración P
- [ ] Primer ejemplo programación: caja en caida libre (sin interfaz gráfica)

## Otros
- [ ] Empezar Learn‐math-python LOG. Un log para aprender matematicas usando python: Dibujo de funciones, interpolaciones...

# 2026-Sep-24

## Jornadas profesionales en la URJC

* [Horario profesores](https://github.com/Obijuan/My_notes/blob/main/2026-09-24/20260922-profes.pdf?raw=true)  
* [Programa Teleco](https://github.com/Obijuan/My_notes/blob/main/2026-09-24/jcp26-teleco-robosoft-cienciadatos.pdf?raw=true)  
* [Programa Completo](https://gregoriorobles.github.io/2026-jornada-carrera-profesional/programa.pdf?raw=true)  

# 2026-Sep-23

TODO:
- Crear Blog: repo github
- Instalar zola
- Crear primera entrada:
  - blog con zola...
- Añadir enlace a blog antiguo y noticias antiguas
- Añadir enlace a videoblog
- Añadir url blog en obijuan.github.io
- Otra entrada: motor fisico mujoco
- Entrada: movimiento PP en mujoco
  - Subir video a Youtube (privado)



# 2026-Sep-09

Pruebas en aula L3203

* ✅Entro en mi cuenta perfectamente 
* ✅Rars funciona
* ✅Aula virtual funciona
* ❌VNC

El puerto de vnc está cerrado

```bash
obijuan@f-l3203-pc00:~$ nmap -p 5900-5904 212.128.254.128
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-09-09 09:22 CEST
Nmap scan report for f-l3203-pc00.aulas.eif.urjc.es (212.128.254.128)
Host is up (0.000069s latency).

PORT     STATE  SERVICE
5900/tcp closed vnc
5901/tcp closed vnc-1
5902/tcp closed vnc-2
5903/tcp closed vnc-3
5904/tcp closed ag-swim

Nmap done: 1 IP address (1 host up) scanned in 0.03 seconds
obijuan@f-l3203-pc00:~$
```
Solo hay abiertos 2

```bash
obijuan@f-l3203-pc00:~$ nmap -F 212.128.254.128
Starting Nmap 7.94SVN ( https://nmap.org ) at 2026-09-09 09:22 CEST
Nmap scan report for f-l3203-pc00.aulas.eif.urjc.es (212.128.254.128)
Host is up (0.00014s latency).
Not shown: 98 closed tcp ports (conn-refused)
PORT    STATE SERVICE
22/tcp  open  ssh
111/tcp open  rpcbind
```


