---
title: "CISA añade tres fallas críticas de PingIDM y Azure API Management a su lista de explotadas"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "cisa-anade-tres-fallas-criticas-de"
summary: "La Agencia de Ciberseguridad y Seguridad de Infraestructuras de EE. UU. (CISA) añadió el viernes tres fallas que afectan a Ping Identity PingIDM (antes ForgeRock Identity Management) y a Microsoft Azure API Management a su catálogo de Vulnerabilidades Conocidas y Explotadas (KEV), dando a las agencias federales hasta el 7 de diciembre de 2026 para parchear, según The Hacker News."
cover: "/assets/covers/cisa-anade-tres-fallas-criticas-de.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

### Las tres fallas

CVE-2026-80325, con puntuación de 9,3, está en PingIDM y permite a un usuario autenticado ejecutar scripts arbitrarios en el servidor a través de la validación de objetos de política y tomar el control de la aplicación. CVE-2026-80326, también 9,3, permite a un usuario con menos privilegios eludir los controles de acceso a nivel de campo mediante la copia de objetos gestionados y obtener privilegios elevados.

CVE-2026-139934, con puntuación de 9,8, está en Azure API Management. Permite a un atacante remoto no autenticado enviar solicitudes manipuladas para realizar operaciones administrativas, incluida la gestión de secretos. Afecta solo al nivel APIM Classic; los niveles v2 y Consumption no están afectados.

### Lo que se sabe de la explotación

Ni CISA ni Ping Identity han publicado indicadores de compromiso, detalles de víctimas ni atribución. Se reconoce al investigador de seguridad Bruno Mendes, de Ethiack, el descubrimiento y reporte de las fallas. La falla de Azure se añadió aproximadamente una semana después de que la Autoridad de Seguridad Nacional de Noruega (NSM) dijera que se estaba usando contra empresas energéticas noruegas. Microsoft dice que corrigió el problema del lado de la plataforma el 19 de noviembre de 2026, y no hay ninguna actualización descargable.

Mi opinión: si usas PingIDM, revisa tu versión y parchea hoy. Si usas APIM Classic, confirma el estado de la corrección con Microsoft y revisa los registros de operaciones administrativas. Son sistemas de identidad y puertas de enlace de API, y el control sobre ellos significa las llaves de la red.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
