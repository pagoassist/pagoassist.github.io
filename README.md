# PagoAssist

App para manejar bolívares, dólares en efectivo, USDT en Binance y USDC en Ronin.

- **Inicio:** saldo total, movimientos y cuánto se devalúan los bolívares en dólares.
- **Pagar:** dice si alcanza el dinero y qué conviene vender o usar primero.
- **Ajustes:** tasas, comisiones, Ronin y respaldo.

Tasas de referencia: [DolarApi](https://ve.dolarapi.com) y [CriptoYa](https://criptoya.com).
Los datos se guardan en el dispositivo. Opcionalmente se sincronizan con tu Google Drive (ver `SINCRONIZAR.md`).

## Publicar en GitHub Pages
1. Sube todos los archivos a un repositorio público.
2. Settings → Pages → Deploy from a branch → `main` → `/ (root)`.
3. Abre `https://pagoassist.github.io/` en Chrome del teléfono y toca ⋮ → Instalar app.

## Sincronizar sin Google (con un código)

En **Ajustes → Sincronizar con un código**: en un dispositivo toca *Copiar mi código*, mándalo por WhatsApp/Telegram/notas y pégalo en el otro dispositivo en *Pegar el código* → *Unir datos*. Los movimientos se unen (gana la edición más reciente y lo borrado se mantiene borrado), así que puede hacerse en ambos sentidos. No necesita cuentas ni servidores. La sincronización con Google Drive sigue disponible como opción avanzada (ver SINCRONIZAR.md).
