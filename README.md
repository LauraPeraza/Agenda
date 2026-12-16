# Mi Agenda

Agenda tipo diario para escribir con el lápiz en una tablet Lenovo (Android). Funciona en Chrome y se instala como app.

**Qué incluye**

- **Hoy:** un tablero con el ánimo, los eventos, los hábitos del día, el agua, el sueño, los pendientes, la gratitud, los medicamentos y vitaminas, el dinero del día, el ejercicio y el periodo.
- **Diario:** la lista de tus entradas con miniaturas, una pregunta del día y una página con renglones para escribir a mano, o en modo "Escrito" con teclado.
  - 8 herramientas: bolígrafo, pluma (el trazo cambia con la presión y la velocidad), lápiz de grafito, marcador, caligrafía, resaltador, borrador y borrar trazo entero.
  - 8 colores más uno libre, grosor ajustable, deshacer y rehacer.
  - Tres niveles de trazo (Natural, Suave y Muy suave) que estabilizan la letra.
  - Modo "Solo lápiz": la mano no raya y el dedo mueve la página. Se activa solo la primera vez que usas el lápiz.
- **Hábitos:** crea hábitos con ícono, color e ideas sugeridas, para todos los días, algunos días de la semana o cierto número de veces por semana. Muestra la semana actual, la racha y el mes completo. Puedes editarlos, archivarlos o eliminarlos.
- **Dinero:** gastos e ingresos con un teclado de números propio, atajos (+$1.000, +$5.000…) y categorías. Incluye el resumen del mes, el presupuesto con lo que te queda por día, los gastos por categoría y todos los movimientos.
- **Ciclo:** calendario del periodo con flujo y síntomas, ciclo promedio y fecha estimada del próximo periodo. Es una estimación según tus registros, no un dato médico.
- **Calendario:** tu Google Calendar dentro de la agenda.
- **Ajustes:** medicamentos, meta de agua, Google, PIN y copia de seguridad.

## Tus datos son privados

Todo lo que escribes se guarda **solo en la tablet** (en el almacenamiento del navegador). Nada se sube a GitHub ni a ningún servidor. El repositorio solo tiene el código de la app, que es igual para todo el mundo.

- **PIN:** la primera vez que abres la agenda te pide crear un PIN de 4 números. Desde ahí lo pide al abrirla y cada vez que vuelves a ella. Puedes cambiarlo en Ajustes.
- **Copia de seguridad:** como los datos viven en la tablet, descarga una copia de vez en cuando (Ajustes → Descargar copia). Si borras los datos de Chrome o cambias de tablet, puedes restaurarla.

## Publicarla con GitHub Pages

1. En el repositorio, abre **Settings → Pages**.
2. En **Source**, elige **Deploy from a branch**, rama **main** y carpeta **/ (root)**. Guarda.
3. En uno o dos minutos tendrás la dirección: `https://TU-USUARIO.github.io/mi-agenda/`.

El repositorio es público para poder usar GitHub Pages gratis. Eso no expone nada tuyo: tus datos nunca están en el repositorio, solo el código, y el PIN protege la app en tu tablet.

## Instalarla en la tablet Lenovo

1. Abre la dirección en **Chrome** en la tablet.
2. Toca el menú **⋮ → Instalar app** (o **Agregar a la pantalla principal**).
3. Ábrela desde el ícono. Funciona sin internet, salvo el calendario de Google.

**Consejo para el lápiz:** activa el botón de la mano tachada (**Solo lápiz**). Así solo escribe el lápiz, y con el dedo desplazas la página.

## Conectar Google Calendar

**Opción simple (pestaña Calendario):** en Ajustes escribe tu correo de Google y toca Guardar. Necesitas tener la sesión de Google abierta en Chrome.

**Opción completa (eventos en la página de Hoy):** necesitas un "ID de cliente" gratuito de Google. Se configura una sola vez:

1. Entra a https://console.cloud.google.com/ y crea un proyecto (por ejemplo, "Mi Agenda").
2. En **APIs y servicios → Biblioteca**, busca **Google Calendar API** y actívala.
3. En **APIs y servicios → Pantalla de consentimiento de OAuth**, elige **Externo**, ponle nombre a la app y añade tu correo como **usuario de prueba**.
4. En **APIs y servicios → Credenciales → Crear credenciales → ID de cliente de OAuth**, elige **Aplicación web**. En **Orígenes de JavaScript autorizados**, añade `https://TU-USUARIO.github.io`.
5. Copia el ID (termina en `.apps.googleusercontent.com`), pégalo en Ajustes de la agenda y toca Guardar.
6. En la página de Hoy, toca **Conectar Google Calendar** y acepta el permiso de **solo lectura**.

La agenda solo puede leer tus eventos, nunca cambiarlos. El permiso dura una sesión. Si al volver no ves los eventos, toca otra vez "Conectar Google Calendar".

## Archivos

- `index.html`: toda la app.
- `sw.js`: permite abrirla sin internet.
- `manifest.webmanifest` e íconos: para instalarla como app.
