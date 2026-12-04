# Tirar os dados do programa do processo SEI da emenda

Referência para o Passo 0 da `SKILL.md`. Leia o processo com o MCP do SEI (`sei_arvore_processo`,
`sei_ler_documento`). Tudo aqui foi visto em RR, emendas da LOA 2026, em 03/12/2026.

## Achar o processo

- A planilha de estimativa da SECONV ("Estimativa de emendas impositivas em processo de formalização")
  traz emenda, parlamentar, concedente, OSC, valor, instrumento, **processo SEI** e ação. O número do
  processo pode estar errado: o da IVC (37101.001291/2026.72) não existia, e o processo real era o da
  SECULT, achado pela especificação ("INSTITUTO IVC").
- A planilha de controle da SECONV ("PLANILHA SELC-SECONV 005", anexada no SEI, uma aba por ano) tem
  uma linha por destino de cada emenda, com autor, órgão, objeto, valor, processo e situação. É nela que
  aparece como uma emenda foi **dividida** (a 42 de 2026 tem quatro linhas, uma por OSC, que somam o
  valor da LOA).
- No MCP, o protocolo pode ir com ponto ou hífen antes do dígito (`37101.000528/2026.06` ou `-06`).
  `sei_pesquisar_processos` faz busca no texto e traz muito ruído; prefira o número.

## Qual documento dá cada campo

| Campo do programa | Documento | Observação |
|---|---|---|
| Autor (código do parlamentar), nº da emenda, ação, valor | **QDD** / espelho da emenda | É a página da LOA no DOE nº 5104 (11/02/2026), com o formulário da emenda. Mesmo texto do Diário da ALE. |
| GND | Natureza da despesa no QDD | 3.3.x.x = custeio = GND3; 4.4.x.x = investimento = GND4. |
| Objetivo do Programa | "META" do espelho | O usuário prefere copiar o espelho, não o plano de trabalho. |
| Problema(s) a ser(em) resolvido(s) | "Justificativa" do espelho | Idem. |
| Se houve remanejamento | **Ofício do deputado** pedindo o remanejamento | Vale mais que o espelho: use a "Meta nova" e a "Justificativa nova" e o valor novo. Só o autor assina esse pedido, então o ofício também prova a autoria. |
| Confirmação de valor, natureza e autor | Declaração de Disponibilidade Orçamentária (DDO) | Assinada pelo secretário da pasta. |
| CNPJ e razão social | **Cartão CNPJ** do processo | Não copie o CNPJ de planilha nem de texto lido de PDF. |
| Público-Alvo | Texto genérico | O usuário usou "População do Estado de Roraima." |
| Resultados Esperados | Texto genérico | O usuário pediu algo **genérico**, sem nome de evento. Ex.: "Ampliação do acesso da população do Estado de Roraima à cultura e fortalecimento da produção e da difusão cultural no Estado." Monte com palavras do espelho e do nome da ação. |
| Tipo de Instrumento, normativo, categoria de despesa | Plano de trabalho aprovado ou Justificativa de Inexigibilidade | Ex.: "Termo de Fomento", "exclusivamente custeio", "custeio de serviços de terceiros". |
| Requisitos | "Checklist Fomento" anexado no processo | Ver "Requisitos" abaixo. |

Se o usuário quiser textos mais completos, use o **plano de trabalho aprovado mais recente** (o
processo pode ter várias versões; vale a última aprovada pela secretaria, não a primeira enviada pela
OSC). Documentos sem assinatura (nota técnica, justificativa em minuta) não valem como fonte.

Diga ao usuário de onde saiu cada valor (documento e número SEI). Quando o texto for montagem sua,
diga isso.

## Código orçamentário (campo Unidade Gestora)

O código que vale é o da **unidade que executa a emenda**, e ela pode não ser a secretaria. Em 2026,
a emenda 1 da SESAU sai da UO **20601 – Fundo Estadual de Saúde**, não da 20101 (SESAU).

Onde achar, do mais direto ao menos direto:

1. **Pedido de empenho (PED)** da emenda, ou de outra emenda do mesmo órgão e tipo. Traz "Unidade
   Orçamentária: 20601 - Fundo Estadual de Saúde", "Unidade Gestora: 0001 - FUNDES - UG Executora" e a
   dotação completa (`20601.0001.10.301.078.2179...`). Fica no processo de empenho (`20101.xxxxxx`),
   que se acha com `sei_pesquisar_processos` pelo nome da OSC ou pelo número da emenda.
2. **QDD/espelho** e **DDO**: mostram a UO da dotação (ex. "UO 20.601").
3. **Manual Técnico do Orçamento (MTO) da SEPLAN** (`seplan.rr.gov.br/wp-content/uploads/<ano>/08/MTO-<ano>.pdf`):
   o Anexo III lista as UOs e o Anexo IV as UGs (4 dígitos: `0000` UG Orçamentária, `0001` UG
   Executora). Baixe com `curl` e procure com `pdftotext` + `grep`. Serve para traduzir o código em nome,
   não para saber de qual UO sai a emenda.

| Órgão | UO da secretaria | UO de fundo | UG executora |
|---|---|---|---|
| SESAU | 20101 Secretaria de Estado da Saúde | 20601 Fundo Estadual de Saúde (FUNSESAU/FUNDES) | 0001 |
| SECULT | 34101 Secretaria de Estado da Cultura e Turismo | — | 0001 |

Fonte da tabela: MTO 2025, Anexos III e IV. A 20601/0001 foi confirmada num PED de novembro de 2026.

No programa 2026-00084 (emenda 1, SESAU) o usuário pôs **`20101`** (UO da secretaria) no campo
Unidade Gestora, e o campo aceitou só os 5 dígitos. Não está registrado o que foi posto nos programas
2026-00078 a 00080. Confirme com o usuário qual código usar (o da unidade executora ou o da
secretaria).

## Armadilhas

- **Erro de leitura do PDF escaneado** (o texto vem por OCR). Vistos em 2026: `000I` no lugar de
  `0001`, `n'` e `n"` no lugar de `nº`, `$ 5n` no lugar de `§ 5º`, `art.13` no lugar de `art. 113`.
  Revise todo texto copiado de PDF antes de colar, sobretudo CNPJ e números.
- **CNPJ errado em planilha:** a planilha de controle da SECONV tinha o CNPJ da SATUAL como
  `05.747.241/0001-22` e `05.747.24/0001-22`; o certo, do cartão, é `05.747.024/0001-22`.
- **Erro no próprio SEI:** a Justificativa de Inexigibilidade da emenda 3 da SESAU dizia "Emenda nº 1".
  Confira número, valor e OSC entre os documentos e avise o usuário da divergência.
- **`sei_ler_documento`:** use o **número SEI** do documento (`protocoloFormatado` da árvore). Com o id
  interno ele pode abrir outro documento ou dizer "não encontrado". Documento de poucos dias pode ainda
  não estar indexado e não abrir.
- **"Processo não encontrado" para processo que existe:** em 04/12/2026, `sei_consultar_processo` e
  `sei_arvore_processo` deram esse erro pelo número para 37101.000316/2026.11 (Reflorescer) e
  37101.000398/2026.01 (Conecta Gente), com ponto, hífen ou só dígitos, enquanto outros processos abriam
  normalmente. Os dois abriram pelo **IdProcedimento** (`sei_arvore_processo("24136040")`). Para achar o
  id: `sei_pesquisar_processos` pela especificação (nome da OSC, "Emenda nº 38/2026") ou o link de um
  documento de outro processo que cite este. Não conclua que o número da planilha está errado antes de
  tentar o id.
- **Árvore grande:** processos com 80+ documentos estouram o limite de saída. O resultado vai para um
  arquivo; extraia com `jq` só número SEI, tipo, nome, unidade e se está assinado. A árvore do
  Reflorescer voltou com exatamente 200 documentos, o que pode ser um teto do MCP: se der 200, os
  documentos mais recentes podem ter ficado de fora.

## Um programa por projeto

O que define o programa é a **parceria** (projeto, plano de trabalho, processo e conta próprios), não o
número da emenda:

- **Uma emenda, dois destinos** (ex.: a 42 de 2026, SATUAL e Associação de Bandas e Fanfarras): dois
  programas, cada um com o Objetivo e o Problema do seu projeto.
- **Duas emendas, um destino** (ex.: IVC, emendas 118 e 194, um projeto só): um programa com duas linhas
  de beneficiário parlamentar, e o Valor Global é a soma.

O sistema aceita os dois arranjos; é decisão do usuário. Proponha este padrão e pergunte.

Nem toda emenda do processo vira linha de programa. Em RR, 2026, o usuário tirou:

- **Emenda que entrou como termo aditivo** de uma parceria já formalizada por outra emenda (a 38 virou
  1º Termo Aditivo do Termo de Fomento 14/2026, que era da 40): ela não ganha programa.
- **Emenda não impositiva** (não obrigatória): ficou fora por causa do bloqueio orçamentário do ano (a 358
  estava no plano de trabalho do Reflorescer, mas saiu, e o Valor Global ficou menor que o do plano).

Por isso, confira o tipo de cada emenda (individual impositiva, coletiva impositiva ou coletiva não
impositiva) no ofício ou no QDD, e procure "termo aditivo" no processo.

## Requisitos a partir do checklist

O "Checklist Fomento" (Decreto 40.317-E/2026) tem 19 itens com Especificação e Dispositivo Legal (as
colunas "Entregue Sim/Não" são da análise, não do programa). O padrão do usuário em 2026:

- uma linha por item, no formato `01 - <especificação> | Dispositivo legal: <dispositivo>`;
- tudo no bloco **Condicionantes para Recepção de Recursos**; Habilitação e Regularidade vazias;
- **Cláusula Suspensiva: pergunte.** No 2026-00079 (SECULT) o usuário pediu marcada em todas; no
  2026-00080 (SESAU), no mesmo dia, pediu desmarcada em todas;
- itens com mais de 300 caracteres resumidos (limite do campo, ver `navegacao/telas.md`), mantendo o
  dispositivo legal.

O PDF do checklist é escaneado: renderize as páginas (`pdftoppm`) e leia as imagens.
