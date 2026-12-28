---
title: "Dos filtraciones en Asia: SOOP informa de 668 miembros expuestos por inyección SQL y Atlas Kitchen advierte a clientes en Singapur"
date: "2026-12-10"
category: "Tecnología"
slug: "soop-atlas-kitchen-asia-breaches"
summary: "Dos plataformas de Asia revelaron esta semana filtraciones de datos de usuarios: la plataforma surcoreana de retransmisión en directo SOOP y la plataforma singapurense de gestión de restaurantes Atlas Kitchen."
cover: "/assets/covers/soop-atlas-kitchen-asia-breaches.webp"
tags: ["Tecnología"]
---

Dos plataformas de Asia revelaron esta semana filtraciones de datos de usuarios: la plataforma surcoreana de retransmisión en directo SOOP y la plataforma singapurense de gestión de restaurantes Atlas Kitchen. Ambas son menores que los incidentes de las últimas semanas, pero comparten una lección: los datos de pedidos y de cuentas, incluso sin tarjetas ni contraseñas, bastan para construir un mensaje fraudulento convincente. Todo lo que sigue se atribuye a las fuentes citadas al final, y cada incidente es tal como lo relató la propia empresa.

### SOOP: un fallo en la función de socios

SOOP, antes conocida como AfreecaTV, informó el miércoles 9 de diciembre de que un atacante externo entró en su base de datos mediante un fallo de inyección SQL en la función de gestión de socios de Soop Store, su servicio de merchandising. Según Chosunbiz, 668 miembros se vieron afectados. Aju Press dice que el atacante entró hacia las 8:00 del domingo 6 de diciembre, y Chosunbiz da la misma fecha. La empresa dice que descubrió la fuga hacia las 15:00 del mismo día, corrigió el fallo, bloqueó las direcciones IP usadas en el ataque y revocó los tokens robados. Según Chosunbiz, notificó la brecha a la Agencia de Internet y Seguridad de Corea pocos minutos después de la medianoche del 7 de diciembre y envió un correo a cada usuario afectado.

La inyección SQL es un ataque antiguo y conocido en el que el atacante introduce comandos de base de datos a través de un campo de entrada que no valida lo que recibe, y la base de datos los ejecuta como si fueran legítimos.

Según ambos diarios, los datos robados incluían identificadores de usuario, algunos registros de acumulación y uso de puntos, historiales de pedidos de la tienda e importes de pago, y tokens de autenticación que vinculan la cuenta con servicios externos. La empresa dice que no incluían números de registro de residente, datos de pago como números de tarjeta y de cuenta bancaria, direcciones de entrega, datos de contacto ni contraseñas. Chosunbiz añade que las direcciones de correo tampoco se vieron afectadas, mientras que Aju Press menciona datos de contacto sin nombrar el correo explícitamente.

El elemento que más atención merece son los tokens de vinculación. Según su tipo y permisos, esos tokens pueden permitir entrar en otro servicio sin contraseña. No encontré nada en las dos fuentes sobre qué tipo de tokens eran ni a qué servicios conectan, y la empresa dice que los revocó. Nada indica que alguien los usara antes de la revocación.

### Atlas Kitchen: nombres, correos y detalles de pedidos

Según CNA, Atlas Kitchen, una plataforma que afirma en su web que la usan cientos de marcas de comida y bebida, comunicó el 9 de diciembre a clientes de al menos cuatro negocios de Singapur (Khao, Jett Barbecue, Epikebabs y Dame Museum Cafe) que un tercero no autorizado accedió a sus datos y/o los copió durante un ataque a sus sistemas entre el 27 y el 28 de noviembre. Dice que supo poco antes de la medianoche del 2 de diciembre que podían haberse llevado información de comensales, cerró la vía de acceso y aplicó mejoras de seguridad. El alcance completo del ataque, incluidos cuántos negocios y clientes se vieron afectados, sigue sin estar claro, y CNA ha contactado con la empresa.

Los datos incluían nombres de clientes, direcciones de correo, si habían pedido como invitados y detalles del pedido como fechas, horas, contenido, importes, notas y descuentos, además de propinas, reembolsos y etiquetas del método de pago como la marca de la tarjeta. La empresa dijo que las notas de pedido, como requisitos dietéticos, también podrían haberse llevado. Su mensaje a los clientes de Khao dice que datos sensibles como direcciones, números de tarjeta, datos de cuenta bancaria y contraseñas no se vieron afectados, y que los pedidos futuros tampoco. Jett Barbecue dijo en un mensaje de WhatsApp que se accedió a nombres, teléfonos, correos y detalles de pedidos, y que presentó una denuncia policial y notificó a la Comisión de Protección de Datos Personales. Los dos mensajes difieren en los teléfonos: el de Atlas, tal como lo reproduce CNA, no los menciona, y el de Jett sí.

### Estafas con datos auténticos

Jett Barbecue dice que recibió avisos de mensajes fraudulentos de WhatsApp que pedían a los clientes pagar un depósito de 200 euros y amenazaban con cancelar sus pedidos si no lo hacían, enviados desde un número originado en India. Dijo que los mensajes usaban datos obtenidos el 27 de noviembre, advirtió de que podían seguir más y señaló que algunos clientes también recibieron correos de registro y mensajes adicionales de WhatsApp. Atlas Kitchen dice que recibió avisos de estafadores que suplantaban a negocios usando detalles reales de pedidos. Aconsejó a los clientes verificar cualquier petición de pago directamente con el negocio usando datos de contacto de su web oficial o de la confirmación del pedido original, y no hacer clic en enlaces, ni pagar, ni usar números de teléfono facilitados en un mensaje sospechoso. Quien ya haya pagado o compartido datos de tarjeta debería contactar de inmediato con su banco y presentar una denuncia policial.

CNA señala que el incidente llega en medio de una serie de brechas en Singapur en las últimas semanas, incluida la que la Autoridad Monetaria de Singapur describió el 3 de diciembre sobre acceso no autorizado a información de clientes a través de UOB Kay Hian y Azalea Investment Management, y unos 140.000 registros de titulares de permisos de trabajo comprometidos en Fullerton Health en noviembre.

### Mi opinión

Esta es mi opinión personal. En ambos incidentes importa más lo que no se robaron que lo que se robaron: ni tarjetas ni contraseñas, y aun así la estafa ya ha empezado en Singapur. Alguien que conoce tu nombre, lo que pediste y cuánto pagaste puede contactarte haciéndose pasar por el restaurante. En el caso de SOOP, lo que me interesa son los tokens, y espero algo que demuestre que no se usaron. Mi consejo general para quien reciba un mensaje sobre un pedido: no pagues a través de un enlace en un mensaje, pregunta al restaurante en un número que conozcas y no des por hecho que la ausencia de tarjetas en la filtración te protege del fraude.

Traducción automática del original árabe; no revisada por un editor humano. La edición árabe es la versión de referencia.
