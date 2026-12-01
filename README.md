# transferegov

Plugin do Claude Code para operar a Esteira de Parcerias do Transferegov.br
(`parcerias.transferegov.sistema.gov.br`) pelo navegador, com o Playwright. O foco é a emenda
parlamentar estadual: cadastrar o programa, o parlamentar e o beneficiário, e disponibilizar o programa
para receber propostas.

| Skill | Para que serve |
|---|---|
| `transferegov:navegacao` | Login gov.br, menus, URLs, códigos de erro e as regras de quando pedir confirmação. As outras skills partem desta. |
| `transferegov:programa-emenda` | Fluxo completo da emenda, do parlamentar até o Disponibilizar. |
| `transferegov:cadastros` | Cadastro de OSC em Terceiro Setor (resolve o ER039) e de usuário num ente estadual. |
| `transferegov:anexos-sei` | Escolher documentos de um processo SEI e anexá-los no Transferegov. |

As telas e mensagens descritas vêm de uma sessão real de cadastro na versão 2.39.2 do sistema, em
dezembro de 2026. O que não apareceu na gravação está marcado como "não visto" em
`skills/navegacao/telas.md`. Se o sistema mudar, é esse arquivo que precisa de revisão.

## Requisitos

- MCP do Playwright (`@playwright/mcp`) para controlar o navegador.
- MCP do SEI, opcional, para ler processos e escolher documentos.
- Uma conta gov.br com vínculo na unidade que vai operar. O login é sempre feito pela pessoa, na
  janela do navegador; as skills não pedem nem digitam senha.

## Segurança

O Claude pede confirmação antes da primeira gravação de cada tarefa e, à parte, antes de qualquer
Disponibilizar. Disponibilizar não tem volta: o programa fica público no Acesso Livre.

## Instalação

Este repositório é ao mesmo tempo o plugin e o marketplace dele. Num checkout local:

```
/plugin marketplace add /caminho/para/transferegov
/plugin install transferegov@transferegov
```

Pelo GitHub, troque o caminho por `ItzTas/transferegov`.
