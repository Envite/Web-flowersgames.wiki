# ¿Qué es Web-flowersgame?

Un proyecto para crear un juego de cultivo de flores basado en sus características genéticas.

## ¿Qué es este repositorio?

El repositorio principal del proyecto. Si quieres colaborar, tan solo has de clonarlo, empezar a trastear y enviar tus _pull requests_.

## ¿Cómo se organiza?

Según el [modelo de Vincent Driessen](http://nvie.com/posts/a-successful-git-branching-model/)

La rama permanente _master_ es la que contiene el código publicado del juego (aunque en las versiones actuales, pre-alfa, no sea exactamente así sino simplemente un punto estable del desarrollo). Cada _commit_ a la rama _master_ se puede considerar una versión nueva.

La rama permanente _develop_ es la que contiene el código de desarrollo que se integrará a la larga en _master_. Es la rama en la que normalmente se aceptarán _pull-requests_.

Las ramas temporales _release_ son las que contienen el código de desarrollo estable que se integrará en _master_. Se crean desde _develop_ cuando se considera adecuado, y se integra en _master_ una vez que es lo suficientemente estable. Los cambios en _release_ se integran además en _develop_.

Las ramas temporales _feature_ se crean desde _develop_ para implementar determinadas características, y terminan reintegrándose en ella.

Las ramas temporales _bugfix_ se crean desde _master_ para resolver fallos detectados en el código publicado, y se aplican tanto a _master_ como a _develop_ (y en su caso a _release_).

## ¿Cómo se organizan los repositorios?

Según el [Integration-Manager Workflow](https://git-scm.com/book/es/v2/Git-en-entornos-distribuidos-Flujos-de-trabajo-distribuidos)

Este repositorio público (https://github.com/Envite/Web-flowersgames) es el "blessed repository". Debido a la historia del proyecto, este repositorio figura como un _fork_ de otro (https://github.com/DanielPKS/Web-flowersgames) que es ahora el repositorio público de un desarrollador principal (y su principal programador).

## ¿Hay documentación?

No. ¿Te apuntas voluntario?

## ¿Quiénes son?

* Envite: El loco que tuvo la idea, administrador de sistemas con algunos conocimientos de programación y muchas ganas de diseñar juegos
* DanielPKS: El loco que sigue al loco, desarrollador web con muchos conocimientos de programación buscando un problema en el que meterse