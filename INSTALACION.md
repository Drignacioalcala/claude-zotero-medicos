# Instalación paso a paso

Tiempo estimado: 10-15 minutos. Pensado para alguien sin experiencia con la línea de comandos.

> **Antes de empezar**: ten Zotero de escritorio abierto y tu biblioteca cargada. Si todavía no usas Zotero, descárgalo primero desde [zotero.org/download](https://www.zotero.org/download/).

---

## 1. Abrir la Terminal

- **macOS**: `Cmd + Espacio` → escribe "Terminal" → Enter
- **Windows**: tecla Windows → escribe "PowerShell" → Enter
- **Linux**: ya sabes cómo

Todo lo que sigue lo escribes (o pegas) en esa ventana negra y pulsas Enter.

---

## 2. Instalar `uv` (gestor de paquetes Python)

`uv` es la herramienta que se va a encargar de instalar el servidor MCP de Zotero. Es como un "App Store" para herramientas Python.

**macOS / Linux:**

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Cierra la Terminal y vuelve a abrirla para que reconozca el nuevo comando.

Verifica que ha funcionado:

```bash
uv --version
```

Si te devuelve un número de versión, perfecto.

---

## 3. Instalar el servidor MCP de Zotero

```bash
uv tool install zotero-mcp-server
```

Tarda unos segundos. Al terminar verás algo como `installed 1 executable: zotero-mcp`.

---

## 4. Permitir que aplicaciones externas se conecten a Zotero

Este es el paso donde más gente se atasca.

1. Abre **Zotero**
2. Menú **Zotero → Ajustes** (en macOS) o **Editar → Preferencias** (en Windows/Linux)
3. Pestaña **Avanzado** → sub-pestaña **General**
4. Marca la casilla **"Allow other applications on this computer to communicate with Zotero"**
5. Cierra Ajustes

Sin este paso, el MCP no podrá leer tu biblioteca aunque esté instalado correctamente.

---

## 5. Configurar Claude

Elige tu opción según uses Claude Desktop, Claude Code, o ambos.

### Opción A — Claude Desktop

1. Localiza el archivo de configuración:
   - **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

2. Si el archivo no existe, créalo. Si existe, edítalo y añade el bloque de `zotero` dentro de `mcpServers`. Tienes la plantilla en [`config/claude_desktop_config.example.json`](./config/claude_desktop_config.example.json).

3. **Reinicia Claude Desktop completamente** (no vale cerrar la ventana — usa "Salir" desde el menú).

### Opción B — Claude Code

Una sola línea en la Terminal:

```bash
claude mcp add zotero /Users/TU_USUARIO/.local/bin/zotero-mcp \
  --scope user \
  -e ZOTERO_LOCAL=true
```

Sustituye `TU_USUARIO` por tu nombre de usuario del sistema. Para averiguarlo:

```bash
echo $USER
```

Cierra y vuelve a abrir Claude Code. Los MCP nuevos solo se cargan al iniciar sesión.

---

## 6. Verificar que funciona

Abre una conversación con Claude y pídele:

> "Lista mis bibliotecas de Zotero"

Si responde con tu biblioteca personal y los grupos a los que perteneces, ya está funcionando.

Otras pruebas rápidas:

> "Muéstrame los 5 artículos más recientes que he añadido a Zotero"
>
> "Busca en mi biblioteca artículos sobre [tu tema]"

---

## Problemas frecuentes

**"No accessible libraries found" o similar**
→ Zotero de escritorio no está abierto. Ábrelo y vuelve a intentar.

**"Connection refused" en `localhost:23119`**
→ No has marcado la casilla del paso 4. Vuelve a Ajustes → Avanzado de Zotero.

**El comando `zotero-mcp` no se encuentra**
→ Cierra y vuelve a abrir la Terminal. Si sigue fallando, comprueba que `~/.local/bin` está en tu `PATH`:
```bash
echo $PATH | grep -o "$HOME/.local/bin"
```

**Claude no ve la herramienta tras instalarla**
→ Los MCP se cargan al iniciar Claude. Salir y volver a entrar (no vale minimizar).

**Búsqueda semántica vacía o incompleta**
→ La primera vez tarda en indexar tu biblioteca. Pídele a Claude:
> "Actualiza la base de datos de búsqueda semántica de Zotero"

Y espera a que termine. Con bibliotecas de >1000 ítems puede tardar varios minutos.

---

## Siguiente paso

Una vez que la instalación esté confirmada, ve a [CASOS-DE-USO.md](./CASOS-DE-USO.md) para ver flujos concretos que puedes replicar.
