> Machine-translated from [README.md](README.md) into Español — corrections welcome.

# MiniVibe

<div align="center">
  <img src="packages/desktop/build/README-images/MiniVibe.png" alt="MiniVibe screenshot" width="auto" />
</div>

<p align="center">
  <a href="https://deepvibe.eu/minivibe">minivibe.eu</a>
</p>

MiniVibe es la **compilación MiniMax** de la familia *Vibe* — una aplicación independiente y local-first construida sobre el motor de código abierto ZCode (Apache-2.0), centrada en un único proveedor: **MiniMax**. Comenzó como un fork de ZCode y desde entonces ha crecido hasta convertirse en su propio espacio de trabajo enfocado: un modelo, un espacio de trabajo, un socio — no un agente.

La familia *Vibe* distribuye una aplicación enfocada por proveedor — DeepVibe (DeepSeek), KimiVibe (Kimi), LamaVibe (Ollama), KlausVibe (Claude), MiniVibe (MiniMax) y TwinVibe (Gemini) — cada una con su propia personalidad, directorio de datos, base de datos de sesiones y flujo de trabajo. Las aplicaciones conviven **junto a** ZCode: ZCode para el flujo de trabajo multiproveedor, las aplicaciones Vibe para un modelo, un espacio de trabajo, un socio.

## Aspectos destacados

- **Identidad y datos propios:** personalidad, directorio de datos y base de datos de sesiones separados por cada aplicación Vibe — sin chats, tareas ni credenciales compartidos con aplicaciones hermanas.
- **Muévete sin perder el historial:** vuelve a vincular una carpeta de espacio de trabajo o mueve una sola tarea entre proyectos; las sesiones, tareas, grupos, automatizaciones, estado de archivo y memoria del proyecto permanecen intactos.
- **Vista de archivo:** archiva tareas y restáuralas desde la vista de Archivo.
- **Compatible con automatizaciones:** las tareas programadas creadas sin un hilo de destino se vinculan a su primer hilo y lo reutilizan.
- **Interfaz pulida:** fuentes Ubuntu, JetBrains Mono, Noto CJK y Noto Color Emoji incluidas; selector de emojis en el compositor (`Shift+Alt+E`); seis idiomas de interfaz.

## Descargas

Los instaladores para macOS, Windows y Linux se publican en [Releases](../../releases). El actualizador integrado comprueba este repositorio.

## Compilación desde el código fuente

Requiere Git, Node.js **24.14.0** y pnpm **10.33.2** (consulta `mise.toml`).

```bash
pnpm bootstrap
# run the MiniVibe flavor in dev
pnpm dev:desktop:mini
# package (MiniVibe flavor)
ZCODE_MINI_IDENTITY=1 pnpm bundle:desktop -- --os linux --arch x64
```

## Claves de API y endpoint de MiniMax

MiniMax utiliza claves/endpoints separados según la región y el producto de facturación. Si MiniVibe informa
`401 invalid api key`, la clave no coincide con el endpoint seleccionado:

- **Internacional** (`platform.minimax.io`): `https://api.minimax.io/anthropic` — plantilla
  predeterminada de MiniMax en MiniVibe. Usa aquí claves internacionales de M Plan (`sk-cp…`) o de pago por uso
  (`sk-ap1…`).
- **China** (`platform.minimaxi.com`): `https://api.minimaxi.com/anthropic` — selecciona la
  plantilla de China o establece esta URL base en la configuración del proveedor.
- **China M Plan** (`platform.minimax.cn`): `https://api.minimax.cn/anthropic`.

La plantilla predeterminada es la internacional. Las compilaciones de la variante Vibe usan su
configuración de proveedor incluida y desactivan las actualizaciones remotas de la configuración integrada, por lo que las versiones
upstream no pueden sobrescribir estos endpoints.

## Licencia y atribución

Construido sobre ZCode (Apache-2.0); la licencia y el NOTICE se conservan. MiniVibe es un proyecto independiente y no está afiliado con ZCode/Z.ai ni con MiniMax. MiniMax es una marca registrada de su propietario; el logotipo se utiliza con el permiso del operador.
