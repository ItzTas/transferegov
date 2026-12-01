# Códigos de mensagem da Esteira de Parcerias

Prefixos: **IN** = informação/sucesso, **AT** = alerta ou confirmação, **ER** = erro que bloqueia.
O texto está como aparece na tela (versão 2.39.2, dezembro de 2026). `<...>` marca a parte que varia.

| Código | Texto | Onde aparece | O que fazer |
|---|---|---|---|
| IN001 | "(IN001) Inclusão realizado(a) com sucesso!" / "Alteração ..." / "Disponibilização ..." | Depois de qualquer gravação | Confirmação de que salvou. Sem ela, não salvou. |
| IN002 | "(IN002) Informações de responsabilidade da Receita Federal. Para atualizar os dados, entre em contato com os responsáveis pela atualização." | Dados vindos da Receita (ente, OSC, usuário) | Só informativo. Esses campos não são editáveis aqui. |
| AT001 | "(AT001) Nenhum resultado encontrado para os parâmetros de consulta informados." | Qualquer consulta | Não é erro. Ex.: em Parlamentar Estadual, significa que o parlamentar ainda não foi cadastrado → "Incluir". |
| AT003 | "(AT003) A Norma Instituidora "<nome>", será(ão) excluída. Deseja continuar?" / "(AT003) O critério <texto>, será(ão) excluido. Deseja continuar?" | Excluir norma (programa) ou critério (Requisitos) | Confirmação de exclusão. Só confirme se a exclusão foi pedida. |
| AT008 | "(AT008) Após disponibilização o programa poderá ser visualizado pelo Acesso Livre e não será possivel remover a disponibilização. Deseja continuar?" | Botão Disponibilizar | **Irreversível.** Só clique "Sim" com confirmação explícita do usuário para este programa. |
| AT018 | "(AT018) O mandato atual da unidade <UNIDADE> não está cadastrado, faça o registro de um novo mandato e regularize o cadastro." | Edição de Ente / Terceiro Setor | Alerta de cadastro incompleto (aba Mandatos). Não bloqueou a inclusão de beneficiário nem a disponibilização. Avise o usuário, mas não trave a tarefa por isso. |
| (campo) | "Campo obrigatório" / "Formato inválido" / "CNPJ inválido" | Embaixo do campo | Corrija o campo. "CNPJ inválido" costuma ser dígito trocado: confira com o usuário, não "conserte" o número sozinho. |
| ER013 | "(ER013) Existem erros de preenchimento no formulário. Verifique a mensagem de erro junto a cada campo." | Ao confirmar um formulário | Leia as mensagens embaixo de cada campo (`browser_snapshot`). |
| ER039 | "(ER039) O CNPJ <cnpj> não consta no cadastro de Unidades da Esteira de Parcerias." | Incluir Beneficiário Parlamentar, ao pesquisar o CNPJ | A entidade não está cadastrada na Esteira. Cadastre-a em **Cadastro > Demais Instituições > Terceiro Setor** (skill `transferegov:cadastros`) e pesquise o CNPJ de novo no mesmo modal. Consultar Receita ou SEI não resolve. |
| ER148 | "(ER148) Ao informar GND4 - Investimento no beneficiário de emenda parlamentar é necessário informar ao menos uma categoria de despesa de Investimento." | Disponibilizar | O beneficiário tem GND4 preenchido (até "0,00" conta) e o programa não marca nenhuma Categoria de Despesa de Investimento. Se a emenda é só custeio: edite o beneficiário (lápis) e **deixe GND4 vazio**. Se tem investimento: marque a categoria em Dados > Categoria de Despesa. |

Na reunião de referência, o ER148 foi resolvido editando o beneficiário. Depois disso, a linha mostrava
"GND4 0.00" riscado. O conteúdo exato da edição não ficou visível; "deixar GND4 vazio" é a leitura mais
provável do erro e da tela, não algo observado. Se não resolver, pare e mostre a tela ao usuário.
