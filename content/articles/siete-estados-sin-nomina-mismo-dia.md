---
title: "Siete estados perdieron su sistema de nómina el mismo día: cuando el salario pasa a ser un servicio alojado de un solo proveedor"
date: "2026-12-12"
category: "Seguridad corporativa"
slug: "siete-estados-sin-nomina-mismo-dia"
summary: "El 8 de diciembre, CGI detectó actividad cibernética sospechosa en un servidor que da soporte a su plataforma CGI Advantage en su centro de datos de Phoenix. Su respuesta fue sacar de línea todos los entornos alojados de Advantage para contener el incidente."
cover: "/assets/covers/siete-estados-sin-nomina-mismo-dia.webp"
tags: ["Tecnología", "Seguridad corporativa"]
---

El 8 de diciembre, CGI detectó actividad cibernética sospechosa en un servidor que da soporte a su plataforma CGI Advantage en su centro de datos de Phoenix. Su respuesta fue sacar de línea todos los entornos alojados de Advantage para contener el incidente. El resultado fue la interrupción del procesamiento de nóminas y pagos en al menos siete estados de Estados Unidos: Arizona, Colorado, Illinois, Iowa, Michigan, Utah y Wyoming, según SC Media y Axios.

Tres días después, el cuadro muestra la escala de la dependencia. En la mañana del viernes 11 de diciembre Illinois había restablecido su sistema, funcionarios de Colorado dijeron que los empleados cobrarían a tiempo sin confirmación formal, mientras los sistemas seguían caídos en Arizona, Iowa, Michigan, Utah y Wyoming. Iowa emitió un comunicado oficial en el que afirmaba haber restablecido el procesamiento de pagos y que la nómina se había procesado a tiempo.

Más alarmante que la caída es lo que hicieron los funcionarios de Arizona: dijeron que estaban ejecutando la nómina con informes de dos semanas antes y que algunos cheques podrían no ser correctos. Esa frase merece más atención que la brecha misma. Pasar de «el salario llega tarde» a «el salario está mal» no es un detalle administrativo sino un problema distinto: una deducción de jubilación no calculada, una retención fiscal por un importe equivocado, permisos o cobertura de salud calculados sobre una cifra vieja, y un empleado que tendrá que corregir cosas después con recursos humanos y con la autoridad fiscal a la vez.

La causa estructural aquí no es la debilidad de un estado sino la concentración. Siete estados compran su sistema de nómina al mismo proveedor y lo alojan en un entorno que ese proveedor opera en un solo centro de datos. La decisión de la empresa de sacar de línea todos los entornos alojados era razonable por seguridad, pero su efecto no quedó distribuido: cada estado trabajaba en su propio sistema sin saber que el suyo y el del vecino caerían en el mismo instante.

La condición técnica detrás de eso merece explicación. La plataforma en cuestión no es una copia privada por estado en un servidor separado, sino entornos alojados que el proveedor opera en su centro de datos, muchos de ellos compartiendo capas de servicio únicas: una base de datos central, un sistema de autenticación, herramientas de gestión. Cuando se detecta actividad sospechosa en un servidor que soporta la plataforma, la primera pregunta del proveedor es si el aislamiento entre clientes es real o si la capa compartida significa que cualquier duda sobre un servidor obliga a apagar a todos. El proveedor eligió lo segundo, una decisión de seguridad comprensible que revela que el alojamiento en estos casos no es un servicio separado por cliente sino un edificio con muchas puertas.

CGI no ha dicho si el atacante llegó a datos, cómo entró ni cuándo volverán los estados restantes. Un portavoz dijo que la empresa investiga un incidente que afecta a ciertos clientes de CGI Advantage en Estados Unidos, que ha tomado medidas para contenerlo y que trabaja para investigar y restaurar los servicios, sin más detalle.

También ayuda ver qué no se detuvo. La nómina no es un servicio que pueda suspenderse una semana como la web de una empresa. Un empleado tiene el alquiler a principio de mes, un prestamista que le retira una cuota en un día fijo, una guardería que se paga cada semana. Por eso «recuperación en días» en un acuerdo de nivel de servicio, una cifra que parece aceptable para otros sistemas, aquí no significa lo mismo. En nómina, incluso un solo día es un problema.

El panorama más amplio que publicó Axios añade preocupación: el incidente llegó en una semana en la que también se sacaron de línea sistemas estatales de desempleo por amenazas sospechosas, según Associated Press. Organismos públicos estadounidenses fueron golpeados al mismo tiempo en la capa de pagos y en la de prestaciones, y ambas tocan directamente los ingresos de las personas.

Aquí vale separar quién está realmente expuesto de quién cree estarlo. El grupo afectado no es «todos los residentes del estado» sino el empleado público que cobra por el sistema alojado, el proveedor que espera un pago, el jubilado que espera un cheque y el organismo que transfiere dinero a familias. La cifra no está en los millones, pero el impacto es concentrado y agudo. Es una propiedad recurrente de los ataques a proveedores de servicios: el daño no es amplio geográficamente, pero es profundo en la vida de un grupo definido.

La decisión que un funcionario público o un director financiero debería sacar de esto no es «¿es seguro nuestro proveedor?», porque esa pregunta no tiene respuesta de sí o no, sino tres prácticas: ¿tenemos un procedimiento de nómina que funcione sin el sistema alojado?, ¿se ha ensayado de verdad?, y ¿cuánto se tarda en producir un archivo de nómina correcto sin el sistema? Esas tres se responden en un documento escrito antes del incidente, no en el tercer día de la caída.

Una cuarta pregunta corresponde al proveedor: ¿qué hará exactamente en la primera hora? La diferencia entre un proveedor que apagó todos sus entornos para contener y uno que apagó solo los afectados es una diferencia de ingeniería, pero a la gente se le presenta como una diferencia en cuántos estados dejaron de pagar salarios. Los compradores deberían exigir ese detalle en el contrato: ¿el aislamiento entre clientes es real o es aislamiento en papel?

Para un empleado afectado, el paso mejor es guardar la nómina anterior, revisar la siguiente línea por línea y no solo el total, pedir una corrección por escrito si una deducción o un impuesto están mal, y avisar a su empleador si un pago automático va a rebotar por el retraso. Pasos pequeños, pero convierten una posible pérdida financiera en una constancia documentada.

Traducción automática del original; no revisada por un editor humano. La edición en árabe es la versión de referencia.
