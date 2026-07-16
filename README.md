# Bitcoin, Otro Dinero

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Sitio educativo estático, en español, que explica el fenómeno Bitcoin desde cero: qué es, por qué existe la Red Lightning, qué aplicación instalar según el caso de uso, y cómo generar y proteger una frase semilla real — sin depender de ningún framework ni servicio externo.

Todo el sitio son archivos HTML autocontenidos (CSS y JavaScript incluidos en cada página). No hay build step, no hay dependencias que instalar, no hay backend.

---

## Contenido

| Página | Descripción |
|---|---|
| [`index.html`](index.html) | Portada con las 8 unidades del sitio |
| [`historia.html`](historia.html) | Historia del dinero: del trueque al oro, del oro al papel, del papel al fiat — y cómo encaja Bitcoin. Incluye el Problema de los Tres Generales como analogía de la prueba de trabajo |
| [`bitcoin.html`](bitcoin.html) | ¿Qué es Bitcoin? Fundamentos, cómo funciona por dentro, por qué hay solo 21 millones |
| [`lightning.html`](lightning.html) | La Red Lightning: el problema que resuelve, cómo funciona un canal, comparativa on-chain vs. Lightning |
| [`autocustodia.html`](autocustodia.html) | Wallets de autocustodia para Lightning: Phoenix, Breez / Misty Breez, Muun |
| [`otras-wallets.html`](otras-wallets.html) | Wallets custodiales (Wallet of Satoshi, Strike, Blink, Speed), avanzadas (Zeus, BlueWallet) y multi-cadena (Trust Wallet) |
| [`hardware-wallets.html`](hardware-wallets.html) | Coldcard, Trezor Safe 5, SeedSigner, Jade, BitBox02 y Keystone 3 Pro, más una comparativa de compatibilidad con CompactSeedQR |
| [`escritorio.html`](escritorio.html) | Wallets de escritorio que acompañan a las hardware wallets: Sparrow, Specter Desktop, Electrum |
| [`nodo.html`](nodo.html) | Cómo montar tu propio nodo soberano: Umbrel, RaspiBlitz, Bitcoin Core, y con qué wallet se administra cada uno |
| [`semilla-offline.html`](semilla-offline.html) | Guía educativa sobre la frase semilla (BIP39): qué es, buenas prácticas, simulador de entropía por dados |
| [`generador-offline.html`](generador-offline.html) | Generador real de cold wallet en papel — ver sección dedicada más abajo |

---

## Por qué existe este sitio

La mayoría de los recursos sobre Bitcoin en español o son demasiado técnicos desde la primera línea, o se quedan en "compra bitcoin aquí" sin explicar qué hay detrás. Este sitio intenta ocupar el punto intermedio: explicar el fenómeno completo —de forma amena, con analogías, sin asumir conocimiento previo— y terminar en recomendaciones concretas de qué aplicación instalar y cómo proteger una frase semilla.

## Características

- **Sin dependencias.** Cada página es HTML + CSS + JS inline. Se puede abrir directamente desde el sistema de archivos (`file://`) o servir desde cualquier hosting estático, incluyendo GitHub Pages.
- **Modo claro / oscuro** en toda la navegación, con preferencia guardada en `localStorage`.
- **Navegación cruzada** entre las 11 páginas, con anterior/siguiente en cada pie de página.
- **Diseño responsive**, con menú de navegación colapsable en pantallas angostas.

## El generador offline

[`generador-offline.html`](generador-offline.html) es una herramienta real de generación de semillas BIP39, pensada para usarse en una máquina air-gapped:

- Combina `crypto.getRandomValues()` del navegador con entropía adicional opcional (tiradas de dados, movimiento del ratón), mezclada vía SHA-256.
- Verificación de transcripción antes de dar por buena la semilla.
- Hoja de respaldo imprimible, sin la interfaz ni la passphrase.
- **Cero peticiones de red** después de cargar la página — se puede verificar abriendo las herramientas de desarrollador antes de generar.

La implementación de BIP39 se validó contra una implementación de referencia independiente, incluyendo el vector de prueba oficial de entropía en cero. Aun así: es una herramienta educativa / de conferencia, no ha pasado una auditoría de seguridad externa. Para fondos que realmente importan, usa una hardware wallet reconocida.

> **Este sitio no es asesoría financiera ni de seguridad.** El contenido es educativo. Verifica siempre la información por tu cuenta antes de mover fondos.

## Cómo verlo localmente

No requiere instalación. Dos opciones:

```bash
git clone https://github.com/quemadera/bitcoin_otro_dinero.git
cd bitcoin_otro_dinero
open index.html   # macOS
# o simplemente arrastra index.html a tu navegador
```

O, para servirlo como lo vería un visitante (recomendado si vas a probar el generador offline):

```bash
python3 -m http.server 8000
# luego visita http://localhost:8000
```

## Publicarlo con GitHub Pages

1. Ve a **Settings → Pages** en este repositorio.
2. En **Source**, selecciona la rama `main` y la carpeta `/ (root)`.
3. Guarda — el sitio quedará disponible en `https://quemadera.github.io/bitcoin_otro_dinero/`.

## Stack

HTML5, CSS3 (variables nativas para el sistema de temas) y JavaScript vanilla. Sin frameworks, sin bundler, sin `node_modules`.

## Contribuir

Si encuentras un error de contenido, un enlace roto, o quieres sugerir una wallet/herramienta adicional, abre un *issue* o un *pull request*. Este es un proyecto educativo en evolución — el ecosistema de Bitcoin cambia rápido y el sitio debería reflejarlo.

## Autor

Creado por [@quemadera](https://x.com/quemadera).

## Licencia

Este proyecto está disponible bajo la [Licencia MIT](LICENSE). Eso significa que cualquiera puede usarlo, copiarlo y modificarlo libremente —incluso con fines comerciales— siempre que se mantenga el aviso de copyright original.
