# Keep your site's own form and send its answers to SmarterForm

Works in Lovable, v0, Bolt, Cursor, Replit, Claude Code and ChatGPT.

1. In SmarterForm, press Create form and choose "I already have a form on my site". You get an address like `https://www.smarterform.dev/api/submit/YOUR_FORM_ID`.
2. Copy the message below and replace `https://www.smarterform.dev/api/submit/YOUR_FORM_ID` with your address.
3. Paste it in the chat of the tool that built your site.

## English

````text
My site already has its own form. Connect it to SmarterForm so I receive the answers, without changing its design. Make the change yourself.

Address it must be sent to (do not change it or invent another): https://www.smarterform.dev/api/submit/YOUR_FORM_ID

WHAT TO DO:
- On the <form>, set action="https://www.smarterform.dev/api/submit/YOUR_FORM_ID" and method="POST". Remove any previous sending code (mailto, sample backend or code that fakes sending).
- Every field needs its own clear name attribute (name, email, message…). Those names become the column titles in my responses, so make them final.
- Add this spam trap inside the form, exactly as it is: <input type="text" name="_gotcha" tabindex="-1" autocomplete="off" style="position:absolute;left:-9999px" aria-hidden="true">
- If the form is sent with JavaScript, POST JSON to the same address with Content-Type and Accept set to application/json. The correct reply has "ok": true (it may also carry a "notice" text about the plan: never show it to visitors). Show a thank-you message, or an error if it fails.
- Optional: <input type="hidden" name="_next" value="/thanks"> opens a page of this same site after sending.
- If the form has a file field (<input type="file">): it only works when my SmarterForm account has Pro. In that case set enctype="multipart/form-data" on the <form> (at most 5 files of 4 MB; PDF, images and office documents). If you do not know whether I have Pro, ask me before adding the field.

DO NOT: add a backend, an email service or packages.

WHEN YOU FINISH: tell me in one sentence which form you connected, and ask me to publish the site and send one test answer with every field filled in.
````

## Español

````text
Mi web ya tiene su propio formulario. Conéctalo a SmarterForm para que las respuestas me lleguen, sin cambiar su diseño. Haz tú el cambio.

Dirección a la que debe enviarse (no la cambies ni inventes otra): https://www.smarterform.dev/api/submit/YOUR_FORM_ID

QUÉ HACER:
- En el <form>, pon action="https://www.smarterform.dev/api/submit/YOUR_FORM_ID" y method="POST". Quita cualquier envío anterior (mailto, backend de ejemplo o código que finja el envío).
- Cada campo necesita un atributo name distinto y claro (name, email, message…). Los nombres serán los títulos de las columnas en mis respuestas, así que déjalos definitivos.
- Añade dentro del formulario esta trampa contra el spam, tal cual: <input type="text" name="_gotcha" tabindex="-1" autocomplete="off" style="position:absolute;left:-9999px" aria-hidden="true">
- Si el formulario se envía con JavaScript, haz un POST en JSON a la misma dirección con las cabeceras Content-Type y Accept en application/json. La respuesta correcta trae "ok": true (puede traer también un texto "notice" sobre el plan: no lo muestres a los visitantes). Muestra un mensaje de gracias, o de error si falla.
- Opcional: <input type="hidden" name="_next" value="/gracias"> abre una página de esta misma web después de enviar.
- Si el formulario tiene un campo de archivo (<input type="file">): solo funciona si mi cuenta de SmarterForm tiene Pro. En ese caso pon enctype="multipart/form-data" en el <form> (máximo 5 archivos de 4 MB; PDF, imágenes y documentos de oficina). Si no sabes si tengo Pro, pregúntamelo antes de añadir el campo.

NO HAGAS ESTO: no añadas un backend, un servicio de correo ni paquetes.

AL TERMINAR: dime en una frase qué formulario has conectado y pídeme que publique la web y envíe una respuesta de prueba con todos los campos rellenos.
````
