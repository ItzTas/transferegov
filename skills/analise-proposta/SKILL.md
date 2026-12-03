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

Tudo nesta skill foi testado no treinamento 2.39.2 com uma proposta fictícia: iniciar, registrar
análises, encaminhar para complementação, desfazer o encaminhamento e concluir com aprovação. Só a
rejeição não foi executada. Perfil exigido: "Gestor Repassador - Atos Preparatórios - nível 1" (único com
"Realizar Análise"; ver `navegacao/perfis.md`).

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
   - **Concluir Análise**: o sistema pergunta "(AT012) A análise será concluída. Deseja continuar?" →
     "Sim". Antes, o programa pode exigir certos tipos: sem eles dá **ER090** ("Para concluir a análise
     é necessário registrar a(s) análise(s) na(s) fase(s): Proposta (Análise Financeira) com resultado
     Aprovada ou Rejeitada."); registre o tipo pedido e conclua de novo. Com análises aprovadas, a
     situação vira "Em Análise (**Proposta Aprovada e Plano de Trabalho Enviado para Elaboração**)",
     aparecem as abas Plano de Trabalho e Dados Bancários e o rodapé passa a ter só "Estornar Conclusão
     da Análise". A vez passa ao recebedor (plano de trabalho, em `transferegov:proposta`). Se o
     plano veio junto com a proposta (programa sem dispensa), a Fase da Análise é "Proposta e Plano
     de Trabalho" e a conclusão leva direto à situação "Aprovada", com o mesmo rodapé.
   - **Estornar Início**: sem diálogo, volta para "... Enviada(s) para Análise". Com análise registrada
     dá ER082: antes é preciso "Excluir Análise" (botão da linha no Histórico de Análises, AT003).
     Peça confirmação ao usuário antes de cada um.
   - **Estornar Conclusão da Análise**: sem diálogo, volta para "Em Análise (... em Análise)" com os
     botões de análise de novo. Peça confirmação antes.
   - **Depois de encaminhar para complementação**, o repassador só tem "Estornar Envio" (sem diálogo):
     ele desfaz o encaminhamento e volta para "Proposta Em Análise", com os botões de análise de novo.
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
| ER090 ao concluir | Falta análise de um tipo exigido (a mensagem diz qual). Inclua e conclua de novo. |
| Sem botões de análise, só "Estornar Envio" | A proposta está encaminhada para complementação. "Estornar Envio" desfaz (pergunte antes). |
| ER082 no "Estornar Início" | Há análise registrada depois do início. Exclua a análise (AT003) só se o usuário pedir; depois estorne. |
| Sem botão "Iniciar Análise" | Aberta pelo olho (leitura) em vez do lápis, ou proposta ainda não enviada. |
| Diálogo do processo SEI não fecha | O "Salvar" ainda está processando. Espere o IN001; não clique de novo nem troque o número. |
| Checkbox de Tipo de Análise não marca | Clique no rótulo. |
| Resultado ou parecer não informados pelo usuário | Pare e pergunte. Nunca escolha o resultado. |
