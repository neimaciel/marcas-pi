# ™️ Registro e Defesa de Marcas

> Cliente constrói marca por anos e perde para quem depositou primeiro. Esta skill roda a busca de anterioridade com análise de colidência, deposita na classe certa, monitora a RPI com os prazos fatais de 60 dias e defende a marca contra copiadores — do INPI ao Judiciário.

**No dia a dia:** *Terça-feira, a RPI publica: um concorrente depositou marca quase idêntica à do seu cliente, para o mesmo ramo. O relógio de 60 dias da oposição começou a correr — e ninguém saberia, porque ninguém lê a RPI por hobby. A skill lê: o radar semanal cruza cada edição com a carteira de marcas do escritório e acusa a colidência. A oposição sai na semana, a marca do cliente fica protegida, e o escritório fatura um serviço que nem sabia que podia oferecer.*

## Por que usar

- 🔍 **Busca de anterioridade real** — radical, fonética e classes de Nice correlatas, com parecer de viabilidade classificado
- 📋 **Depósito estratégico** — especificação certa, nominativa × mista, multiclasse quando vale
- 📡 **Radar da RPI** — rotina semanal cruzando publicações com a carteira: oposições de saída e de defesa
- ⏱️ **Prazos fatais de 60 dias vigiados** — oposição, manifestação, recurso, pagamento da concessão (+30 extraordinário)
- ⚔️ **Enforcement** — notificação por contrafação, abstenção de uso + danos, Saci-Adm para domínios, denúncia em marketplaces

## Instalação por modelo de IA

| Plataforma | Como instalar |
|---|---|
| **Claude Code** (recomendado) | `git clone https://github.com/neimaciel/marcas-pi ~/.claude/skills/marcas-pi` → invocar com `/marcas-pi` |
| **Claude.ai / Claude Desktop** | Criar Projeto "Registro e Defesa de Marcas" → colar `SKILL.md` nas instruções → subir `workflows/`, `templates/` e `lib/` como conhecimento |
| **ChatGPT (GPT personalizado)** | Criar GPT → `SKILL.md` em *Instructions* → `workflows/`, `templates/`, `lib/` em *Knowledge* → ativar *Code Interpreter* para cálculos |
| **Gemini (Gem)** | Criar Gem "Registro e Defesa de Marcas" com `SKILL.md` nas instruções + arquivos anexados |
| **Gemini CLI** | Clonar o repo e referenciar o caminho no `GEMINI.md` do projeto |
| **Cursor / Windsurf / Codex CLI** | Clonar no repo do escritório e apontar `.cursor/rules` / `AGENTS.md` para `SKILL.md` |

> Regra de ouro: `SKILL.md` é sempre a **instrução de sistema**; `workflows/`, `templates/` e `lib/`
> são a **base de conhecimento**; `scripts/` (quando houver) só executa em plataformas com runtime.


## Comandos

```
/marcas-pi viabilidade <marca>   # busca de anterioridade + parecer
/marcas-pi depositar             # estratégia de depósito
/marcas-pi radar                 # rotina semanal da RPI
/marcas-pi defender              # contrafação: notificação → ação
```

## Aviso — ferramenta de apoio, não substituto

Esta skill instrumenta o advogado; **não** substitui julgamento profissional.
Estratégia processual, decisão de acordo e casos sensíveis são decisão humana —
artefatos que exigem essa decisão saem marcados `STATUS: AGUARDANDO DECISÃO DO ADVOGADO`.
Toda citação legal deve ser conferida na fonte antes do protocolo.

---
**Mantenedor:** [@neimaciel](https://github.com/neimaciel) · Suíte skills-advocacia · MIT
