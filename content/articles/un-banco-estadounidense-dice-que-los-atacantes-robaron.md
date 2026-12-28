---
title: "Un banco estadounidense dice que los atacantes robaron números de la seguridad social de clientes tras hacerse pasar por empleados y luego exigieron dinero"
date: "2026-12-13"
category: "Tecnología"
slug: "un-banco-estadounidense-dice-que-los-atacantes-robaron"
summary: "International Bancshares Corporation, matriz de International Bank of Commerce, dijo que piratas informáticos robaron números de la seguridad social y datos de cuentas de un gran número de sus clientes, y que el incidente se descubrió el 26 de noviembre después de que un actor de amenaza contactara a la empresa afirmando tener esos datos y exigiendo dinero a cambio de no publicarlos."
cover: "/assets/covers/un-banco-estadounidense-dice-que-los-atacantes-robaron.webp"
tags: ["Tecnología"]
---

International Bancshares Corporation, matriz de International Bank of Commerce, dijo que piratas informáticos robaron números de la seguridad social y datos de cuentas de un gran número de sus clientes, y que el incidente se descubrió el 26 de noviembre después de que un actor de amenaza contactara a la empresa afirmando tener esos datos y exigiendo dinero a cambio de no publicarlos. La compañía presentó una notificación ante la Comisión de Bolsa y Valores, recogida por The Record y BreachNews.

Según la notificación, el incidente «resultó de las sofisticadas tácticas de ingeniería social del actor de amenaza, que incluyeron hacerse pasar por personal de la compañía en comunicaciones con un empleado para intentar obtener acceso no autorizado a información del banco y de clientes». Esa frase es la parte más importante de la historia, porque significa que el ataque no empezó con un fallo de servidor ni con una contraseña robada, sino con una llamada o un mensaje que parecía venir de un colega.

La investigación encontró que el atacante no pudo llegar a los fondos de los clientes, pero sí encontró una vía hacia una cuenta en la nube externa que contenía registros bancarios, y exfiltró datos el 25 y 26 de noviembre. Los datos robados incluyen nombres, números de cuenta, direcciones, números de la seguridad social y documentos de identidad oficiales.

La empresa dijo que cree que el actor de amenaza ya no tiene acceso a la cuenta en la nube externa ni capacidad de llegar a información bancaria por los medios usados en el incidente. Afirmó que contactó a las fuerzas del orden federales y que decidió notificar a la SEC tras concluir que el incidente tendría consecuencias legales, financieras y de reputación. Ningún grupo de piratas ha reclamado la autoría.

Un detalle merece atención: la declaración habla de una «cuenta en la nube externa», es decir, los registros no estaban dentro de la red central del banco sino en un entorno de nube separado. Esa arquitectura es común porque facilita y abarata el trabajo, pero crea una superficie adicional que no siempre se vigila con el mismo rigor que el sistema central. Un atacante que fracasa contra el núcleo puede triunfar contra la copia colocada en otro sitio.

También ayuda entender por qué los bancos guardan estos campos. Un número de la seguridad social es obligatorio legalmente en Estados Unidos para abrir una cuenta y presentar declaraciones fiscales, y un número de cuenta es necesario para cada transferencia. El banco no puede operar sin estos datos, y el error no está en tenerlos sino en que un tercero llegue a ellos a través de una cuenta en la nube que llevaba una copia. Ese punto se repite en los incidentes financieros: las copias de seguridad, las copias analíticas y las copias en la nube suelen tratarse como menos sensibles que el original, aunque contienen los mismos datos.

La lista robada es exactamente lo que usa el fraude de identidad financiera: un nombre, una dirección, un número de cuenta, un número de la seguridad social y un documento de identidad. Un número de la seguridad social estadounidense solo se cambia en casos excepcionales y acompaña a su titular toda la vida, lo que hace su filtración más peligrosa que una tarjeta que se puede cancelar. Con el número de cuenta y la dirección, un estafador puede construir una llamada convincente con el banco o con otro organismo que pida verificación.

El momento también merece una pausa. El incidente se descubrió el 26 de noviembre y la notificación regulatoria llegó el 8 de diciembre, unas dos semanas después. La empresa dice que notificó tras concluir que el incidente tenía consecuencias materiales, que es el criterio habitual de divulgación. Pero el hueco entre el día del descubrimiento y el día del anuncio es el hueco en el que los clientes están expuestos sin saberlo, sin poder cambiar una contraseña, vigilar una cuenta o congelar su crédito.

El patrón que eligió el atacante también merece atención: robo, luego una exigencia de dinero a cambio de silencio, luego una notificación regulatoria. Es extorsión sin cifrado, y es más barata que el ransomware porque no requiere interrumpir ningún sistema ni deja rastro operativo que empuje a una empresa a responder rápido. Una institución que se niega a pagar se enfrenta a dos opciones: divulgar y absorber el costo, o esperar. Esta empresa eligió divulgar.

Ayuda saber que «ingeniería social» no es una frase vaga que exculpa a la tecnología. Describe un ataque preciso que empieza con una llamada que parece venir de dentro, y que se apoya en conocer los nombres de los empleados y los procedimientos de la empresa. Defenderse no es un cortafuegos sino procedimientos de verificación que no se dejan al criterio de un empleado: una solicitud que no se puede ejecutar por un solo canal, confirmación desde un número conocido de antemano y menos permisos para las personas que pueden ser suplantadas.

Para los clientes, el primer paso es vigilar los extractos y los informes de crédito, congelar el crédito donde su estado lo permita y desconfiar de cualquier llamada que pida confirmar datos o un código de verificación. También es práctico activar alertas instantáneas de cada movimiento de cuenta y revisar los datos de contacto que el banco tiene registrados, porque un estafador que tiene un número y una dirección suele intentar cambiar el canal de contacto antes de pedir nada. Sobre todo, no tratar el nombre de quien llama como prueba: el número en la pantalla es hoy tan falsificable como el nombre.

Traducción automática del original; no revisada por un editor humano. La edición en árabe es la versión de referencia.
