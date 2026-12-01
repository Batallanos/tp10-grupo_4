# YoLo · Grupo 4

## Qué es?
YoLo es una app web básica la cual controla a un robot con el nombre de YoLo desde el navegador. Con ésta app podemos mover a YoLo con botones de movimiento y visualizar el punto de vista de YoLo mediante su camara.
Éste trabajo tambien representa el proyecto final entre Redes I y Software II.

## Integrantes y roles
- Batallanos Facundo: repositorio
- 

## Esquema de red
![Esquema de red](img/esquema-red.png)

## Instalación
Para instalar esta aplicación web es necesario tener un editor extensible de código, de recomendación **VS Code**; Se puede descargar de manera gratuita por internet.

Una vez instalado nuestro editor extensible también es requerido instalar **Node.js** el cual permite leer un archivo  javascript, este programa es descargable mediante su página web oficial gratuitamente. Para ver si se instalo correctamente hay que ejecutar en la terminal `node -v` que muestra la version del node.

También debemos instalar **Git** para poder traer ésta app a nuestra pc. Es descargable gratuitamente en su página oficial, en la terminal de **VS Code** usamos `git --version`

Nos dirigimos al github de esta app y copiamos la dirección del repositorio. Dentro de una carpeta en **VS Code** ejecutamos en la terminal `git clone https://github.com/Batallanos/tp10-grupo_4.git`

Cuando instalamos Node viene en conjunto con **npm**, para ver si está instalado usamos de igual forma en la terminal `npm -v`. Si esta instalado ejecutamos `npm install` para instalar los paquetes declarados en package.json que no se encuentra en github

Para poder ejecutar la app en un servidor local debemos instalar mediante las extensiones de **VS Code** la extension **Live Server**.

## Cómo se usa

Abrí la carpeta en VS Code, clic derecho sobre `index.html` → **Open with Live Server**.
Dentro de la aplicación web veremos 5 botones descriptivos los cuales son para controlar a YoLo junto a una camara

## Captura
![La app funcionando](img/captura.png)