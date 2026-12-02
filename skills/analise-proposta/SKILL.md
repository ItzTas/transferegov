---
name: analise-proposta
description: Use when a repassador/concedente must analyse a proposal received in Transferegov.br / Esteira de Parcerias - "Iniciar Análise", Número do Processo SEI (IN005), "Incluir Análise" (Habilitação, Técnica, Jurídica, Financeira, Mérito), parecer, Aprovada / Rejeitada / Complementação solicitada, "Encaminhar para Complementação", "Estornar Início", "Concluir Análise", or a parceria "Em Análise".
---

# Analisar proposta (repassador)

**REQUIRED BACKGROUND:** use `transferegov:navegacao` (login, vínculo, regras de confirmação, `erros.md`).

## Visão geral

Quem faz é o **repassador/concedente** (na emenda estadual, a secretaria dona do programa), no vínculo
dela. A proposta chega com Situação "Em Análise (Proposta Enviada para Análise)", depois de o recebedor
usar `transferegov:proposta`.

```
Enviada para Análise ──Iniciar Análise──> Proposta Em Análise ──Incluir Análise (1 ou mais)──┐
      ^ (Estornar Início volta)                                                              │
      │                                    Encaminhar para Complementação <──────────────────┤
      │                                    Concluir Análise ──> Aprovada / Rejeitada <───────┘
```

Tudo nesta skill foi visto no treinamento 2.39.2, com uma proposta fictícia, até o "Encaminhar para
Complementação". O "Concluir Análise" (aprovar ou rejeitar) **não foi executado**: confira cada tela
com `browser_snapshot`.

## Passo 0: reúna os dados

Peça, **numa pergunta só**:

| Dado | Observação |
|---|---|
| Código da parceria | Formato `AAAA-NNNNNNNN`. |
| Número do processo SEI do repassador | Obrigatório para iniciar (IN005). Formato aceito no treinamento: `99999.000001/2026-01`. |
| Tipo(s) de análise | Habilitação, Técnica, Jurídica, Financeira, Mérito. Uma análise por registro ou várias marcadas juntas. |
| Resultado de cada análise | Aprovada, Rejeitada ou Complementação solicitada. **Quem decide é o usuário.** |
| Parecer (texto) | **Escrito ou aprovado pelo usuário.** Não redija parecer por conta própria; se o usuário pedir um rascunho, mostre e espere a aprovação do texto. |
| Responsáveis e anexos da análise | Normalmente o próprio usuário já vem listado como responsável. |

## Passos

1. **Login e vínculo.** O vínculo ativo tem que ser o do repassador dono do programa. Sem isso, a
   parceria dá **ER021** ("Você não tem permissão para acessar este recurso.").
2. **Abra a parceria para edição.** ☰ > Gestão da Parceria > Parceria, pesquise o código, **lápis**
   ("Editar"), ou direto `/ep-atos-prep-web/atos-prep/proposta/edicao/<id>`. O olho ("Visualizar") abre
   só leitura. Leia a aba **Proposta** (Dados Básicos, Participantes, anexos) antes de analisar.
3. **Aba "Análise" > "Iniciar Análise".** Abre o diálogo "Informe o Número do Processo SEI" com o aviso
   IN005. Preencha e "Salvar". O "Salvar" pode demorar alguns segundos: espere o banner "(IN001) Edição
   do Número do Processo SEI realizado(a) com sucesso!" antes de clicar de novo. Situação: "Em Análise
   (Proposta Em Análise)". **Depois disso o recebedor não consegue mais usar o "Estornar Envio".**
4. **"Incluir Análise"** (modal "Inclusão da Análise da Parceria"): Tipo de Análise (checkboxes; clique
   no rótulo), Fase da Análise (leitura, "Proposta"), Resultado da Análise, Parecer (5000), Responsáveis
   pela Análise, Anexos (Opcional). Mostre ao usuário o que vai gravar e espere o "ok". "Salvar" →
   "(IN001) Inclusão realizado(a) com sucesso!" e a linha aparece no "Histórico de Análises".
5. **Decidir o próximo passo** (confirmação **explícita e separada** para cada um):
   - **Encaminhar para Complementação**: o sistema pergunta "(AT003) A parceria <código>, será(ão)
     enviada para complementação. Deseja continuar?" → "Sim". Situação: "Em Análise (Proposta Enviada
     para Complementação)".
   - **Concluir Análise**: aprova ou rejeita conforme as análises registradas. Diálogo e resultado
     **não vistos**; trate como irreversível.
   - **Estornar Início**: volta para "Proposta Enviada para Análise". Diálogo **não visto**.
6. **Verifique** a situação no cabeçalho e o "Histórico de Análises".

## Complementação: o que o recebedor vê

Na 2.39.2, depois do "Encaminhar para Complementação", o recebedor vê a situação "Em Análise (Proposta
Enviada para Complementação)" e lê o parecer na aba Análise ("Detalhar Análise" → "Detalhamento da
Análise da Proposta"). Os campos da proposta ficaram **bloqueados** e não apareceu botão de resposta.
Como o recebedor responde à complementação **não foi descoberto**: não prometa ao usuário que a OSC vai
conseguir editar; oriente a confirmar com o suporte ou com quem opera o programa.

## Ao terminar, informe

- Código da parceria e situação final
- Análises registradas (tipo, resultado, data)
- Número do processo SEI informado
- O que o recebedor precisa fazer agora, se houver

## Erros comuns

| Sintoma | Causa e correção |
|---|---|
| ER021 ao abrir a parceria | Vínculo errado (o login pode cair em outro vínculo). Troque pelo avatar. |
| Sem botão "Iniciar Análise" | Aberta pelo olho (leitura) em vez do lápis, ou proposta ainda não enviada. |
| Diálogo do processo SEI não fecha | O "Salvar" ainda está processando. Espere o IN001; não clique de novo nem troque o número. |
| Checkbox de Tipo de Análise não marca | Clique no rótulo. |
| Resultado ou parecer não informados pelo usuário | Pare e pergunte. Nunca escolha o resultado. |
