# Inditex Stock Alarm

[![build](https://github.com/Rediaj04/Inditex-Stock-Alarm/actions/workflows/build.yml/badge.svg)](https://github.com/Rediaj04/Inditex-Stock-Alarm/actions/workflows/build.yml)
[![release](https://img.shields.io/github/v/release/Rediaj04/Inditex-Stock-Alarm)](https://github.com/Rediaj04/Inditex-Stock-Alarm/releases/latest)
![Licencia](https://img.shields.io/badge/license-NonCommercial-red)
![Windows](https://img.shields.io/badge/Windows-10%2F11-0078D6)
![.NET](https://img.shields.io/badge/.NET-10-512BD4)

Aplicación de escritorio para Windows que vigila las tallas que elijas en **fichas de webs de Inditex** (Bershka, Zara, Pull&Bear, Stradivarius, Oysho, Massimo Dutti) y te avisa con sirena, ventana emergente y una pestaña abierta en Brave.

> Proyecto personal, sin relación con Inditex. Úsalo de forma responsable y respetando los términos de cada web.

> **Solo es una alarma.** No añade a la cesta, no rellena datos y no compra nada. La compra la haces tú.

> **Gratis para uso personal y para compartir, pero no para vender.** Puedes usarlo, modificarlo y compartirlo gratis. No se permite el uso comercial, la reventa ni presentarlo como producto propio. Mantén el aviso de copyright y da crédito al proyecto original.

![Ventana principal](docs/app.png)

## Webs soportadas

| Web | Estado |
| --- | --- |
| Bershka | ✅ probado (talla 44) |
| Zara | ✅ probado (talla M) |
| Pull&Bear | ✅ probado por API (su web bloquea el headless, la API responde) |
| Stradivarius | ✅ probado (talla M) |
| Oysho | ✅ probado (talla M) |
| Massimo Dutti | ✅ probado por API (tallas 35–42) |
| Uterqüe | ➡️ redirige a Massimo Dutti |
| Zara Home | ➖ no aplica: hogar, sin tallas |

Si una web no se puede leer, la fila muestra **ERROR** y el log indica el motivo (`sin-tallas`, `api-http`…).

## Descargar y ejecutar (sin instalar nada)

1. Entra en **Releases** y descarga `InditexStockAlarm.exe` (build portable).
2. Ponlo donde quieras (Escritorio, Documentos, USB). Sin instalador ni administrador.
3. Doble clic. La primera vez te pide añadir un producto.
4. Pega la URL, pulsa **Buscar tallas**, elige tallas y dale a **INICIAR**.

Requisitos: **Windows 10/11 de 64 bits** y un navegador Chromium: **Edge** (incluido en Windows), **Chrome** o **Brave**. El monitor oculto usa el primero que encuentre; la pestaña del aviso se abre en Brave, o en tu navegador por defecto si no está.

> El ejecutable no está firmado, así que SmartScreen puede avisar una vez: *Más información → Ejecutar de todas formas*.

## Dónde guarda los datos

Portable: `config.json`, `logs/` y el perfil interno del navegador se guardan **junto al .exe** si la carpeta permite escribir. Si no, usa `%LOCALAPPDATA%\InditexStockAlarm`.

## Qué hace

- Añades cualquier producto de Inditex por URL; la app lee las **tallas reales** (M, L, 44, Única…) y te deja elegir cuáles vigilar.
- Varios colores del mismo producto se agrupan en **una sola fila**; el aviso te dice qué color tiene stock.
- **Modo API**: tras la primera carga consulta el JSON de la web (más rápido, menos peticiones y funciona aunque la página bloquee el headless).
- **Precio, color y miniatura** en cada fila (imagen de la ficha).
- Intervalo mínimo de 15 s con **candado**: si lo desbloqueas por debajo de 15 s sale un aviso rojo con los riesgos.
- **Backoff** ante fallos (30→60→120→180 s) y **watchdog** que reinicia Edge si se cae.
- **Ventana de aviso** con imagen grande, precio, botón OK, **Abrir ficha** y **Ya he comprado · pausar**; la sirena no para hasta que actúes.
- **Snooze 30 min** (el botón muestra la cuenta atrás y lo cancela), **pausar por producto** y “ya he comprado → pausar este producto”. El color del icono de la bandeja indica el estado (gris parado, verde vigilando, ámbar snooze, rojo aviso) y **al hacer clic en la notificación de Windows se abre la ficha**.
- **Ajustes**: modo de sonido (sirena+voz / sirena / voz / pitido / **tu propio WAV-MP3-WMA**), ntfy con botón de prueba, horario, modo suave, **inicio con Windows**, **arrancar minimizada**, **pantalla de la alerta (detecta tus pantallas y mueve Brave allí)**, **escala de interfaz (100/125/150 %)**, **idioma (español/inglés)**, **límite de caché y Limpiar caché** y tema oscuro/claro.
- Tooltip en la bandeja con el estado actual. Impide que Windows entre en suspensión mientras vigila.
- **Aviso de actualización** opcional (no obligatorio) si hay un Release nuevo.
- Registro en vivo con botón **limpiar** (no borra archivos), logs diarios y `logs\historial.csv` con cada cambio de stock.

![Ventana de aviso](docs/alerta.png)

## Uso

1. Pulsa **＋ Añadir producto** y pega una URL por línea (varias = varios colores).
2. Pulsa **Buscar tallas**: la app abre la ficha en un Edge oculto y lista las tallas reales con su estado.
3. Marca las que quieras (las disponibles vienen marcadas). Si la web no se deja leer, escríbelas a mano (`44`, `M,L`, `Única`).
4. Pulsa **INICIAR** (también arranca al abrir). Minimiza a la bandeja si quieres.
5. En cada producto, el menú **⋯** te deja comprobar ahora, editar tallas/nombre, pausar o eliminar.

La ventana se adapta a tamaños pequeños: los botones se envuelven y las filas no se recortan.

![Añadir producto](docs/add.png)

![Ajustes](docs/settings.png)

> La talla no se puede preseleccionar por URL: la pestaña se abre en la ficha y color correctos, y tú tocas la talla y “Añadir a la cesta”.

## Configuración

`config.json`:

```json
{
  "intervalSeconds": 15,
  "allowFastInterval": false,
  "soundEnabled": true,
  "soundMode": "both",
  "openInBrave": true,
  "ntfyTopic": "",
  "gentleMode": false,
  "scheduleEnabled": false,
  "scheduleStart": "08:00",
  "scheduleEnd": "24:00",
  "theme": "dark",
  "uiScale": 100,
  "customSoundPath": "",
  "startMinimized": false,
  "alertScreen": -1,
  "items": [
    {
      "name": "Jeans barrel",
      "url": "https://www.bershka.com/es/jeans-barrel-c0p229733871.html?colorId=428",
      "sizes": "44"
    }
  ]
}
```

- `intervalSeconds`: 15–120 (o 5–120 si desbloqueas el candado).
- `soundMode`: `both`, `siren`, `voice`, `beep`.
- `theme`: `dark` o `light` (se aplica al reiniciar).
- `alertScreen`: `-1` = pantalla predeterminada, `0` = primera pantalla, `1` = segunda…
- `ntfyTopic`: si lo rellenas, envía un push a ntfy.sh al detectar stock.

## Cómo detecta el stock

1. **API (preferido)**: descubre `storeId` y `productId` de la ficha (`pelement`, `c0p…` o el HTML), resuelve bundles y lee el JSON interno `itxrest`. De ahí salen tallas, estado, color y precio. Las siguientes comprobaciones van directas a ese JSON, sin recargar la página.
2. **DOM (respaldo)**: recarga la ficha y lee los botones de talla (`button.size-button`, `button.size-item`, el modal de Zara tras “Añadir”…), acepta banners de cookies/ubicación e ignora los carruseles de recomendados.
3. Si nada funciona, la fila muestra **ERROR** con el motivo.

## Pruebas

```bat
dotnet test tests/InditexStockAlarm.Tests/InditexStockAlarm.Tests.csproj -c Release
```

Cubren el parseo de URLs (Bershka, Zara, Pull&Bear), tallas (`44`, `M,L`), nombres deducidos y guardado/carga de `config.json`. El CI las ejecuta en cada push. Además, el workflow manual `probe.yml` comprueba fichas reales cuando lo lanzas desde la pestaña Actions, para detectar cambios en las webs.

## Problemas frecuentes

- **La fila muestra ERROR / `api-…`**: comprueba que Edge, Chrome o Brave está instalado, espera unos segundos y pulsa “Comprobar ahora”. Si sigue, la web puede estar bloqueando peticiones; el log dice el motivo exacto.
- **No suena**: revisa que `Sonido` esté ON, el volumen de Windows y el dispositivo de salida. Usa `Probar` para comprobarlo.
- **La alerta sale en otro monitor**: Ajustes → `Pantalla de la alerta`.
- **La carpeta crece mucho**: es la caché del navegador oculto (`edge-profile`). Tiene un límite; usa Ajustes → **Limpiar caché** para reiniciarla. Se recrea sola.
- **La primera comprobación tarda**: se está creando el perfil del navegador; las siguientes van directas a la API y son mucho más rápidas.

## Actualizar

Descarga el nuevo `InditexStockAlarm.exe` desde Releases y reemplaza el anterior; `config.json` y `logs/` se conservan. Para llevar la app a otro PC, copia el exe y `config.json`.

## Privacidad

- Sin cuenta, sin telemetría y sin analíticas.
- `config.json`, `logs/` y el perfil del navegador se quedan en tu PC.
- Solo si rellenas `ntfyTopic`, la app envía el nombre del producto, el estado de la talla y la URL a ntfy.sh.

## Compilar

```bat
build-release.cmd
```

Genera `release\InditexStockAlarm.exe` (autocontenido). Build rápida que usa el runtime instalado:

```bat
dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o publish
```

## Límites conocidos

- Solo Inditex; los selectores pueden necesitar ajustes si rediseñan las fichas.
- Con 15 s, un reestock muy corto puede escaparse.
- Si la app o el PC se apagan/suspenden, deja de vigilar.
- No automatiza la compra.

## Atribución

Si copias o redistribuyes este proyecto (o una versión modificada), mantén el archivo `LICENSE` con el aviso de copyright, da crédito al proyecto original y no lo presentes como propio ni lo vendas. Un enlace al repositorio original es obligatorio cuando sea razonablemente posible.

## Licencia

Código disponible, uso no comercial. Ver [LICENSE](LICENSE). Se permite el uso personal y compartirlo gratis; no se permite el uso comercial, la reventa ni presentarlo como propio.
