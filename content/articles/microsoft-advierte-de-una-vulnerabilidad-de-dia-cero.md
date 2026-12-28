---
title: "Microsoft advierte de una vulnerabilidad de día cero en Exchange Server explotada a través de Outlook Web Access"
date: "2026-12-13"
category: "Vulnerabilidades"
slug: "microsoft-advierte-de-una-vulnerabilidad-de-dia-cero"
summary: "El domingo Microsoft compartió mitigaciones para una vulnerabilidad crítica de día cero en Exchange Server que está siendo explotada en ataques contra usuarios de Outlook Web Access (OWA), según BleepingComputer."
cover: "/assets/covers/microsoft-advierte-de-una-vulnerabilidad-de-dia-cero.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

La vulnerabilidad de suplantación está registrada como CVE-2026-145693 y afecta a Exchange Server Subscription Edition (SE). Versiones anteriores como Exchange 2016 y 2019 también son vulnerables, pero están fuera de soporte y no recibirán un parche de seguridad.

Microsoft dice que un atacante puede explotarla enviando un correo especialmente diseñado. Si el usuario lo abre en Outlook Web Access y se cumplen ciertas condiciones de interacción, se ejecuta JavaScript arbitrario en el contexto del navegador. La compañía afirma que se ha detectado explotación.

Microsoft no ha publicado aún una actualización de seguridad, pero dice que el Servicio de Mitigación de Emergencia de Exchange (EEMS) aplicará la mitigación automáticamente en los servidores Exchange SE. El servicio se ejecuta en servidores de buzones y se habilita automáticamente en los que tienen ese rol. Los administradores que no puedan usarlo, o que operen entornos aislados de la red, pueden descargar la última Herramienta de Mitigación Local de Exchange (EOMT) y ejecutar el script desde una consola de administración de Exchange con permisos elevados.

La compañía subraya que se trata de una mitigación de emergencia y no de una actualización permanente, y que no protege las sesiones de OWA abiertas en Internet Explorer ni en Edge en modo Internet Explorer, porque no admiten la Política de Seguridad de Contenido (CSP) en la que se basa la protección.

Aplicarla causa problemas. La función de imprimir calendario de OWA podría no funcionar, las imágenes insertadas podrían no mostrarse bien en el panel de lectura, el conjunto de estado OWACalendar.Proxy podría aparecer como no saludable y disparar alertas en herramientas de monitorización, y los calendarios publicados podrían fallar con error 500. Microsoft aconseja ignorar esas alertas hasta que se publique la corrección.

La mitigación es la misma que se usó para CVE-2026-42897, otra falla de tipo XSS explotada como día cero y parcheada en junio. Shadowserver sigue casi 5.000 servidores Exchange expuestos a internet y vulnerables a ataques contra esa falla, la mayoría en Europa (2.148) y Norteamérica (1.553). En los últimos cinco años CISA ha marcado 20 vulnerabilidades de Exchange como explotadas activamente, y 14 de ellas fueron aprovechadas por bandas de ransomware.

La corrección permanente aún no ha salido, así que la mitigación de emergencia es la única línea de defensa. Cualquiera que opere Exchange en sus propias instalaciones debería confirmar que EEMS está activo o aplicar EOMT hoy, y pasar de las versiones sin soporte donde sea posible, porque seguirán sin parche.

Traducción automática del original; no revisada por un editor humano. La edición en árabe es la versión de referencia.
