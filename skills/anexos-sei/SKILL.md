---
name: anexos-sei
description: Use when files from an SEI process (estatuto, ata, certidões, checklist, plano de trabalho) must be attached in Transferegov.br / Esteira de Parcerias - programa anexos, Terceiro Setor anexos, or any "Selecione os arquivos" upload there - or when choosing which SEI documents to send.
---

# Anexar documentos do SEI no Transferegov

**REQUIRED BACKGROUND:** use `transferegov:navegacao` (regras de confirmação, `telas.md`).

## Visão geral

O fluxo tem três etapas: escolher os documentos no SEI, conseguir os arquivos **em disco** e subir com
o Playwright. A parte difícil é a do meio, porque o MCP do SEI não grava arquivo em disco.

## 1. Escolher os documentos (MCP do SEI)

- `sei_arvore_processo(protocolo_formatado)` lista os documentos. Mostre a tabela ao usuário e confirme
  **quais** vão para o Transferegov e com qual Descrição/Tipo do Anexo.
- Para conferir o conteúdo (ex. validade de uma certidão), use `sei_ler_documento`, que extrai o
  texto. Se uma certidão estiver vencida, **pare e pergunte** antes de anexar. Quem decide se isso
  bloqueia é o usuário.

## Onde cada documento vai: pergunte, não decida

| Destino | O que foi visto |
|---|---|
| Anexos do programa (Dados ou Beneficiários e Contas) | Documento do **concedente** sobre o programa. Na referência, o PDF do checklist do decreto. |
| Terceiro Setor > Anexos | Existe na **inclusão** da OSC (Anexo + Tipo do Anexo). As opções de Tipo do Anexo e uma seção de anexos na edição de OSC já cadastrada **não foram vistas**. |
| Proposta | Os tipos configurados em "Configuração de Anexos" (ex. "Check List do Decreto nº 40.317/2026") sugerem que a documentação de habilitação chega na proposta, enviada pela OSC. A tela de proposta **não foi vista**. |

Para "documentos de habilitação da entidade", mostre essas opções e pergunte ao usuário onde anexar.

## 2. Conseguir os arquivos em disco

| Caminho | Quando |
|---|---|
| **Usuário baixa** do SEI e passa os caminhos absolutos | Padrão. Funciona sempre. |
| Playwright abre o SEI web, logado pelo usuário, e baixa o documento | Alternativa **não testada**. Confira o caminho do arquivo baixado antes de usar. |
| `sei_baixar_anexo` | **Não use para subir arquivo.** Ele devolve base64 dentro da conversa (limite de 10 MB, só documentos externos 📎). Um PDF comum enche o contexto. No máximo, use para confirmar o tamanho. |

Documentos **internos** do SEI (📄: despacho, parecer, nota técnica) não são PDF prontos: o usuário
gera o PDF no SEI ("Gerar PDF") e passa o arquivo.

Antes de subir, confira os limites da tela: Documentos e Planilhas até **60 MB**, Imagens até
**1 MB**. Uma imagem maior que isso deve ser convertida para PDF pelo usuário. Não comprima nem altere
documento oficial por conta própria.

## 3. Subir no Transferegov (Playwright)

1. Abra o "+" da seção de anexos certa:
   - Programa: Dados > Anexos (Opcional), ou Beneficiários e Contas > Anexos (Opcional)
   - OSC: Terceiro Setor > Anexos
2. Clique em "Selecione os arquivos". O Playwright abre o seletor de arquivo; use
   `browser_file_upload` com os **caminhos absolutos**.
3. Preencha Descrição (programa) ou Tipo do Anexo (Terceiro Setor) com o que foi combinado no passo 1.
   Depois clique "Confirmar" (programa) ou "Incluir" (Terceiro Setor).
4. **Grave a tela.** No programa, a tabela mostra "Será gerado após salvar" até você clicar em
   "Salvar Rascunho". Sem isso, o anexo se perde. Espere o IN001.
5. Confira a tabela: cada arquivo do passo 1 tem que aparecer com Nome do Arquivo e Data e Hora.

## Ao terminar

Informe a lista de arquivos anexados (nome, descrição e onde ficaram) e os que ficaram de fora, com o
motivo.
