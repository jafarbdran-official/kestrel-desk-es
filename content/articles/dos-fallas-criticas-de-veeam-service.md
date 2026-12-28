---
title: "Dos fallas críticas de Veeam Service Provider Console ya son explotadas, cuatro meses después del parche"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "dos-fallas-criticas-de-veeam-service"
summary: "El Centro Canadiense de Ciberseguridad advirtió que los atacantes han comenzado a explotar activamente dos fallas críticas en Veeam Service Provider Console, una plataforma que los proveedores de servicios gestionados (MSP) usan para operar copias de seguridad y recuperación ante desastres de muchos clientes desde un solo servidor."
cover: "/assets/covers/dos-fallas-criticas-de-veeam-service.webp"
tags: ["Tecnología", "Vulnerabilidades"]
---

El Centro Canadiense de Ciberseguridad advirtió que los atacantes han comenzado a explotar activamente dos fallas críticas en Veeam Service Provider Console, una plataforma que los proveedores de servicios gestionados (MSP) usan para operar copias de seguridad y recuperación ante desastres de muchos clientes desde un solo servidor. Veeam se especializa en software de copias de seguridad y protección de datos, y sus plataformas son un objetivo favorito de las bandas de ransomware, porque el control de un solo servidor puede significar acceso a las copias de seguridad de todos los clientes de un proveedor a la vez. Veeam corrigió ambas fallas en agosto, pero la explotación activa comenzó unos cuatro meses después del parche.

### Las fallas

La primera, CVE-2026-58073, tiene una puntuación de 9,5 sobre 10 en la escala de severidad CVSS v4, lo que la sitúa en el rango crítico. Permite a un atacante remoto no autenticado suplantar a un agente conectado y obtener sus credenciales. La segunda, CVE-2026-58072, tiene una puntuación de 9,0 y es un fallo de path traversal, es decir, permite a un atacante escribir archivos en ubicaciones del servidor a las que nunca debería llegar, lo que puede conducir a ejecución remota de código. Según Field Effect, encadenar las dos da ejecución de código en el servidor que gestiona las copias de seguridad de todos los inquilinos conectados.

### A quién afecta y cómo funciona el ataque

La versión 9.2.1.33875 y todas las compilaciones anteriores de la versión 9 están afectadas. La única corrección es actualizar a la 9.3.0.35057 o posterior, publicada el 4 de agosto de 2026. Un atacante solo necesita acceso de red al puerto TCP 9999 y un agente conectado con su identificador, sin interacción del usuario, lo que convierte cualquier servidor expuesto en un objetivo fácil.

### Por qué parchear solo puede no bastar

Field Effect dice que los certificados que un atacante haya obtenido antes del parche pueden seguir siendo de confianza después de la actualización, y no hay una forma documentada de rotarlos automáticamente. Aconseja asumir que un servidor puede haber sido comprometido si permaneció vulnerable después del 4 de agosto, limitar el acceso al puerto 9999, a la interfaz web (1280) y a la puerta de enlace (6180), y revisar los registros del servidor en busca de actividad inusual desde agosto.

### Un precedente preocupante

El aviso propio de Veeam no había marcado las fallas como explotadas cuando BleepingComputer publicó, pero el centro canadiense reportó explotación el 2 de diciembre. BleepingComputer recuerda que bandas de ransomware como Akira y Fog explotaron antes otra falla de Veeam en Backup & Replication (CVE-2024-40711), porque golpear las copias de seguridad facilita robar datos e impide que la víctima se recupere sin pagar.

Mi opinión: parchear solo puede no bastar aquí. Si operas esta plataforma, revisa la versión hoy, luego asume que los certificados de cliente pueden haber sido robados y revisa los registros del servidor desde agosto. Bloquea el puerto 9999 de cualquier red que no lo necesite. La diferencia entre una empresa que supera un incidente así y una que paga un rescate suele ser la calidad y el aislamiento de sus copias de seguridad, nada más.

Traducción automática del original en árabe; no revisada por un editor humano. La edición en árabe es la versión de referencia.
