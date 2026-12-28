---
title: "Fortinet advierte de una falla crítica en FortiManager explotada activamente y CISA fija el plazo del 13 de diciembre"
date: "2026-12-13"
category: "Vulnerabilidades"
slug: "fortinet-advierte-de-una-falla-critica-en-fortimanager"
summary: "Fortinet advirtió a sus clientes de que atacantes están explotando una vulnerabilidad crítica de omisión de autenticación en FortiManager y FortiAnalyzer que permite a un atacante no autenticado ejecutar código o comandos mediante solicitudes HTTP o HTTPS especialmente diseñadas."
cover: "/assets/covers/fortinet-advierte-de-una-falla-critica-en-fortimanager.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

Fortinet advirtió a sus clientes de que atacantes están explotando una vulnerabilidad crítica de omisión de autenticación en FortiManager y FortiAnalyzer que permite a un atacante no autenticado ejecutar código o comandos mediante solicitudes HTTP o HTTPS especialmente diseñadas. La falla está registrada como CVE-2026-147577 y tiene una puntuación de gravedad de 9,6 sobre 10, según BleepingComputer el 10 de diciembre.

La Agencia de Ciberseguridad y Seguridad de Infraestructuras de Estados Unidos añadió la falla a su catálogo de vulnerabilidades explotadas conocidas y dio a las agencias federales hasta el 13 de diciembre para corregirla. La falla afecta a FortiManager y FortiAnalyzer en las versiones 7.6.8, 8.0.1 y 8.0.2, y las correcciones están disponibles en 8.0.3 o posterior y en 7.6.9 o posterior. Fortinet indicó que no hay un parche virtual disponible en este momento, lo que significa que un cortafuegos externo no puede cerrar la falla en nombre del dispositivo.

Ese detalle es el más importante de este incidente. FortiManager no es un dispositivo cualquiera en la red; es la herramienta con la que una organización administra de forma centralizada decenas de cortafuegos Fortinet: políticas, actualizaciones, cuentas y registros de tráfico. Quien supera el inicio de sesión de su interfaz administrativa no vulnera un solo dispositivo, sino que alcanza la llave que abre toda la red, y puede cambiar políticas, crear cuentas o desactivar protecciones sin tocar directamente ningún cortafuegos.

La solución inmediata de Fortinet es actualizar a las versiones indicadas. Para quienes no pueden actualizar ahora, recomienda restringir el acceso administrativo a una lista de direcciones IP de confianza mediante políticas locales, configurar hosts de confianza para todas las cuentas de administrador o desactivar el acceso administrativo por HTTP y HTTPS. En conjunto, esas medidas significan una cosa: mantener la interfaz administrativa invisible desde internet, porque si es visible es un objetivo abierto.

Ayuda saber que la falla fue descubierta internamente por Theo Leleu, miembro del equipo de seguridad de productos de Fortinet, según la empresa. Los grandes fabricantes encuentran muchas de sus propias fallas, pero no siempre llegan antes que los atacantes a explotarlas. La diferencia entre un hallazgo interno silencioso y uno que llega después de la explotación es la diferencia entre una actualización rutinaria y una crisis.

Lo más peligroso de este tipo de incidente es que no se ve. Los usuarios no notan nada, los servicios funcionan, las políticas parecen normales, porque un atacante que controla la herramienta de gestión puede ocultar sus rastros en los propios registros. Por eso comprobar la integridad de los dispositivos administrativos importa más que cualquier otra medida, y al mismo tiempo es más difícil.

La lección de fondo es que la seguridad de la red es ahora la seguridad de las herramientas que gestionan la red. Una organización puede comprar el mejor cortafuegos del mercado y dejar la consola de gestión que lo controla expuesta tras una sola contraseña. Eso es menos un error técnico que un error de prioridades: la protección se mide por lo que protege a las herramientas, no por lo que las herramientas protegen.

Traducción automática; no revisada por un editor. La versión en árabe es la de referencia.
