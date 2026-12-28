---
title: "Cuatro aplicaciones troyanizadas de 2FA en la Microsoft Store ocultaban puertas traseras e infectaron a unas 220 víctimas"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "cuatro-aplicaciones-troyanizadas-de-2fa"
summary: "Investigadores de Unit 42, de Palo Alto Networks, encontraron que cuatro aplicaciones troyanizadas publicadas en la Microsoft Store entre septiembre y noviembre de 2026 ocultaban puertas traseras, según SecurityOnline. Los investigadores rastrearon 220 víctimas activas antes de que Microsoft retirara las cuatro aplicaciones."
cover: "/assets/covers/cuatro-aplicaciones-troyanizadas-de-2fa.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

### Las aplicaciones y las dos oleadas

Las aplicaciones son 2FA Code Engine, Velora Auth, Vespera Auth y Ascalora. Las tres primeras se hacían pasar por herramientas locales de autenticación de dos factores, mientras que Ascalora se hacía pasar por una herramienta de imágenes. La campaña se desarrolló en dos oleadas: del 22 de septiembre al 15 de octubre, un paquete Win32 llamado 2FA Code Engine usó un instalador de terceros firmado, y después de su retirada el grupo pasó a tres aplicaciones Electron.

### Cómo funcionaban

Las aplicaciones de la segunda oleada funcionaban como prometían, mostrando códigos de autenticación reales o herramientas de imágenes como cobertura, mientras ocultaban código malicioso dentro de un envoltorio Electron de 182 MB para ralentizar los análisis. Las víctimas llegaban a través de anuncios o enlaces al buscar «authenticator» y aterrizaban en páginas genuinas de la Store.

Según la tabla que publicó el sitio, las capacidades incluían escape del sandbox mediante la capacidad runFullTrust, comprobaciones de antivirus, una exclusión de Defender para la unidad C:, búsqueda de comando y control por Telegram e implantes de reserva.

Mi opinión: una firma de Microsoft en un archivo no garantiza que la aplicación esté limpia. Si instalaste cualquiera de estas cuatro, trata el dispositivo como comprometido, cambia las contraseñas desde un dispositivo limpio y no confíes en una aplicación de autenticación de un editor que no conoces.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
