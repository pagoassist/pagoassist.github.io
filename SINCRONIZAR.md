# Sincronizar PagoAssist con Google

Con esto, los mismos movimientos aparecen en la computadora y en el teléfono.
Los datos se guardan en tu Google Drive, en una carpeta oculta de la app (`appDataFolder`).
No se ven en Drive y solo esta app puede leerlos. No hay ningún servidor intermedio.

Hay que hacer la configuración de Google **una sola vez**. Es gratis. Los nombres de los
menús de Google pueden variar un poco.

## 1. Crear el Client ID

1. Entra a <https://console.cloud.google.com> con tu cuenta de Google y crea un proyecto (por ejemplo, "PagoAssist").
2. Menú ☰ → **APIs y servicios → Biblioteca**. Busca **Google Drive API** y toca **Habilitar**.
3. Menú ☰ → **Google Auth Platform** → **Comenzar**.
   - Nombre de la app: `PagoAssist`.
   - Correo de asistencia: el tuyo.
   - Público: **Externo**.
   - Correo de contacto: el tuyo. Acepta y crea.
4. En **Acceso a los datos** agrega el permiso `https://www.googleapis.com/auth/drive.appdata`.
5. En **Público** → **Usuarios de prueba** agrega tu correo y el de cada persona que vaya a usar la app.
6. En **Clientes** → **Crear cliente** → tipo **Aplicación web**.
   - En **Orígenes autorizados de JavaScript** pon `https://pagoassist.github.io`
     (sin barra al final y sin ruta).
   - No hace falta poner URIs de redireccionamiento.
7. Copia el **ID de cliente** (termina en `.apps.googleusercontent.com`).

## 2. Pegarlo en la app

Edita el archivo `config.js` en GitHub (lápiz ✏️), pega el ID entre las comillas y guarda con *Commit changes*:

```js
window.GOOGLE_CLIENT_ID = '123456789-abcdef.apps.googleusercontent.com';
```

Así vale para todos tus dispositivos. También puedes pegarlo en la app, en **Ajustes → Sincronizar con Google**,
pero entonces hay que hacerlo en cada dispositivo.

## 3. Conectar cada dispositivo

1. Abre la app → **Ajustes → Sincronizar con Google → Conectar con Google**.
2. Elige tu cuenta. Como la app está en modo de prueba, Google puede avisar que no está verificada: toca
   **Continuar** (o *Avanzada → Ir a PagoAssist*) y acepta el permiso.
3. Arriba aparece **☁️ Sincronizado**.

Conecta primero el dispositivo que ya tiene tus datos (la computadora). Luego conecta el teléfono **sin haber anotado nada**:
trae todo lo que hay en Google.
Si el teléfono ya tiene movimientos, la app pregunta antes de unirlos.

## Cómo funciona el día a día

- Cada cambio (ingreso, gasto, cambio, edición o borrado) sube solo unos segundos después.
- Al abrir la app en el otro dispositivo, toca **☁️ Toca para sincronizar** arriba. Google no deja renovar
  el permiso sin un toque del usuario, así que no puede hacerlo totalmente en silencio.
- Si dos dispositivos cambian el mismo movimiento, gana el cambio más reciente. Lo borrado en uno se borra en el otro.
- También se sincronizan los ajustes (comisiones, ruta de Ronin, mínimo de ahorro).
  Las tasas del día no, porque cada dispositivo las trae por su cuenta.
- Sin internet, la app sigue funcionando y sube los cambios cuando vuelva la conexión.

## Si algo falla

| Mensaje | Qué hacer |
|---|---|
| "Google rechazó el acceso" | Revisa que la **Google Drive API** esté habilitada en tu proyecto. |
| `origin_mismatch` o ventana de error de Google | El origen del paso 6 debe ser exactamente `https://pagoassist.github.io`. |
| "Access blocked" / no deja entrar | Agrega ese correo en **Usuarios de prueba** (paso 5). |
| "el navegador bloqueó la ventana de Google" | Permite ventanas emergentes para el sitio y vuelve a tocar. |
| "Google todavía está cargando" | Espera unos segundos con internet y toca otra vez. |

## Desconectar

**Ajustes → Sincronizar con Google → Desconectar.** Tus datos se quedan en el dispositivo y en tu Drive.
Para borrar también la copia de Drive, busca la app en la configuración de tu cuenta de Google y elimina sus datos ocultos.
