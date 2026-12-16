# LandAxis MCP Server

[![LandAxis MCP connector](https://glama.ai/mcp/connectors/com.land-axis/landaxis/badges/score.svg)](https://glama.ai/mcp/connectors/com.land-axis/landaxis)

Remote MCP server with lot intelligence for **Curitiba, Brazil**. Ask an AI assistant about any urban lot by street address or fiscal ID (*indicação fiscal*) and get its zoning, buildable potential, neighbors, official values and VGV / land-swap (*permuta*) estimates, from the same data as the [LandAxis](https://www.land-axis.com) map.

- **Endpoint:** `https://www.land-axis.com/mcp` (Streamable HTTP)
- **Auth:** none for public lot data; OAuth 2.1 sign-in with a LandAxis account raises the limits, and the Profissional and Enterprise plans unlock every tool (see the table below)
- **Coverage:** Curitiba/PR
- **Official MCP Registry:** `com.land-axis/landaxis`
- **Documentation (pt-BR):** https://www.land-axis.com/conector-ia

This repository holds the connector's public documentation and registry metadata. The server itself is hosted by LandAxis; there is nothing to install.

## Connect

**Claude** (claude.ai or Claude Desktop): Settings → Connectors → Add custom connector → `https://www.land-axis.com/mcp`

**Claude Code**

```bash
claude mcp add --transport http landaxis https://www.land-axis.com/mcp
```

**Codex CLI**

```bash
codex mcp add landaxis --url https://www.land-axis.com/mcp
```

**ChatGPT** (Pro, Business and Enterprise plans): Plugins → **+** → "Add custom MCP server", name it LandAxis, paste the endpoint in Server URL, choose OAuth and sign in with your LandAxis account when asked.

**Cursor and other clients** (`mcp.json`):

```json
{
  "mcpServers": {
    "landaxis": {
      "url": "https://www.land-axis.com/mcp"
    }
  }
}
```

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "landaxis": {
      "type": "http",
      "url": "https://www.land-axis.com/mcp"
    }
  }
}
```

## Tools and access

Most tools only read data. On the Profissional and Enterprise plans, three tools also write to the user's own account: `criar_projeto` (create a project with lots), `incluir_lotes_no_projeto` (add lots to a project) and `anotar_no_projeto` (add a note to a project's history). Each one first returns a summary and saves only after the user confirms. The connector never edits or deletes existing data. On ChatGPT it is read-only.

| Access | What the AI can use | Daily limit |
| --- | --- | --- |
| No account | Lot card and restrictions | 10 lots |
| Free account | Lot card and restrictions | 30 lots |
| Essencial plan | Lot card and restrictions | Unlimited |
| Profissional and Enterprise | Everything: lot card, building potential and *outorga*, official value, comparison, lot search (including minimum estimated VGV and combinations of neighboring lots) and the account's own projects, with confirmed writes | Unlimited |

Looking up the same lot again on the same day does not count. Plans: https://www.land-axis.com/planos

Main tools: `consultar_lote`, `analisar_terreno`, `consultar_restricoes_do_lote`, `listar_lotes_da_rua`, `encontrar_vizinhos`, `comparar_lotes`, `avaliar_terreno_combinado`, `consultar_preco_medio_m2`, `consultar_valor_oficial_do_lote`, `simular_outorga`, `buscar_lotes_por_criterio`, plus the account tools (projects, favorites, tasks, viability scenarios, title-deed analyses, due-diligence checklist, architectural studies, contacts, documents).

## Example prompts

- "What can be built on the lot at Rua Carmelo Rangel, 550, in Curitiba?"
- "Find vacant lots over 800 m² in Batel for a residential building."
- "Find pairs of neighboring lots in Batel that together reach an estimated VGV of R$ 50 million."
- "Create a project called Batel 1 with the lot at Rua Carmelo Rangel, 550."
- "What is the zoning and estimated value of the lot with fiscal ID 23.082.012?"
- "O que dá para construir no lote da Rua Carmelo Rangel, 550, em Curitiba?"

## Coverage and limits

Curitiba/PR. Values are estimates for an initial study, not an official appraisal, and the parameters do not replace the city's *Consulta Informativa de Lote*. LandAxis does not say whether a lot is for sale.

## Privacy and terms

- Privacy policy: https://www.land-axis.com/politica-de-privacidade
- Terms: https://www.land-axis.com/termos-de-uso
- Contact: contato@landaxis.com.br

Operated by LandAxis (LS TECNOLOGIA LTDA, CNPJ 70.255.554/0001-15), Curitiba, Brazil.
