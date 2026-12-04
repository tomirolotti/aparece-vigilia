# Avisos de caída de Vigilia

Vigilia revisa cada web cada 5 minutos. Si una no responde, avisa de dos formas.

## 1. Aviso por GitHub (ya funciona al mergear este cambio)
- Upptime abre un issue "🛑 <web> is down" asignado a `tomirolotti`.
- GitHub manda un mail al correo de la cuenta de GitHub de Tomás y una notificación en la app de GitHub.
- Cuando la web vuelve, el issue se cierra solo (si duró menos de 15 minutos, se borra).
- Para asegurarse de recibirlo: github.com/settings/notifications > "Participating, @mentions and custom" > tildar **Email** (y **GitHub Mobile** si usás la app).

## 2. Aviso al correo del proyecto (opcional, lo carga Tomás)
Manda además un mail a `tunegocioaparece@gmail.com` desde esa misma cuenta de Gmail. Necesita una
**contraseña de aplicación** de Google (no es la contraseña normal y no se pega en el chat).

### Paso A: crear la contraseña de aplicación
1. Entrar a myaccount.google.com con tunegocioaparece@gmail.com.
2. Seguridad > activar **Verificación en dos pasos** (si no está).
3. Buscar **Contraseñas de aplicaciones** (myaccount.google.com/apppasswords), nombre: `Vigilia`, crear.
4. Copiar las 16 letras que aparecen (se muestran una sola vez).

### Paso B: cargar los secretos en GitHub
En el repo `aparece-vigilia`: **Settings** > **Secrets and variables** > **Actions** > **New repository secret**.
Uno por fila (nombre exacto a la izquierda, valor a la derecha):

| Nombre del secreto | Valor |
| --- | --- |
| `NOTIFICATION_EMAIL` | `true` |
| `NOTIFICATION_EMAIL_SMTP` | `true` |
| `NOTIFICATION_EMAIL_SMTP_HOST` | `smtp.gmail.com` |
| `NOTIFICATION_EMAIL_SMTP_PORT` | `465` |
| `NOTIFICATION_EMAIL_SMTP_USERNAME` | `tunegocioaparece@gmail.com` |
| `NOTIFICATION_EMAIL_SMTP_PASSWORD` | las 16 letras del paso A, sin espacios |
| `NOTIFICATION_EMAIL_FROM` | `tunegocioaparece@gmail.com` |
| `NOTIFICATION_EMAIL_TO` | `tunegocioaparece@gmail.com` |

Opcional, para que el mail llegue en castellano (también como secretos):

| Nombre del secreto | Valor |
| --- | --- |
| `NOTIFICATIONS_DOWN_MESSAGE` | `Se cayó $SITE_NAME ($SITE_URL). Hay que revisarla.` |
| `NOTIFICATIONS_UP_MESSAGE` | `Volvió $SITE_NAME ($SITE_URL).` |

Si el texto en castellano sale con las palabras `$SITE_NAME` sin reemplazar, borrar esos dos secretos:
el aviso sigue llegando con el texto estándar en inglés.

## Probar que el aviso llega
En `.upptimerc.yml` hay una entrada comentada "Prueba de aviso (borrar)" que apunta a una dirección
que no existe. Sacarle el `# ` a sus dos líneas, esperar 5 a 10 minutos a que llegue el aviso, y volver
a comentarla. Al comentarla, Upptime deja de revisarla.

## Qué webs se vigilan
- Las webs de clientes se suman solas cuando se publican desde `aparece-web` (paso "Publicar webs").
- La web propia y su formulario están listos y comentados en `.upptimerc.yml`: se prenden cuando
  `apareceyeleva.com.ar` esté registrado y publicado.
- La entrada "Prueba (Google)" se borra cuando haya una web de verdad en la lista.
