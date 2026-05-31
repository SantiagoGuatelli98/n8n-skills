# n8n Skills para Claude Code

Colección de skills de Claude Code enfocadas en crear, optimizar y mejorar workflows de n8n.

## Skills incluidas

| Skill | Descripción |
|-------|-------------|
| [automatizaciones-n8n](./automatizaciones-n8n/) | Crea, revisa y gestiona workflows de automatización en n8n. Conecta con tu instancia para crear workflows directamente. |
| [n8n-code-javascript](./n8n-code-javascript/) | Escribe código JavaScript en nodos Code de n8n. Cubre sintaxis `$input/$json/$node`, patrones de producción, errores comunes y funciones built-in. |
| [n8n-code-python](./n8n-code-python/) | Escribe código Python en nodos Code de n8n. Equivalente a la skill de JS pero para Python. |
| [n8n-expression-syntax](./n8n-expression-syntax/) | Domina la sintaxis de expresiones `{{ }}` de n8n: referencias a nodos, manipulación de datos, errores comunes. |
| [n8n-mcp-tools-expert](./n8n-mcp-tools-expert/) | Usa las herramientas del MCP de n8n (search_nodes, get_node, validate_workflow, search_templates) de forma eficiente. |
| [n8n-node-configuration](./n8n-node-configuration/) | Configura correctamente cualquier nodo de n8n: propiedades, operaciones, dependencias entre campos. |
| [n8n-validation-expert](./n8n-validation-expert/) | Valida y corrige errores en workflows y nodos. Catálogo de errores comunes y cómo resolverlos. |
| [n8n-workflow-patterns](./n8n-workflow-patterns/) | Patrones arquitectónicos para workflows: webhooks, tareas programadas, integraciones con APIs, operaciones con bases de datos, agentes AI. |

## Instalación

```bash
# Clonar el repo
git clone https://github.com/SantiagoGuatelli98/n8n-skills.git

# Copiar las skills a Claude Code
cp -r n8n-skills/automatizaciones-n8n ~/.claude/skills/
cp -r n8n-skills/n8n-code-javascript ~/.claude/skills/
cp -r n8n-skills/n8n-code-python ~/.claude/skills/
cp -r n8n-skills/n8n-expression-syntax ~/.claude/skills/
cp -r n8n-skills/n8n-mcp-tools-expert ~/.claude/skills/
cp -r n8n-skills/n8n-node-configuration ~/.claude/skills/
cp -r n8n-skills/n8n-validation-expert ~/.claude/skills/
cp -r n8n-skills/n8n-workflow-patterns ~/.claude/skills/
```

O en Windows (PowerShell):

```powershell
$skills = @("automatizaciones-n8n","n8n-code-javascript","n8n-code-python","n8n-expression-syntax","n8n-mcp-tools-expert","n8n-node-configuration","n8n-validation-expert","n8n-workflow-patterns")
foreach ($s in $skills) {
    Copy-Item -Recurse "n8n-skills\$s" "$env:USERPROFILE\.claude\skills\"
}
```

## Uso con Claude Code

Una vez instaladas las skills, Claude Code las activará automáticamente cuando:

- Pidas crear o mejorar un workflow de n8n
- Escribas código JavaScript/Python en nodos Code
- Necesites ayuda con expresiones `{{ }}`
- Quieras validar o depurar un workflow
- Busques patrones para estructurar tus automatizaciones

También puedes invocarlas directamente:

```
/automatizaciones-n8n
/n8n-code-javascript
/n8n-workflow-patterns
```

## MCP de n8n (recomendado)

Para aprovechar al máximo estas skills, instala el MCP server de n8n:

```bash
npm install -g n8n-mcp
```

Y configúralo en `.mcp.json` en tu proyecto:

```json
{
  "mcpServers": {
    "n8n-mcp": {
      "command": "npx",
      "args": ["n8n-mcp"],
      "env": {
        "MCP_MODE": "stdio",
        "LOG_LEVEL": "error",
        "DISABLE_CONSOLE_OUTPUT": "true",
        "N8N_API_URL": "https://tu-instancia.n8n.cloud",
        "N8N_API_KEY": "tu-api-key"
      }
    }
  }
}
```
