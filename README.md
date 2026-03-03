sockets
=======

Comunicacion en tiempo real entre procesos mediante sockets TCP/IP desarrollada en Python.

Descripcion
-----------
Implementacion de comunicacion bidireccional entre un cliente y un servidor utilizando sockets de red. El servidor escucha conexiones entrantes en un puerto definido y procesa los mensajes recibidos. El cliente se conecta al servidor y permite el envio de datos. Proyecto orientado a comprender los fundamentos de la comunicacion en red a bajo nivel.

Tecnologias
-----------
- Python
- Sockets TCP/IP (modulo socket de la biblioteca estandar)

Estructura
----------
- server.py     Servidor que acepta conexiones y recibe mensajes
- client.py     Cliente que se conecta al servidor y envia datos

Como ejecutar
-------------
1. En una terminal, iniciar el servidor: python server.py
2. En otra terminal, iniciar el cliente: python client.py

Autor
-----
Miqueas Zarate
github.com/cannedcoke
