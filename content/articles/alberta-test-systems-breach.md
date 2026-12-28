---
title: "Alberta: 350.000 personas en sistemas de prueba y números que no se pueden cambiar"
date: "2026-12-27"
category: "Filtraciones de datos"
slug: "alberta-test-systems-breach"
summary: "El gobierno de la provincia canadiense de Alberta dice que se le comunicó un incidente de seguridad el 12 de diciembre, que una investigación confirmó que alguien entró sin permiso en sistemas gubernamentales, robó información y publicó parte de ella en línea, y que lo expuesto puede incluir nombres, fechas de nacimiento, direcciones, números de tarjeta sanitaria de Alberta y números de seguro social, con hasta unas…"
cover: "/assets/covers/alberta-test-systems-breach.webp"
tags: ["Tecnología", "Filtraciones de datos"]
---

El detalle que hace este incidente distinto de otros de este mes es el tipo de sistema al que entraron los atacantes. Según CBC el 22 de diciembre, el objetivo fueron los sistemas de desarrollo y pruebas del gobierno, que contienen una mezcla de datos reales y ficticios. El gobierno dice que los atacantes alcanzaron 500 gigabytes de datos.

Esa frase merece una lectura lenta, porque describe un error común y no un accidente. Un entorno de pruebas se construye para ejecutar sistemas antes de su puesta en servicio, y el desarrollador necesita datos realistas, así que toma una copia de producción. La copia se queda, se duplica en servidores menos vigilados, y allí el registro, la monitorización y los parches son más ligeros, porque «no es producción». Luego resulta que la copia contiene números de tarjeta sanitaria y de seguro social reales, que su protección es más fina y que nadie la miraba.

¿Quién está realmente expuesto? No solo quienes aparecen en la lista. Los números de tarjeta sanitaria y de seguro social en Canadá no son contraseñas y no cambian cuando se roban. Quien perdió el suyo pasa años explicando por qué debe verificar su identidad dos veces, por qué un funcionario no le abre un expediente, por qué aparece una alerta cada vez que intenta abrir una cuenta. El daño no llega el día de la fuga, llega cada vez que le piden demostrar que es quien es.

Hay una segunda capa de exposición: quienes trabajan en esos sistemas. Los equipos que construyen entornos de prueba se miden por fechas de entrega, no por cuántos campos reales dejaron en una base de datos. Quien aprueba producción no aprueba el entorno de pruebas. Por eso la pregunta «quién permitió datos reales ahí» no tiene dueño en la mayoría de las organizaciones, y por eso persiste.

La decisión que necesita un responsable técnico o de protección de datos en una organización grande empieza por tres preguntas que pueden hacerse hoy. Primera: cuántas copias de datos de producción existen fuera de producción, dónde están y quién puede llegar a ellas. Segunda: ¿usamos técnicas que mantienen los datos útiles para probar sin mantenerlos reales, como la generación sintética, la ocultación o el cifrado, ya prácticas y no teóricas? Tercera: ¿está el entorno de pruebas cubierto por monitorización, alertas y parches como producción, o es una excepción permanente?

Una cuarta decisión se refiere a la notificación, y es donde el caso canadiense muestra su verdadera cara. The Globe and Mail informó el 23 de diciembre de que los afectados no serán avisados hasta el año nuevo, unas tres semanas después de descubrirse el incidente. Puede haber una razón procedimental legítima, como identificar nombres con precisión y evitar avisar a quien no está afectado. Pero la distancia temporal en incidentes así es la diferencia entre un ciudadano preparado para una llamada sospechosa y uno que la atiende.

El contexto que hace este incidente menos atípico de lo que parece: un análisis citado por CBC de la firma de inteligencia de datos S2W halló que 5.984 organizaciones tuvieron infecciones de ransomware publicadas en sitios de fugas en el primer semestre de 2026, 1.555 más que en el primer semestre de 2025, con 44 grupos nuevos en el mismo periodo. El grupo que reivindicó el ataque de Alberta, llamado Azur, no tenía perfil público antes de este mes, reivindicó otros ataques en el mismo periodo y se describe como un colectivo movido exclusivamente por el interés financiero y sin interés en la publicidad.

Esa descripción merece una pausa, porque cambia la expectativa. Un grupo que no quiere publicidad quiere cobrar, y no necesita publicar todo lo que tomó para demostrar que va en serio. Lo que significa que el peor resultado no es lo publicado, sino lo que aún no se ha publicado.

Y hay que decir lo que las fuentes oficiales no dicen: ningún detalle sobre cómo se entró, nada sobre cuánto tiempo se quedaron los atacantes y ningún desglose de cuántos tuvieron datos publicados frente a cuántos podrían estar afectados. El gobierno dice que las cifras pueden cambiar, lo que significa que la actual es una estimación y no un recuento.

Una pregunta simple que toda organización puede hacerse esta noche: si alguien entrara en nuestros sistemas de prueba, ¿qué encontraría? En la mayoría de las organizaciones nadie conoce la respuesta, y ese es el problema.

La lección más allá de Alberta: el peor lugar para datos reales es el lugar que nadie vigila porque «no es producción». Y los datos que no se pueden cambiar, como los números de seguro, merecen quedar fuera de los entornos de prueba por decisión, no por consejo.
