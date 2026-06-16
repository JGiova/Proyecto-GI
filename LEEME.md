# 💰 Finanzas Mensuales (App)

Aplicación web tipo hoja de cálculo para llevar tus **ingresos, gastos, ahorros e inversiones** mes a mes.

- ✅ Funciona **sin internet** (una vez cargada)
- ✅ Guarda los datos **localmente** en tu dispositivo (no se envían a ningún servidor)
- ✅ **Modo claro y oscuro**
- ✅ **Responsiva** (se adapta a móvil y computadora)
- ✅ **Instalable** en el teléfono como una app (PWA)

## Archivos
| Archivo | Para qué sirve |
|---|---|
| `index.html` | La aplicación completa (diseño + lógica) |
| `manifest.json` | Hace que sea "instalable" como app |
| `sw.js` | Permite usarla sin conexión |
| `icon.svg` | Ícono de la app |

---

## 🖥️ Probarla en la computadora
Doble clic en `index.html` y se abre en el navegador. Ya funciona y guarda datos.
> Nota: abriéndola así (con doble clic) **no** se puede *instalar* como app. Para instalarla, hay que abrirla desde una dirección web (ver abajo).

---

## 📲 Instalarla en el teléfono (recomendado)

Necesitas que la app esté en una dirección `https://`. Tienes dos caminos fáciles y **gratis**:

### Opción A — Netlify Drop (lo más simple, sin cuenta técnica)
1. Entra a **https://app.netlify.com/drop** desde la computadora.
2. **Arrastra la carpeta `proyectoDBA`** completa a esa página.
3. Te dará un enlace tipo `https://algo-aleatorio.netlify.app`.
4. Abre ese enlace **en el navegador del teléfono** (Chrome en Android / Safari en iPhone).
5. Instala:
   - **Android (Chrome):** aparecerá el botón "Instalar", o menú ⋮ → *Agregar a pantalla de inicio*.
   - **iPhone (Safari):** botón *Compartir* (cuadro con flecha ↑) → *Agregar a pantalla de inicio*.
6. ¡Listo! Quedará un ícono como una app normal.

### Opción B — GitHub Pages
1. Sube estos archivos a un repositorio de GitHub.
2. *Settings → Pages →* publica la rama. Te dará una URL `https://usuario.github.io/...`.
3. Ábrela en el teléfono e instálala igual que arriba.

---

## 🔒 Sobre tus datos
- Se guardan en el navegador del dispositivo (`localStorage`).
- Cada teléfono/navegador tiene su propia copia.
- Usa el botón **"Exportar copia"** para descargar un respaldo (.json) y **"Importar copia"** para restaurarlo o pasarlo a otro dispositivo.
- Si borras los datos del navegador, se borran también las finanzas → por eso conviene exportar un respaldo cada cierto tiempo.

## 🧮 Cómo se calcula
- **Balance disponible** = Ingresos − Gastos − Ahorros − Inversiones
- **Tasa de ahorro** = (Ahorros + Inversiones) ÷ Ingresos
- Cada mes se guarda por separado (selector de fecha 📅 arriba).
- Al cambiar a un mes nuevo, se copian los **conceptos** del mes anterior con montos en 0, para que solo rellenes las cifras.
