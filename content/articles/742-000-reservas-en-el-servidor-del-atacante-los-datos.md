---
title: "742.000 reservas en el servidor del atacante: los datos de Frontier salieron por una puerta vieja"
date: "2026-12-17"
category: "Tecnología"
slug: "742-000-reservas-en-el-servidor-del-atacante-los-datos"
summary: "A mediados de septiembre, investigadores de Cybernews observaban un servidor que había quedado abierto a internet. Al abrir sus archivos encontraron nueve ficheros CSV con reservas de Frontier Airlines: más de 742.000 reservas, la más antigua de 2018 y la más reciente de septiembre de 2026. Los archivos no estaban en los sistemas de la aerolínea. Estaban en un servidor controlado por el atacante."
cover: "/assets/covers/742-000-reservas-en-el-servidor-del-atacante-los-datos.webp"
tags: ["Tecnología"]
---

Ese detalle cambia la lectura del incidente. En la mayoría de las brechas, el comunicado de la empresa nos dice qué se llevaron y cuándo. Aquí la prueba está en la otra parte: el código del exploit, los scripts de acceso y los archivos de reservas en un mismo sitio. El servidor se observó cerrado el 25 de septiembre. Frontier fue notificada el 2 de octubre. La aerolínea no ha confirmado ni desmentido el relato de los investigadores.

### Qué contenían los archivos

La lista de campos es pesada: nombres completos, teléfonos y direcciones de correo, direcciones particulares, referencias de reserva, aeropuertos de origen y destino, marcas de tiempo de reserva y modificación, y en algunos registros datos completos de tarjeta de pago en lugar de los cuatro últimos dígitos.

Esa combinación es el riesgo real, no la cifra del titular. Una tarjeta completa abre la puerta al fraude de pago. Un itinerario auténtico abre una segunda puerta: un mensaje que parece venir de la aerolínea, cita una referencia de reserva real y pide al pasajero confirmar datos antes de un «vuelo cancelado» o una «reubicación». Los dos tipos de fraude se alimentan, y por eso la aerolínea advierte a los pasajeros de una campaña de phishing desde noviembre.

También conviene ser preciso: 742.000 registros de reserva no son 742.000 pasajeros. Una reserva puede llevar varios viajeros, y un archivo se duplica cada vez que se modifica una reserva. Frontier no ha dicho cuántas tarjetas ni cuántos pasajeros están implicados.

### Cómo entró el atacante

El material del exploit en el servidor dibuja una cadena que se lee al revés. El atacante usó secretos de un archivo web.config que parece haber estado expuesto, falsificó una cookie de acceso y saltó la autenticación. Eso permitió subir un archivo malicioso, que se usó para explotar una falla conocida de ejecución remota de código en versiones antiguas del gestor de contenidos Umbraco, registrada como CVE-2019-25137. La versión a la que se refiere el código llegó al fin de su vida útil en septiembre de 2023.

Al final de la cadena, el atacante instaló una web shell disfrazada de punto de API legítimo. Esa es la parte más instructiva técnicamente. La puerta no la abrió un día cero. La abrió una llave vieja, una ventana conocida y un sistema que ya nadie parcheaba, situado en el borde donde se encontraba con internet.

### Por qué estaba ahí la tarjeta completa

La pregunta técnica que conviene plantear a la aerolínea es por qué había datos completos de tarjeta dentro de un sistema de reservas. Los grandes comercios suelen guardar tokens de pago en el procesador, de modo que el motor de reservas ve una referencia sin valor si se filtra. Que una tarjeta completa llegue a los archivos de reservas significa que el camino de pago pasó por un sistema que la almacenaba, o que registros antiguos se quedaron donde no debían. Cualquier auditoría posterior debería empezar ahí y no por el recuento.

Lo mismo vale para la gestión de activos. La cadena de entrada no necesitaba una falla nueva. Necesitaba un sistema al final de su vida útil en servicio, un archivo de configuración con secretos que nadie había rotado y una ruta de carga que nadie había restringido. Cada uno de esos puntos es barato de arreglar, y cada uno por sí solo habría roto la cadena.

Para poner escala: los incidentes con cifras mayores no siempre fueron peores. British Airways en 2018 tocó unas 380.000 tarjetas, easyJet en 2020 unos nueve millones de clientes, Cathay Pacific 9,4 millones de pasajeros. La diferencia es que el primero llevaba datos de pago y los otros no llevaban tarjetas a esa escala. El recuento atrae el titular; el tipo de dato decide el daño.

El hueco regulatorio lo empeora. Estados Unidos no tiene una ley federal única de notificación de brechas, solo leyes estatales con umbrales distintos. Un pasajero puede por tanto no enterarse nunca de que su tarjeta estaba en esos archivos, salvo que llegue antes un mensaje de phishing que cite su referencia de reserva.

### Contexto incómodo

Frontier no ha tenido un año tranquilo. Enfrenta litigios consolidados por brechas en mayo y junio que expusieron datos de al menos 11.482 personas, incluidos números de la seguridad social. El 2 de octubre emitió una notificación separada sobre su base de datos de atención al cliente, que incluía números de carné de conducir. En noviembre advirtió a los pasajeros de mensajes de phishing que llevaban datos reales de reserva.

No se ha establecido ningún vínculo entre los tres. La secuencia aun así dice algo sobre la exposición: una aerolínea de bajo coste con unos 170 aviones y más de 3.700 millones de dólares de ingresos el año pasado, que guardaba datos completos de tarjeta dentro de su sistema de reservas mientras operaba un gestor de contenidos al final de su vida en su borde.

### Qué se puede concluir de verdad

Los investigadores suelen preguntar si la empresa detectó la intrusión por sí misma. No hay una respuesta clara. Los investigadores señalaron que las URL y archivos internos citados en el material del atacante ya no eran accesibles cuando investigaron, lo que no prueba nada en ninguna dirección.

Lo establecido es que el servidor siguió abierto diez días después del descubrimiento. En esa ventana, cualquiera pudo copiar los mismos archivos. Cualquier respuesta al incidente tiene por tanto que asumir que los datos salieron más de una vez, y que cerrar el servidor terminó con la exhibición pública y no con la distribución.

Para quien haya volado con Frontier en los últimos ocho años, los pasos habituales ya no bastan: vigilar el extracto de la tarjeta, reemplazar una tarjeta guardada en la cuenta y tratar cualquier mensaje que cite una referencia de reserva correcta como una advertencia y no como una prueba. El número de referencia ya no es una marca de confianza. Es el material de la campaña.

La pregunta mayor sigue con la aerolínea: cuántas tarjetas, qué pasajeros y por qué todavía no hay comunicado.

Más en este sitio: la brecha de Pizza Hut Japón, la brecha de CDS Superstores y la brecha de la plataforma Yotpo.
