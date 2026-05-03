# Configurar el MCP de Zotero en Claude Code

Una sola línea en la Terminal:

```bash
claude mcp add zotero /Users/TU_USUARIO/.local/bin/zotero-mcp \
  --scope user \
  -e ZOTERO_LOCAL=true
```

## Sustituciones

- `TU_USUARIO` → tu nombre de usuario del sistema. Para averiguarlo: `echo $USER`

## Qué hace cada parte

- `claude mcp add zotero` → registra un nuevo servidor MCP llamado "zotero"
- `/Users/.../zotero-mcp` → ruta absoluta al ejecutable instalado por `uv`
- `--scope user` → disponible en todos tus proyectos, no solo en el directorio actual
- `-e ZOTERO_LOCAL=true` → modo local: usa la API HTTP del Zotero de escritorio en vez de la API web (no necesitas API key)

## Modo alternativo: API web (sin Zotero abierto)

Si quieres acceder a tu biblioteca aunque no tengas Zotero abierto, usa la API web. Necesitas:

1. Una clave API: [zotero.org/settings/keys/new](https://www.zotero.org/settings/keys/new)
2. Tu Library ID: aparece en la URL de tu biblioteca web (`zotero.org/users/XXXXXXX`)

Y el comando cambia a:

```bash
claude mcp add zotero /Users/TU_USUARIO/.local/bin/zotero-mcp \
  --scope user \
  -e ZOTERO_API_KEY=TU_API_KEY \
  -e ZOTERO_LIBRARY_ID=TU_LIBRARY_ID \
  -e ZOTERO_LIBRARY_TYPE=user
```

> **Recomendación**: empieza con modo local. Es más simple y no requiere gestionar claves. Solo pasa a API web si tienes una razón concreta (por ejemplo, ejecutar Claude en un servidor donde Zotero no está instalado).

## Verificar el registro

```bash
claude mcp list
```

Debe aparecer `zotero` en la lista. Reinicia Claude Code para que se cargue.
