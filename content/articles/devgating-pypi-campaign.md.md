---
title: "La campaña DevGating en PyPI usa las dependencias de Python de la víctima como clave de descifrado"
date: "2026-12-07"
category: "Vulnerabilidades"
slug: "devgating-pypi-campaign"
summary: "Los investigadores de Island Aidan Rivevo y Ofek Ronen documentaron una campaña activa en el repositorio de Python PyPI, llamada DevGating, que opera desde el 25 de septiembre de 2026 en cuatro oleadas y ocho paquetes."
cover: "/assets/covers/devgating-pypi-campaign.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

El malware obtiene la clave de descifrado del nombre de un módulo que se carga junto con la biblioteca Requests en el entorno de la víctima, y reparte su carga en dos paquetes de cuentas distintas, de modo que analizar uno solo no revela nada. El paquete frontal, mailreader, ofrece un analizador de correo que sí funciona.

Tras descifrar, un archivo pth asegura la persistencia, y el código de Python se ejecuta desde la memoria en Linux y se descarga de un sitio de punto final. Una oleada anterior había distribuido una herramienta de control remoto.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
