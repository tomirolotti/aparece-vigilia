# Avisos de caída de Vigilia

Vigilia revisa cada web cada 5 minutos (GitHub a veces se atrasa un poco). Si una no responde, o tarda
demasiado, avisa de dos formas.

## 1. Aviso por GitHub (funciona apenas se acepte este cambio)
- Upptime abre un issue "🛑 <web> is down" asignado a `tomirolotti`.
- GitHub manda un mail al correo de la cuenta de GitHub de Tomás y una notificación en la app de GitHub.
- Cuando la web vuelve, el issue se cierra solo (si fue muy corto, puede desaparecer).
- Para asegurarse de recibirlo: github.com/settings/notifications > "Participating, @mentions and custom" >
  tildar **Email** (y **GitHub Mobile** si usás la app).
- Ojo: GitHub no te avisa de lo que hacés vos mismo. Si en este repo hay un secreto llamado `GH_PAT`
  (Settings > Secrets and variables > Actions), los issues salen a nombre de Tomás y **este aviso no le
  llega**. En ese caso, el aviso por mail del punto 2 es el que vale. Si no hay `GH_PAT`, funcionan los dos.

## 2. Aviso al correo del proyecto (recomendado, lo carga Tomás)
Manda un mail a `tunegocioaparece@gmail.com` desde esa misma cuenta de Gmail. Necesita una
**contraseña de aplicación** de Google (no es la contraseña normal y no se pega en el chat).

### Paso A: crear la contraseña de aplicación
1. Entrar a myaccount.google.com con tunegocioaparece@gmail.com.
2. Ir a **Seguridad** (o "Seguridad y acceso") y activar la **Verificación en dos pasos** si no está.
   Sin eso, la opción del paso 3 no aparece.
3. Entrar a myaccount.google.com/apppasswords, poner de nombre `Vigilia` y crear.
4. Copiar las 16 letras que aparecen (se muestran una sola vez).

### Paso B: cargar los secretos en GitHub
En el repo `aparece-vigilia`: **Settings** > **Secrets and variables** > **Actions** > **New repository secret**.
Uno por fila: el nombre exacto a la izquierda y el valor a la derecha, escrito tal cual, sin comillas.

| Nombre del secreto | Valor |
| --- | --- |
| `NOTIFICATION_EMAIL_SMTP` | `true` |
| `NOTIFICATION_EMAIL_SMTP_HOST` | `smtp.gmail.com` |
| `NOTIFICATION_EMAIL_SMTP_PORT` | `465` |
| `NOTIFICATION_EMAIL_SMTP_USERNAME` | `tunegocioaparece@gmail.com` |
| `NOTIFICATION_EMAIL_SMTP_PASSWORD` | las 16 letras del paso A, sin espacios |
| `NOTIFICATION_EMAIL_FROM` | `tunegocioaparece@gmail.com` |
| `NOTIFICATION_EMAIL_TO` | `tunegocioaparece@gmail.com` |

Opcional, para que el mail llegue en castellano (también como secretos). El mismo aviso sale cuando una
web está caída y cuando está muy lenta, por eso dice "problema":

| Nombre del secreto | Valor |
| --- | --- |
| `NOTIFICATIONS_DOWN_MESSAGE` | `Vigilia: problema con $SITE_NAME $SITE_URL (código $RESPONSE_CODE). Detalle: $ISSUE_URL` |
| `NOTIFICATIONS_UP_MESSAGE` | `Vigilia: $SITE_NAME $SITE_URL volvió a andar bien.` |

Upptime reemplaza solo las palabras con `$` (la dirección ya sale entre paréntesis). Si el código es 0,
quiere decir que la web directamente no contestó.

Como el mail sale de la misma cuenta que lo recibe, a veces Gmail no lo avisa en el celular. La prueba de
abajo sirve para confirmarlo.

## Probar que el aviso llega
En `.upptimerc.yml` hay una entrada comentada "Prueba de aviso (borrar)" que apunta a una dirección que no
existe. Sacarle el `# ` a sus dos líneas de datos, esperar a que llegue el aviso (puede tardar hasta media
hora) y volver a comentarlas. Después, **cerrar a mano** el issue "🛑 Prueba de aviso": como Upptime ya no
la revisa, no lo cierra solo. Si preferís, pedíselo a Claude.

## Qué webs se vigilan
- Las webs de clientes se suman solas cuando se publican desde `aparece-web` (paso "Publicar webs").
- La web propia y su formulario están listos y comentados en `.upptimerc.yml`: se prenden cuando
  `apareceyeleva.com.ar` esté registrado y publicado.
- La entrada "Prueba (Google)" se borra cuando haya una web de verdad en la lista (y se cierra a mano su
  issue si quedó uno abierto).
