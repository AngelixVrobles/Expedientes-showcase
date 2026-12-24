<picture><source media="(max-width: 999px)" srcset="screenshots/portada-movil.svg"><img src="screenshots/portada.svg" width="100%" alt="Expedientes Legales. Cada bufete entra con su propia marca y sus datos aparte. Detrás hay un solo código para casos, clientes, juzgados, documentos y pagos. Hecho con Next.js, TypeScript, Prisma, PostgreSQL y Docker. En la imagen, la app pasa del control de pagos a los reportes y termina en el panel general del bufete."></picture>

Un caso dura meses y va dejando audiencias, plazos, escritos y cobros. Expedientes los guarda juntos, en un servidor del propio bufete.

Está en producción para Bufete Polanco & Asociados, que dio permiso para nombrarlo. El [código es privado](#mi-parte-y-el-código), y lo que se ve aquí es la app real con casos inventados.

## Un recorrido por la app

### El caso entero en una página

El historial separa por color las audiencias, los plazos y los escritos. Al lado quedan los datos, los documentos y los pagos, y todo sale resumido en un PDF.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-caso-movil.svg"><img src="screenshots/escena-caso.svg" width="100%" alt="Un expediente de cobro de facturas a un hotel: a la izquierda, el historial con audiencias, plazos y escritos; a la derecha, los datos del caso y sus documentos."></picture>

### El mes del bufete, con todos los casos

Audiencias, plazos, escritos y cobros caen en el mismo calendario. Los plazos y los pagos vencidos van en rojo.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-calendario-movil.svg"><img src="screenshots/escena-calendario.svg" width="100%" alt="Calendario de diciembre con las audiencias, los plazos, las presentaciones y los pagos de todos los casos, cada tipo con su color."></picture>

### Qué se cobró y qué falta

Un pago se salda entero o por abonos, y la app lleva la cuenta de lo que queda. De cada cobro sale un recibo en PDF con espacio para las dos firmas.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-recibo-movil.svg"><img src="screenshots/escena-recibo.svg" width="100%" alt="A la izquierda, los pagos del expediente: total, cobrado y pendiente, con un abono parcial. A la derecha, el recibo en PDF que sale de uno de ellos, con el monto pagado y espacio para las firmas."></picture>

### Los escritos se abren en Word

Un abogado escribe en Word, no en el navegador. La app recuerda dónde está el archivo en su computadora y lo abre ahí mismo, con un botón.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-word-movil.svg"><img src="screenshots/escena-word.svg" width="100%" alt="El documento principal del caso, vinculado al archivo original de la computadora del abogado, con un botón para abrirlo en Word."></picture>

### Cada bufete la ve como suya

El nombre, el subtítulo y la ciudad se cambian con cuatro variables, y el logo con una imagen. Llegan a la entrada, al menú, a los recibos y al nombre con que se instala la app.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-marcas-movil.svg"><img src="screenshots/escena-marcas.svg" width="100%" alt="La misma pantalla de entrada con tres marcas: Bufete Polanco &amp; Asociados, Bufete Demo Legal y Estudio Jurídico Modelo. Cambian el logo y el nombre."></picture>

## Una instalación por bufete

El código es uno; los datos, nunca. Cada firma tiene su base, sus archivos y sus respaldos por separado.

<picture><source media="(max-width: 999px)" srcset="screenshots/escena-despliegues-movil.svg"><img src="screenshots/escena-despliegues.svg" width="100%" alt="Un solo código en Next.js y Prisma alimenta la instalación de cada bufete. Cada una tiene su marca, su base PostgreSQL y sus documentos y respaldos, separados de los demás."></picture>

## Decisiones técnicas

<details>
<summary><b>Una base de datos por bufete, no una para todos</b></summary>
<br>

Con una base compartida, un error en un filtro puede enseñarle a una firma los casos de otra. Con una por instalación ese error no existe, y si un cliente se va, se lleva su base completa.

El coste es actualizar cada instalación por separado. Por eso la actualización es un solo comando.
</details>

<details>
<summary><b>Un ayudante local para abrir Word</b></summary>
<br>

Un navegador no puede abrir un programa de la computadora. Lo hace por él un ayudante mínimo en Node, instalado en ella, que llama a Word o a Excel y rechaza cualquier archivo que no sea de Office.

El coste es que se instala una vez en cada computadora, y hoy solo existe para macOS.
</details>

<details>
<summary><b>PostgreSQL no tiene puerta a la calle</b></summary>
<br>

La base no publica ningún puerto: vive en la red interna de Docker y solo la app la alcanza. Lo único que atiende desde fuera es nginx, con HTTPS.
</details>

<details>
<summary><b>Actualizar es un comando</b></summary>
<br>

El script trae los cambios, reconstruye la imagen y levanta los contenedores. Las migraciones pendientes se aplican al arrancar, antes de atender a nadie.
</details>

<details>
<summary><b>El filtro por abogado vive en el servidor</b></summary>
<br>

Las listas, el calendario, los documentos y los pagos salen ya recortados a los casos del abogado que inició la sesión, sin depender de lo que esconda la pantalla. El administrador los ve todos y es el único que puede borrar un expediente o un cliente.
</details>

## Calidad y límites

- TypeScript en modo estricto, con 11 tablas en Prisma y unas 30 rutas de API.
- Los formularios se validan otra vez en el servidor con Zod, aunque ya hayan pasado por la pantalla.
- Las contraseñas se guardan con bcrypt y la sesión caduca a las ocho horas.
- Está pensado para la computadora del bufete, no para el teléfono.

## Mi parte y el código

Soy su único desarrollador: el modelo de datos, el servidor, la interfaz, la marca configurable y la instalación con Docker. El código es privado porque es de un cliente y maneja información de sus casos; lo puedo mostrar en una entrevista o dar acceso de solo lectura.

[Angelix Vásquez R.](https://github.com/AngelixVrobles), desarrollador full-stack en República Dominicana.
