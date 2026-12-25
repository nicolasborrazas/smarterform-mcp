# Add a SmarterForm form to a site built with ChatGPT

1. Create your form free at https://www.smarterform.dev and press Publish.
2. Copy the message below and replace `https://www.smarterform.dev/f/YOUR_FORM_ID` with your form's link.
3. Paste it in the same ChatGPT conversation that wrote your site.

## English

````text
You built my website in this conversation. Update it: add the form below and give me back the complete updated code, ready to publish.

The form is already built and hosted on SmarterForm. Its address is: https://www.smarterform.dev/f/YOUR_FORM_ID
Form name: Contact form

WHAT TO ADD (use this exactly, do not rebuild the form yourself):
<iframe src="https://www.smarterform.dev/f/YOUR_FORM_ID" title="Contact form" loading="lazy" style="width:100%;height:720px;border:0;"></iframe>

WHERE:
- If the site has a contact section or contact page, put the form there, replacing any placeholder or fake form.
- Otherwise create a new section just before the footer with a short heading that fits the site's tone, and add a link to it in the navigation if there is one.

HOW IT SHOULD LOOK:
- Wrap it in a container that matches the site's content width (about 720px maximum, centred), full width on phones.
- Keep width 100%. Start with a height of 720px; on phones (under 640px wide) use 640px. No border, no extra scrollbars around it.
- Do not restyle the inside of the form: it is a separate page with its own design.

IF I ASKED FOR A BUTTON INSTEAD OF AN EMBEDDED FORM: add a button, styled like the site's main button, that opens the form address in a new tab:
<a href="https://www.smarterform.dev/f/YOUR_FORM_ID" target="_blank" rel="noopener" style="display:inline-block;padding:12px 20px;border:2px solid #111;border-radius:12px;background:#FCD34D;color:#111;font-weight:800;text-decoration:none;box-shadow:4px 4px 0 #111;">Contact form</a>

OPTIONAL — only if the site uses campaign links (utm_source, utm_campaign…): use this version instead, which passes those values to the form:
<iframe id="smarterform" data-src="https://www.smarterform.dev/f/YOUR_FORM_ID" title="Contact form" loading="lazy" style="width:100%;height:720px;border:0;"></iframe>
<script>
(function () {
  var f = document.getElementById("smarterform");
  var u = new URL(f.getAttribute("data-src"));
  new URLSearchParams(location.search).forEach(function (v, k) { if (k.indexOf("utm_") === 0) u.searchParams.set(k, v); });
  u.searchParams.set("sf_src", location.href.split("#")[0]);
  f.src = u.toString();
})();
</script>

DO NOT:
- Do not change the form address or invent another one.
- Do not build your own <form>, add a backend, an API route or an email service: SmarterForm stores the answers and emails me.
- Do not install any package.
- Do not put the form inside an element with a fixed small height or overflow hidden.

CHECK BEFORE YOU FINISH:
1. The page contains exactly one iframe whose src is https://www.smarterform.dev/f/YOUR_FORM_ID
2. Nothing else on the page changed.
3. Tell me in one sentence where you put the form. If your preview cannot show content from other websites, say so: the form will appear once the site is published.

Do not ask me follow-up questions: if something is unclear, choose the most common option above.
````

## Español

1. Crea tu formulario gratis en https://www.smarterform.dev/es y pulsa Publicar.
2. Copia el mensaje y cambia `https://www.smarterform.dev/f/YOUR_FORM_ID` por el enlace de tu formulario.
3. Pégalo en la misma conversación de ChatGPT que escribió tu web.

````text
Has creado mi web en esta conversación. Actualízala: añade el formulario de abajo y devuélveme el código completo actualizado, listo para publicar.

El formulario ya está creado y alojado en SmarterForm. Su dirección es: https://www.smarterform.dev/f/YOUR_FORM_ID
Nombre del formulario: Formulario de contacto

QUÉ AÑADIR (usa esto tal cual, no reconstruyas el formulario por tu cuenta):
<iframe src="https://www.smarterform.dev/f/YOUR_FORM_ID" title="Formulario de contacto" loading="lazy" style="width:100%;height:720px;border:0;"></iframe>

DÓNDE:
- Si la web tiene una sección o página de contacto, pon el formulario ahí, sustituyendo cualquier formulario de ejemplo o falso.
- Si no, crea una sección nueva justo antes del pie de página, con un título breve acorde al tono de la web, y añade un enlace a ella en el menú si lo hay.

CÓMO DEBE VERSE:
- Envuélvelo en un contenedor con el ancho de contenido de la web (unos 720px como máximo, centrado) y a ancho completo en móvil.
- Mantén el ancho al 100 %. Empieza con una altura de 720px; en móvil (menos de 640px de ancho) usa 640px. Sin borde y sin barras de desplazamiento extra alrededor.
- No cambies el estilo interior del formulario: es una página aparte con su propio diseño.

SI TE PEDÍ UN BOTÓN EN LUGAR DEL FORMULARIO INCRUSTADO: añade un botón, con el estilo del botón principal de la web, que abra la dirección del formulario en una pestaña nueva:
<a href="https://www.smarterform.dev/f/YOUR_FORM_ID" target="_blank" rel="noopener" style="display:inline-block;padding:12px 20px;border:2px solid #111;border-radius:12px;background:#FCD34D;color:#111;font-weight:800;text-decoration:none;box-shadow:4px 4px 0 #111;">Formulario de contacto</a>

OPCIONAL — solo si la web usa enlaces de campaña (utm_source, utm_campaign…): usa esta versión, que pasa esos valores al formulario:
<iframe id="smarterform" data-src="https://www.smarterform.dev/f/YOUR_FORM_ID" title="Formulario de contacto" loading="lazy" style="width:100%;height:720px;border:0;"></iframe>
<script>
(function () {
  var f = document.getElementById("smarterform");
  var u = new URL(f.getAttribute("data-src"));
  new URLSearchParams(location.search).forEach(function (v, k) { if (k.indexOf("utm_") === 0) u.searchParams.set(k, v); });
  u.searchParams.set("sf_src", location.href.split("#")[0]);
  f.src = u.toString();
})();
</script>

NO HAGAS ESTO:
- No cambies la dirección del formulario ni te inventes otra.
- No construyas tu propio <form>, ni añadas un backend, una ruta de API o un servicio de correo: SmarterForm guarda las respuestas y me avisa por correo.
- No instales ningún paquete.
- No metas el formulario en un elemento con altura fija pequeña o con overflow hidden.

COMPRUEBA ANTES DE TERMINAR:
1. La página contiene exactamente un iframe cuyo src es https://www.smarterform.dev/f/YOUR_FORM_ID
2. No ha cambiado nada más en la página.
3. Dime en una frase dónde has puesto el formulario. Si tu vista previa no puede mostrar contenido de otras webs, dímelo: el formulario aparecerá cuando la web esté publicada.

No me hagas preguntas: si algo no está claro, elige la opción más habitual de las de arriba.
````

Your site already has its own form and you want to keep it? Use [own-html-form.md](own-html-form.md).
