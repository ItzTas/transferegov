---
name: navegacao
description: Use when operating Transferegov.br / Esteira de Parcerias (parcerias.transferegov.sistema.gov.br) through a browser or Playwright - logging in with gov.br, finding a menu or screen, reading an error code like ER039, ER148, AT001, AT008, AT018, or before any create/save/disponibilizar action there. Covers state-level (estadual) emendas parlamentares, e.g. Roraima under Decreto Estadual 40.317-E/2026.
---

# Transferegov: navegação e regras de operação

## Visão geral

O sistema certo é a **Esteira de Parcerias**: `https://parcerias.transferegov.sistema.gov.br`.
**Não** é o antigo SICONV/"Discricionárias" (`discricionarias.transferegov...`, `Principal.do`). Menus,
URLs e códigos de erro do SICONV não valem aqui.

Estados também usam a Esteira para as **próprias** emendas parlamentares estaduais. Roraima usa:
a SECULT está cadastrada como Ente Estadual, e o normativo do instrumento é o "Termo de Fomento / Decreto
Estadual nº 40.317-E, de 24 de março de 2026". Não questione se o estado "aderiu". Isso já está
resolvido.

Os módulos são apps separados no mesmo domínio:

| Módulo | Caminho base | O que tem |
|---|---|---|
| Atos Preparatórios | `/ep-atos-prep-web/` | Programa, Parlamentar Estadual |
| Cadastro | `/ep-cadastro-web/cadastro/` | Ente Estadual, Terceiro Setor (OSC), usuários |

Telas, campos e URLs exatos: **`telas.md`** nesta pasta. Códigos de erro: **`erros.md`**.

## Login e sessão

1. Abra `https://parcerias.transferegov.sistema.gov.br/ep-atos-prep-web/home` com o Playwright.
2. Clique em "Entrar com gov.br". **Quem digita CPF, senha e 2FA é o usuário**, na janela do Playwright.
   Nunca peça a senha no chat e nunca a digite.
3. Espere o usuário avisar que entrou. Confira com `browser_snapshot` se o cartão "Seus Vínculos" apareceu.
4. **Vínculo:** canto superior direito, à direita do breadcrumb, mostra a unidade ativa (ex.
   "SECRETARIA DE ESTADO DA CULTURA E TURISMO - SECULT - SECULT"). Se não for a unidade da tarefa, troque
   pelo avatar → "Selecione outro vínculo para operar:".
5. **Sessão expira.** Ao lado da unidade há um relógio em contagem regressiva (~20 min). Se a página
   voltar a mostrar "Entrar com gov.br", peça novo login e retome do último passo salvo. Não refaça o
   que já salvou: confira antes na tela de consulta.

## Menu lateral (☰)

- **Cadastro**: Ente Federal · Ente Estadual/Distrital · Ente Municipal · Fundo · Colegiado ·
  Demais Instituições › (Empresa ou Consorcio · **Terceiro Setor** · Pessoa Física · Autocadastro) ·
  Usuário/Perfil
- **Programa** → Gerenciar Programa
- **Gestão da Parceria**: Parceria (propostas) · Publicação em Lote · Domicílio Bancário ·
  **Parlamentar Estadual**
- Gestão Financeira · Execução · Informações Gerenciais · Administrativo (Parlamentar Federal, Cadastro
  Bancário)

**O menu muda com o perfil e o vínculo.** Um item pode não aparecer para um usuário e aparecer para
outro. Se o item não estiver no menu, use o campo "Filtrar" do topo do menu ou a URL direta de
`telas.md` (ex. `/ep-atos-prep-web/atos-prep/parlamentar-estadual/consulta`). Se a URL também não
abrir, o perfil não tem permissão: diga isso ao usuário.

## Regras de segurança (valem para todas as skills do plugin)

| Ação | Regra |
|---|---|
| Consultar, pesquisar, abrir detalhamento | Livre. |
| Incluir/Salvar (parlamentar, OSC, usuário, programa em rascunho) | Antes da **primeira** gravação, mostre ao usuário um resumo de tudo que vai preencher e espere um "ok". Depois disso, siga gravando o que foi aprovado. |
| **Disponibilizar** programa | **Sempre** pare e peça confirmação explícita, separada, mesmo que já tenha um "ok" geral. O alerta AT008 avisa que **não dá para desfazer** e o programa fica público no Acesso Livre. "Faz rápido" ou "pode seguir" não autoriza isso. |
| Excluir qualquer coisa | Confirmação explícita, citando o item. |
| Validação do sistema | Nunca contorne com `browser_evaluate` ou JS. Erro = corrija o dado ou pare e pergunte. |

## Trabalhando com o Playwright aqui

- Use `browser_snapshot` antes de cada clique: os campos são componentes com busca (select pesquisável,
  lupa ao lado do campo) e os rótulos de `telas.md` são os nomes acessíveis.
- Campos com **lupa** (Código do Parlamentar, CNPJ) só valem depois de clicar na lupa e o sistema
  carregar o resultado. Digitar e confirmar sem a lupa deixa o campo vazio.
- Toda gravação mostra um banner "(IN001) ... realizado(a) com sucesso!". Sem esse banner, **não**
  considere salvo: tire `browser_snapshot` e leia a mensagem.
- Mensagens de erro e alerta vêm com código entre parênteses. Procure o código em `erros.md` antes de
  improvisar.

## Erros comuns

- Inventar menus do SICONV ("Programas > Consultar Programas", "Beneficiários Específicos"). Use `telas.md`.
- Procurar o beneficiário antes de a OSC existir em Cadastro > Terceiro Setor (dá ER039). Veja a skill
  `transferegov:cadastros`.
- Tratar "Salvar Rascunho" como fim do trabalho. O programa só recebe propostas depois de
  Disponibilizar, com a situação "Disponibilizado" e a tag "Recebendo".
