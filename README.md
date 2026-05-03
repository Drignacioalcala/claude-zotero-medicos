# Claude + Zotero para médicos e investigadores clínicos

Guía de instalación y casos de uso para conectar **Claude** (Desktop o Code) con tu biblioteca **Zotero** mediante un servidor MCP.

Pensada para médicos, residentes e investigadores clínicos **sin formación técnica previa**.

---

## ¿Qué es esto?

Una guía paso a paso + plantillas de configuración para que tu asistente Claude pueda:

- Buscar en tu biblioteca de Zotero por palabra clave o por significado (búsqueda semántica)
- Leer el texto completo y las anotaciones de tus PDFs
- Añadir referencias por DOI o URL automáticamente
- Organizar colecciones, etiquetas y notas
- Detectar artículos retractados antes de que los cites (Scite)

Todo desde una conversación normal con Claude. Sin copiar y pegar entre ventanas.

## ¿Qué NO es esto?

**No es un MCP nuevo.** El servidor que hace el trabajo de fondo es [`zotero-mcp`](https://github.com/54yyyu/zotero-mcp), un proyecto open source de **Yu Yang (@54yyyu)**. Todo el crédito técnico es suyo.

Lo que aporta este repositorio:

- Una guía de instalación pensada para alguien que **no programa**
- Plantillas de configuración listas para copiar-pegar (Claude Desktop y Claude Code)
- **Casos de uso clínicos y de investigación reales**, con flujos concretos que puedes replicar
- Resolución de los problemas más frecuentes con los que choca un usuario no técnico

---

## Empezar aquí

1. **[INSTALACION.md](./INSTALACION.md)** — paso a paso (≈10 minutos si Zotero ya está instalado)
2. **[CASOS-DE-USO.md](./CASOS-DE-USO.md)** — flujos reales de revisión bibliográfica, TFM, detección de retracciones y más
3. **[config/](./config/)** — plantillas listas para copiar a tu configuración

---

## Requisitos previos

- macOS, Windows o Linux
- [Zotero de escritorio](https://www.zotero.org/download/) instalado y con tu biblioteca sincronizada
- [Claude Desktop](https://claude.ai/download) o [Claude Code](https://docs.claude.com/claude-code) instalado
- 10 minutos

No hace falta saber programar. No hace falta saber qué es un MCP. No hace falta crear cuentas adicionales.

---

## Atribución

- **Servidor MCP de Zotero**: [54yyyu/zotero-mcp](https://github.com/54yyyu/zotero-mcp) — licencia y autoría del proyecto upstream
- **Guía y casos de uso**: Dr. Ignacio Alcalá Rueda (Médico ORL · IA aplicada a medicina)

## Licencia

[MIT](./LICENSE) — siéntete libre de copiar, adaptar y compartir esta guía. Si la usas en tu hospital, servicio o curso, una mención es bienvenida pero no obligatoria.
