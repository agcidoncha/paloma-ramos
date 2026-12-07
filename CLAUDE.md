# Paloma Ramos · web (palomaramos.es)

Web de **Paloma Ramos — Entrenamientos personales y quiromasaje**.
Ahora mismo es una página provisional con solo el logo, **ya publicada en https://palomaramos.es** (y www). Más adelante se quiere un sistema de citas (ver "Próximos pasos").

Este documento resume todo lo hecho para poder seguir desde otra cuenta de Claude o desde cero.
Última actualización: 2026-12-07.

---

## 1. Qué hay en esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página. Solo muestra `logo/logo-entero.svg` centrado sobre fondo blanco. |
| `logo/logo-entero.svg` | Logo completo (zapatilla + "PALOMA RAMOS" + "Entrenamientos personales y quiromasaje"). Es el que se usa. |
| `logo/logo-reducido.svg` | Solo el texto del logo, sin la zapatilla. Disponible para cabeceras, etc. |
| `favicon.svg` | Icono de la pestaña (zapatilla en blanco y negro, sacado de la web antigua). |
| `robots.txt` | Permite indexar todo menos `/maquetas/`. |
| `privado.md` | Datos privados (correo provisional de la app). **No se sube a git** (está en `.gitignore`) porque el repo es público: solo existe en este ordenador. |
| `wrangler.jsonc` | Configuración de Cloudflare: publica la carpeta como web estática con el nombre `paloma-ramos`. |
| `.assetsignore` | Archivos que **no** se publican en la web (`.git`, `README.md`, `CLAUDE.md`, `wrangler.jsonc`…). |
| `maquetas/` | Maquetas del sistema de citas (publicadas en /maquetas/ con noindex): `index.html`, `reserva.html` (lo que ve la clienta), `panel.html` (panel de Paloma: Hoy, Semana, Por confirmar, Cómo vas). Datos inventados. |
| `.claude/launch.json` | Servidor local para previsualizar (no se sube a git). |

Ver en local:

```bash
python3 -m http.server 5198
```

y abrir http://localhost:5198/

Colores del logo: naranja `#bf5b34`, morado `#853889`, amarillo `#c9c424`, negro.

---

## 2. Dónde está publicado

- **Repositorio GitHub:** https://github.com/agcidoncha/paloma-ramos (público, rama `main`).
  Se creó como `palomaramos-landing` y se renombró a `paloma-ramos`.
- **Cloudflare (Workers & Pages):** proyecto/Worker `paloma-ramos`, conectado al repo.
  - Build command: vacío. Deploy command: `npx wrangler deploy`.
  - **Cada `git push` a `main` publica automáticamente** (tarda ~45 s).
  - Dominio: **https://palomaramos.es** y **https://www.palomaramos.es** (custom domains del Worker, activos desde el 07/12/2026).
  - Dirección de Cloudflare: https://paloma-ramos.angel-787.workers.dev
- **Misma cuenta de Cloudflare** que Sonakay (`sonakay.app`), y mismos servidores de nombres.

Para publicar un cambio:

```bash
git add -A && git commit -m "mensaje" && git push
```

### Quitar las maquetas de la web

Están publicadas temporalmente en https://palomaramos.es/maquetas/ (y en https://paloma-ramos.angel-787.workers.dev/maquetas/) (con `noindex`; no salen en Google).
Para quitarlas **sin borrar los archivos**, añadir una línea `maquetas` a `.assetsignore` y subir:

```bash
echo maquetas >> .assetsignore && git commit -am "Quitar maquetas de la web" && git push
```

Para borrarlas del todo: `git rm -r maquetas && git commit -m "Borrar maquetas" && git push`.

---

## 3. El dominio palomaramos.es

- **Registrador:** OVH (misma cuenta que `sonakay.app` y `sonakay.es`). Caduca el 6 dic 2027, renovación anual.
- **DNSSEC:** desactivado (no hay que tocar nada).
- **Correo:** MX de OVH (`mx1`, `mx2`, `mx3.mail.ovh.net`) + SPF `v=spf1 include:mx.ovh.com -all`.
  En OVH (MX Plan) hay **0 cuentas de correo y 0 redirecciones**: el correo no se usa, pero los MX se mantienen.
- **Web antigua:** WordPress en el hosting de OVH (IP `213.186.33.5`). Backup de 2021 en
  `/Volumes/HD2/HD2/documentacion trabajos/Paloma Ramos/` (de ahí salió el favicon).

### Pasos de la conexión con Cloudflare

| # | Paso | Estado |
|---|---|---|
| 1 | Crear el Worker `paloma-ramos` conectado al repo | ✅ Hecho |
| 2 | Añadir `palomaramos.es` a Cloudflare (plan Free), con los registros copiados de OVH | ✅ Hecho. MX y SPF copiados y comprobados. |
| 3 | En OVH → Dominios → palomaramos.es → **Servidores DNS** → "Utilizar mis propios DNS": `mitch.ns.cloudflare.com` y `mona.ns.cloudflare.com` | ✅ Aplicado el 2026-12-07 hacia las 14:00. OVH lo aceptó ("en proceso de activación"). ✅ **Publicado por Red.es el 07/12/2026 a las 16:12**: el registro `.es` ya muestra `mitch`/`mona` (la propagación a todos los servidores puede tardar unas horas más). El correo (MX) sigue bien. |
| 4 | Cuando Cloudflare marque el dominio como **Active**: borrar en Cloudflare → DNS los 2 registros **A** (`palomaramos.es` y `www` → `213.186.33.5`) y el **CNAME `ftp`**. **No tocar** los MX ni los TXT. | ✅ Hecho el 07/12/2026. Quedan 3 MX + 3 TXT. |
| 5 | Workers & Pages → `paloma-ramos` → Settings → **Domains & Routes** → Add → Custom domain: `palomaramos.es` y `www.palomaramos.es` | ✅ Hecho el 07/12/2026 (botón **Add Domain** en la pestaña Domains del Worker). |
| 6 | Comprobar que https://palomaramos.es y https://www.palomaramos.es muestran el logo con candado y que los MX siguen ahí | ✅ Comprobado el 07/12/2026: HTTP 200 con certificado válido en los dos, MX intactos. |

Comprobar si el cambio de servidores ya está en el registro `.es`:

```bash
dig +norec NS palomaramos.es @a.nic.es
```

Si salen `mitch`/`mona` es que ya está. Comprobar el correo con `dig +short MX palomaramos.es`.

**Lección de este dominio:** con `.es`, OVH marca el cambio como "Finalizada" enseguida, pero Red.es tardó ~2 h en publicarlo (14:09 → 16:12). Con `.com`/`.app` suele ser inmediato.

**Aviso de la experiencia con Sonakay:** OVH a veces muestra un **error al cambiar los servidores aunque el cambio sí se aplica**. Antes de repetirlo, comprobar con `dig`.

---

## 4. Cómo se ha trabajado

- La persona es **Ángel** (cuenta de GitHub `agcidoncha`). Se le habla en español, paso a paso y con lenguaje sencillo.
- La extensión **Claude in Chrome no conectaba**, así que Cloudflare y OVH se hicieron **guiando a Ángel con capturas** en su Chrome, donde tiene la sesión iniciada. Claude comprueba desde la terminal con `dig` y `curl`.
- Cualquier cambio en OVH o en el DNS de Cloudflare se confirma con Ángel antes de hacerlo.

---

## 5. Próximos pasos (ideas acordadas)

**Sistema de citas**, todo en el plan gratuito de Cloudflare:

- Formulario de reserva en la web: servicio, día, hora, nombre, teléfono y email. Casilla de consentimiento RGPD.
- Las citas se **guardan** en **Cloudflare D1** (base de datos gestionada, gratis). Ángel quiere guardarlas para ver cómo va el negocio.
- Panel privado `/admin` protegido con **Cloudflare Access** (código por email), para ver, confirmar, cancelar y marcar citas, y ver estadísticas: citas por mes, por servicio y clientes que repiten.
- Aviso por email a Paloma en cada cita nueva. El correo provisional de la app (un Gmail) está en `privado.md`, que no se sube a git porque el repo es público.
- **No pedir datos de salud** en el formulario (son categoría especial en el RGPD). Hará falta una página de privacidad.
- Servicios: **entrenamiento personal presencial u online** (videollamada) y **masajes/quiromasaje presenciales**. Duraciones y horario reales aún por confirmar (las maquetas usan datos inventados).
- **Tecnología elegida para el desarrollo real: Astro** (por flexibilidad y modularidad), con el adaptador `@astrojs/cloudflare` para publicar en el mismo Worker y usar D1.
- **Estilo visual elegido** (aplicado en `maquetas/`), mezcla de dos referencias de Dribbble:
  - https://dribbble.com/shots/27840409-AI-Fitness-Home-Workout-App-Design-Personal-Trainer-UI → fondo crema, losetas pastel, botón mostaza, etiquetas oliva, titulares grandes, iconos de línea, barra de navegación flotante.
  - https://dribbble.com/shots/27583405-Productivity-Dashboard-Calendar-Mobile-App → calendario mensual en cuadrícula, lista de citas con la hora en píldora negra, cifras grandes con % y barra en degradado.
- **Prioridad: que se vea muy bien en el móvil** (clientas y Paloma lo usarán desde el teléfono).
- Antes de empezar hay que preguntar: lista de servicios, duración de cada uno, horario y si se reserva un hueco directo o se envía una solicitud que Paloma confirma.

---

## 6. Proyecto hermano de referencia

`/Volumes/Macintosh HD2/Desarrollo AI/Sonakay Landing` (`sonakay.app`): el mismo montaje con Cloudflare y OVH, hecho antes. Su README explica el proceso.
