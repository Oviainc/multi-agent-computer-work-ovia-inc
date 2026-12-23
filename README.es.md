# Multi-Agent Computer Work, un original de OVIA

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio: sistemas que responden, aprenden, crean, sumergen, aseguran y duran, todo gestionado de principio a fin.

## Qué es este programa

Un solo hogar para el programa de trabajo informático multiagente: agentes que trabajan en ordenadores reales, en Windows, macOS y Linux, que manejan escritorios, navegadores y terminales, y que ejecutan sesiones de código en paralelo, bajo un mismo conjunto de reglas de control y una misma arquitectura de conexión. Este repositorio guarda el mapa del programa, la matriz multiplataforma y las reglas bajo las que corre el trabajo. Las piezas en sí viven en sus propios repositorios, enlazados abajo. Nada aquí es todavía un producto terminado: es el andamiaje alrededor del cual se organiza el programa, y los documentos dicen con claridad qué está verificado, qué es diseño y qué sigue abierto.

## Las piezas ya en movimiento

- **NOCA** (fork: https://github.com/Oviainc/noca-ovia-inc, bifurcado el 22 de diciembre de 2026). Un agente de uso de ordenador con los controles fuera del modelo: el agente corre en un entorno aislado, planifica y actúa con herramientas de escritorio, navegador y terminal sobre una máquina destino aislada, y trabaja bajo aprobaciones de herramientas y con un registro de acciones grabado. Veredicto del fork: conservar como referencia, a la espera de la evaluación de uso. Apache 2.0 en origen.
- **Switch** (fork: https://github.com/Oviainc/switch-ovia-inc, bifurcado el 23 de diciembre de 2026). Salas de proyecto compartidas para agentes de código: compañeros de equipo de IA de código abierto que trabajan junto a un equipo en Slack, Teams, Discord, Telegram y Mattermost, con una consola que se instala en macOS, Windows y Linux y un servidor que puede autoalojarse. Veredicto del fork: conservar como referencia; la licencia en origen (Apache 2.0 más Commons Clause) prohíbe vender el software o un derivado, así que el fork es una referencia de diseño, no una base de construcción.
- **Agent of Empires** (fork en preparación el 23 de diciembre de 2026; enlace por añadir: https://github.com/Oviainc/agent-of-empires-ovia-inc). Sesiones de agentes de código en paralelo con aislamiento por worktrees de git, vigiladas desde un panel de terminal tmux y un panel web servido por la propia herramienta. Corre en Linux y macOS, y en Windows mediante WSL2.

## La capa de conexión: el túnel

El programa se organiza alrededor de un túnel, a la manera de las sesiones remotas de ConnectWise. Cada máquina del programa, Windows, macOS o Linux, ejecuta un agente pequeño que se conecta hacia fuera, por un túnel, hasta un único punto central de sesión. La conexión parte del lado de la máquina, así que una máquina es alcanzable y manejable sin acceso entrante, sin puertos abiertos y sin estar en la misma red que el operador. Cada máquina lleva su propia identidad en el punto central, y las sesiones se abren contra esa identidad.

El túnel es una regla de diseño del programa, no un componente construido. Ninguna de las tres piezas de arriba lo aporta por sí sola: NOCA espera a sus controladores alcanzables por servicios HTTPS en la máquina destino, y las sesiones de Agent of Empires se quedan en la máquina anfitriona donde corren. Cerrar ese hueco es la razón de ser de este repositorio.

## La capa de sesión: controles de manejo y chat directo

Una sesión por el túnel lleva dos cosas lado a lado: los controles de manejo (escritorio, navegador, terminal, o una sesión de agente de código, según la pieza) y un canal de chat directo dentro de la propia sesión. El operador puede hablar directamente con la sesión de la máquina, y con quien esté sentado frente a esa máquina, sin cambiar a otra herramienta, como el chat viaja dentro de una sesión de soporte remoto de ConnectWise. El chat forma parte del registro de la sesión: queda registrado con la evidencia de la sesión, así que lo dicho queda junto a lo hecho. Como el túnel, el canal de chat en sesión forma parte de la arquitectura alrededor de la cual se organiza este repositorio, no un componente ya construido.

## Reglas de control

Las reglas de control vienen del trabajo de NOCA y se aplican a todo el programa, por encima del túnel:

- **Sin credenciales dentro del entorno aislado del agente.** Las credenciales de los proveedores quedan fuera del entorno aislado y llegan al trabajo por un enrutador o una puerta equivalente, nunca como archivos o valores que el propio agente guarda.
- **Aprobación ligada a la acción exacta.** Una aprobación cubre la acción específica mostrada, no una clase de acciones ni la sesión en su conjunto.
- **Evidencia antes de cerrar una tarea.** Una tarea se cierra sobre evidencia registrada: el rastro de acciones, el registro de sesión, el registro del chat y el resultado, abiertos a inspección.
- **Destinos desechables para las pruebas.** Los experimentos corren contra cuentas destino o máquinas virtuales desechables, así que una prueba puede descartarse entera.

## La matriz

La matriz multiplataforma es la columna vertebral del programa y vive en [MATRIX.es.md](MATRIX.es.md): una fila por pieza, su posición en Windows, macOS y Linux, qué puede manejar y las reglas de control que se le aplican. Las celdas descansan en los registros de fork verificados; todo lo aún no verificado se marca como tal en lugar de rellenarse por suposición.

## Historia

El programa nació de tres llegadas en dos días. NOCA llegó primero, bifurcado el 22 de diciembre de 2026 por una orden de bifurcarlo y ver cómo usarlo, y trajo consigo la forma de control: un agente en un entorno aislado, credenciales fuera, aprobaciones sobre las acciones y un rastro registrado que un evaluador puede leer. Switch siguió el 23 de diciembre de 2026, trayendo salas compartidas donde agentes y personas trabajan en las mismas plataformas de chat, y Agent of Empires llegó el mismo día, trayendo sesiones de código en paralelo mantenidas separadas por worktrees. Cada pieza resuelve una capa distinta del mismo problema, y cada una supone que las máquinas sobre las que trabaja son simplemente alcanzables. La decisión de Ja del 23 de diciembre de 2026 nombró la capa que faltaba: la conexión debería ser un túnel, como ConnectWise, con el chat dentro de la sesión. Este repositorio es donde las piezas, la matriz y esa arquitectura de conexión se mantienen juntas como un solo programa, para que la próxima construcción parta de un mapa en lugar de tres forks separados.

¿Preguntas?

Licencia: Libre de ejecutar y de leer. Cualquiera puede descargar, ejecutar y leer este repositorio, incluso dentro de una empresa, sin coste. La redistribución, la reventa, el alojamiento como servicio y la integración en un producto de pago necesitan una licencia escrita de OVIA. Copyright OVIA. Todos los demás derechos reservados.
