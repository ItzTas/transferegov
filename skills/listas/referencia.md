# Listas, orientações e modelos de anexos (Gestão de Parcerias)

Fonte: 7 PDFs da página de manuais da Gestão de Parcerias do Transferegov
(`https://www.gov.br/transferegov/pt-br/manuais/transferegov/gestao-de-parcerias`). Não são manuais de tela:
são planilhas exportadas para PDF (Excel/ODS) e documentos Word. Não há screenshots, URL, número de versão do
sistema nem códigos INxxx/ATxxx/ERxxx em nenhum deles. Os dumps de texto destes arquivos **não** têm a marca
d'água "VENDA PROIBIDA" e batem com o PDF (conferido visualmente: classificação p. 1, 5 e 8; unidades p. 1;
orientações de despesa p. 2; os três modelos).

| Arquivo | Págs. | Origem | O que é | Escopo |
|---|---|---|---|---|
| `classificacao-da-despesa_lista-completa.pdf` | 41 | Excel ("Planilha1") | Tabela completa de naturezas de despesa (3.669 códigos) | **Genérica** (tabela de natureza da despesa, todas as modalidades) |
| `lista-de-unidades-de-medida.pdf` | 2 | ODS, título interno "Esteira de Parcerias - Unidade de Medida.ods" | 85 unidades de medida (sigla + nome) | **Genérica** (lista da Esteira), mas contém unidades criadas para os indicadores da LIR |
| `orientacoes_clasificacao-de-despesas.pdf` | 2 | Word | Como montar o código de 6 dígitos + 15 códigos recomendados | **Específica LIR/MMA** ("neste programa deve-se utilizar" modalidade 90) |
| `orientacoes_lista-de-resultados-esperados.pdf` | 2 | Word | Anexo I da portaria da LIR: 19 resultados esperados com indicador e unidade | **Específica LIR/MMA** |
| `modelo_comprovacao-de-capacidade-tecnica.pdf` | 2 | Word | Modelo de portfólio + currículos | **Específica LIR/MMA** (cita "LIR" e "setor da reciclagem") |
| `modelo_declaracao-de-inexistencia-de-sobreposicao-de-recursos.pdf` | 1 | Word | Modelo de declaração | Texto sem menção à LIR; publicado junto dos modelos da LIR |
| `modelo_declaracao-de-responsabilidade.pdf` | 2 | Word | Modelo de declaração com obrigações do proponente | **Específica LIR/MMA** (cita LIR, SQA, MMA, Imposto de Renda) |

LIR = Lei de Incentivo à Reciclagem; SQA = secretaria do MMA citada nos modelos (sigla não expandida nos PDFs).

## 1. Visão geral

- **Quem usa**: o **proponente/recebedor**, ao cadastrar a proposta. As listas alimentam campos do Plano de
  Trabalho (classificação da despesa e unidade de cada item) e da aba Dados (resultados esperados). Os modelos
  são anexos obrigatórios da proposta da LIR.
- **Quando**: fase de proposta (antes da análise). Os resultados esperados voltam na **Avaliação de Resultados**,
  depois da execução, quando o proponente atualiza os valores alcançados (orientações de resultados, p. 1).
- **Onde entram na tela** (contexto tirado do `tutorial-envio-de-proposta-mma.pdf`, que é de outro lote; só o
  texto foi lido, sem as telas):
  - Aba Dados da proposta: selecionar resultados esperados e informar o valor atual do indicador.
  - Aba Plano de Trabalho, no item: "Pesquise e selecione o código de classificação da despesa" (busca por nome
    ou código). "Caso a categoria Custeio (33) ou Investimento (44) não apareça na sua proposta, significa que
    esta não foi autorizada no programa."
  - Aba de anexos: "Selecione o tipo e inclua o anexo preenchido" (os modelos abaixo).

## 2. Classificação da despesa (lista completa)

Arquivo greppável: `classificacao-despesa.tsv`, nesta pasta
(3.669 linhas + cabeçalho, sem códigos duplicados).

### Estrutura do PDF

- Colunas: `CODIGO` | `NOME` | `CATEGORIA`. Legenda à direita na p. 1: "Categoria / 1 - Custeio / 2 - Investimento".
- Códigos de **6 dígitos** (294: níveis agregados e elementos, ex. `339030`) e de **8 dígitos** (3.375:
  subelementos, ex. `33903001`).
- A lista **não está ordenada**: os códigos aparecem fora de sequência (ex. p. 1 começa com `339041`, `447142`,
  `449191`, `445041`). Não dá para navegar por página; use o TSV.
- No PDF os nomes longos aparecem cortados na célula (ex. "SERVIÇOS DE TECNOLOGIA DA INFORMAÇÃO E COMUNICA...");
  o texto extraído tem o nome inteiro.
- A coluna CATEGORIA segue só o 1º dígito: todo `3…` é `1` (Custeio); todo `4…` é `2` (Investimento), inclusive
  Inversões Financeiras (`45…`) e Amortização da Dívida (`46…`). Os 6 códigos `9…` (RESERVA DE CONTINGENCIA)
  também estão com `2`.

### Colunas do TSV

`codigo	descricao	categoria_lista	cat_economica	gnd	modalidade	elemento	subelemento	pagina`

- `categoria_lista`: o valor do PDF (`1-Custeio` / `2-Investimento`).
- `cat_economica`, `gnd`, `modalidade`, `elemento`, `subelemento`: **derivados** do código por mim, seguindo a
  estrutura descrita nas orientações (1º dígito, 2º, 3º-4º, 5º-6º, 7º-8º). Os nomes de GND 6 ("Amortização da
  Dívida") e categoria 9 não estão nas orientações; GND 6 foi rotulado, 9 ficou `?`.
- `pagina`: página do PDF onde a linha aparece.
- Duas linhas tinham o dígito da categoria colado no nome no dump; corrigidas à mão:
  `44904007 SERVIÇOS DE TIC - PJ DE CARÁTER SECRETO OU RESERVADO` (dump: "RESERVADORVADO2"; final do nome
  cortado no PDF, "RESERVADO" é dedução) e `44714198 PROCESSO AUTOMÁTICO DE REINSCRIÇÃO DO EMPENHO EM RESTOS A PAGAR.`
- Uma linha quebrada em duas no dump foi juntada: `339040 SERVIÇOS DE TECNOLOGIA DA INFORMAÇÃO E COMUNICAÇÃO - PESSOA JURÍDICA`.

### Distribuição (contagem por prefixo `CG` + modalidade)

| Prefixo | Qtde | | Prefixo | Qtde |
|---|---|---|---|---|
| 33·90 | 590 | | 44·90 | 369 |
| 33·30 | 414 | | 44·30 | 188 |
| 31·90 | 330 | | 44·40 | 158 |
| 33·40 | 321 | | 45·90 | 152 |
| 33·91 | 205 | | 45·30 | 144 |
| 33·50 | 124 | | 46·90 | 53 |

Por GND: 1 Pessoal 394; 2 Juros 51; 3 Outras Desp. Correntes 1.871; 4 Investimentos 942; 5 Inversões 349;
6 Amortização 54; agregados/reserva 8.

Uso típico: `grep -P '^3390' classificacao-despesa.tsv` (custeio, aplicação direta) ou
`grep -P '^4490' …` (investimento, aplicação direta); `grep -i 'consumo' …` para buscar por nome.

## 3. Orientações para a classificação de despesas (regras): LIR/MMA

Fonte: `orientacoes_clasificacao-de-despesas.pdf`, p. 1-2.

1. O código tem **6 dígitos**: 1º categoria econômica; 2º grupo de natureza da despesa (GND); 3º/4º modalidade
   de aplicação; 5º/6º elemento de despesa (p. 1).
2. Categoria econômica: **3 = Despesas Correntes** (funcionamento e manutenção; "não geram aumento no
   patrimônio"); **4 = Despesas de Capital** (obras, equipamentos, amortização; "geram aumento no patrimônio ou
   reduzem passivos") (p. 1).
3. GND: 1 Pessoal e Encargos Sociais; 2 Juros e Encargos da Dívida; 3 Outras Despesas Correntes;
   4 Investimentos; 5 Inversões Financeiras (p. 1-2). O GND 6 não é citado.
4. **Modalidade**: "As maioria das modalidades são aplicadas ao setor público, **neste programa deve-se
   utilizar: Código 90** - Aplicação Direta Decorrente de Operação entre Órgãos, Fundos e Entidades: Quando os
   recursos são aplicados diretamente." (p. 2, grafia do original). Logo, na LIR os códigos começam por `3390` ou
   `4490`. O tutorial MMA chama isso de "Custeio (33)" e "Investimento (44)".
5. Exemplos de elemento: "Diárias (14): Gastos com deslocamento"; "Material de Consumo (30): Itens de uso
   corrente, como papel e materiais de escritório." (p. 2).
6. Tabela de códigos recomendados (p. 2), colunas `Categoria | CODIGO | NOME`:

   | Categoria | Código | Nome (como na orientação) | Nome na lista completa, quando difere |
   |---|---|---|---|
   | Despesa Corrente | 339004 | CONTRATACAO POR TEMPO DETERMINADO | CONTRATACAO POR TEMPO DETERMINADO - PES.CIVIL |
   | Despesa Corrente | 339014 | DIÁRIAS | DIÁRIAS - PESSOA CIVIL |
   | Despesa Corrente | 339018 | AUXÍLIO FINANCEIRO A ESTUDANTES | |
   | Despesa Corrente | 339020 | AUXÍLIO FINANCEIRO A PESQUISADORES | |
   | Despesa Corrente | 339030 | MATERIAL DE CONSUMO | |
   | Despesa Corrente | 339031 | PREMIACOES CULT., ART., CIENT., DESP. E OUTR. | |
   | Despesa Corrente | 339033 | PASSAGENS E DESPESAS COM LOCOMOÇÃO | |
   | Despesa Corrente | 339035 | SERVIÇOS DE CONSULTORIA | |
   | Despesa Corrente | 339036 | OUTROS SERVIÇOS DE TERCEIROS - PESSOA FÍSICA | |
   | Despesa Corrente | 339039 | OUTROS SERVIÇOS DE TERCEIROS-PESSOA JURÍDICA | |
   | Despesa Corrente | 339040 | SERVIÇOS DE TECNOLOGIA DA INFORMAÇÃO E COMUNICAÇÃO - PESSOA JURÍDICA | |
   | Despesa Corrente | 339047 | OBRIGAÇÕES TRIBUTÁRIAS E CONTRIBUTIVAS | |
   | Despesa Corrente | 339049 | AUXÍLIO-TRANSPORTE | |
   | Despesas de Capital | 449051 | OBRAS E INSTALAÇÕES | |
   | Despesas de Capital | 449052 | EQUIPAMENTOS E MATERIAL PERMANENTE | |

   Todos os 15 existem na lista completa. O texto de orientação é de 6 dígitos; a lista completa tem
   subelementos de 8 dígitos sob cada um (ex. `33903001`…). Qual nível o campo da tela aceita não está nestes PDFs.

## 4. Lista de unidades de medida (verbatim): genérica

Fonte: `lista-de-unidades-de-medida.pdf`, p. 1 (AM…ML) e p. 2 (MM…VEÍCULO). Cabeçalho: `Sigla | Unidade de Medida`.
85 linhas, na ordem e grafia do original (inclusive acentos inconsistentes e duplicatas).

| Sigla | Unidade de Medida |
|---|---|
| AM | AMPOLA |
| ANO | ANO/ANOS |
| ARR | ARROBA |
| BAR | BARRIL |
| BD | BALDE |
| BIS | BISNAGA |
| BL | BLOCO |
| BRI | BARRICA |
| BTJ | BOTIJÃO |
| C | CENTENA |
| CA | CARTUCHO |
| CAPS | CÁPSULA |
| CC | CILINDRADA |
| CH | CHAPA |
| CIL | CILINDRO |
| CJ | CONJUNTO |
| CM | CENTÍMETRO |
| CM2 | CENTIMETRO QUADRADO |
| CM3 | CENTÍMETRO CÚBICO |
| CO | CONTEINER |
| COMP | COMPRIMENTO |
| CÓPIA | CÓPIA |
| CX | CAIXA |
| D | DIA |
| DIA | DIA |
| DIAS | DIAS |
| DZ | DUZIA |
| FD | FARDO |
| FL | FOLHA |
| FR | FRASCO |
| FR-AM | FRASCO-AMPOLA |
| G | GRAMA |
| GL | GALÃO |
| GRF | GARRAFA |
| GRR | GARRAFÃO |
| H | HORA |
| HA | HECTARE |
| HAB | HABITANTES |
| H-AULA | HORA-AULA |
| HOMEM/H | HOMEM/HORA |
| JG | JOGO |
| KB | QUILOBYTE |
| KG | QUILOGRAMA |
| KHZ | KILOHERTZ |
| KM | QUILOMETRO |
| KWH | QUILOWATT-HORA |
| L | LITRO |
| LB | LIBRA |
| LOTE | LOTE |
| LT | LATA |
| M | METRO |
| M2 | METRO QUADRADO |
| M3 | METRO CÚBICO |
| MÇ | MAÇO |
| MCG | MICROGRAMA |
| MÊS | MÊS/MESES |
| MG | MILIGRAMA |
| MI | MILHA |
| MIL | MILHEIRO |
| MIN | MINUTO |
| MKGF | METRO KILOGRAMAFORÇA |
| ML | MILILITRO |
| MM | MILÍMETRO |
| MM2 | MILÍMETRO QUADRADO |
| MW | MILIWATT |
| OZ | ONÇA |
| PC | PEÇA |
| PCT | PACOTE |
| PE | PÉ |
| PE/D | PESSOA / DIA |
| PER | PERCENTAGEM |
| POL | POLEGADA |
| POTE | POTE |
| RES | RESMA |
| RM/PESS | RENDA MÉDIA/PESSOA |
| RO | ROLO |
| SC | SACO |
| T | TONELADA |
| T/KM² | TONELADA/KM² |
| T/PESS | TONELADA/PESSOA |
| UN | UNIDADE |
| VEIC/D | VEÍCULO/DIA |
| VEIC/H | VEÍCULO/HORA |
| VEIC/M | VEÍCULO/MÊS |
| VEÍCULO | VEÍCULO |

Observações:
- `D` e `DIA` têm o mesmo nome ("DIA"). Siglas com acento ou símbolo (`CÓPIA`, `MÊS`, `MÇ`, `T/KM²`, `VEÍCULO`)
  e com barra/hífen: cuidado ao digitar num select pesquisável.
- `T/KM²`, `T/PESS` e `RM/PESS` correspondem às unidades dos indicadores da LIR (Tonelada/Km², Tonelada/Pessoa,
  Renda média/Pessoa). Já "População" e "Pessoas", usadas em vários indicadores da LIR, **não** estão na lista
  (o mais próximo é `HAB` HABITANTES).
- Não há "SERVIÇO", "MÊS" sem plural nem "DIÁRIA". Para itens de serviço/mensalidade o manual não diz qual escolher.

## 5. Resultados esperados (regras + lista): LIR/MMA

Fonte: `orientacoes_lista-de-resultados-esperados.pdf`. Título: "PORTARIA DE REGULAMENTAÇÃO DA LEI DE INCENTIVO A
RECICLAGEM / ANEXO I. RESULTADOS ESPERADOS".

Regras (p. 1):
1. Resultados e indicadores servem para medir o alcance da LIR no setor e "**não serão utilizados diretamente como
   qualificador da Prestação de Contas do Projeto**".
2. Na proposta, selecionar, entre os listados, aqueles que se prevê alcançar com o projeto.
3. Para cada resultado selecionado, informar a **situação atual do indicador de forma quantitativa** (exemplo do
   tutorial MMA: "Ampliação da coleta seletiva" → "Preencher o valor da situação atual: 2500 pessoas").
4. Depois da execução, na **Avaliação de Resultados**, o proponente atualiza os impactos com os valores reais.
5. Item XIX "Outro": detalhar resultado e indicador no campo **"Problemas a serem resolvidos"** da proposta.

| Nº | Resultado esperado | Indicador | Unidade |
|---|---|---|---|
| I | Ampliação da coleta seletiva | população atendida com coleta seletiva | População |
| II | Ampliação da adesão da população à coleta seletiva | quantidade de resíduos coletados por região de coleta seletiva | Tonelada/Km² |
| III | Ampliação da quantidade de materiais recicláveis beneficiados | quantidade de materiais recicláveis beneficiados com triagem, transformação e ampliação de valor para comercialização | Tonelada |
| IV | Ampliação da recuperação de materiais recicláveis | quantidade de materiais recicláveis comercializados para a indústria transformadora | Tonelada |
| V | Redução de resíduos rejeitos | quantidade de resíduos rejeitos recicláveis | Tonelada |
| VI | Ampliação da coleta seletiva de orgânicos | população atendida com coleta seletiva de resíduos orgânicos | População |
| VII | Ampliação da produção de composto processo de compostagem | Composto Produzido | Tonelada |
| VIII | Ampliação da capacidade de destinação ou venda, composto produzido | Composto Aplicado | Tonelada |
| IX | Ampliação do número de empreendimentos de reciclagem | Empreendimento de triagem, beneficiamento ou transformação da cadeia da reciclagem criado | Unidade |
| X | Ampliação da produtividade do trabalho na reciclagem | Produtividade na triagem, beneficiamento ou transformação de recicláveis | Tonelada/Pessoa |
| XI | Ampliação ou criação de rede de comercialização de recicláveis | Número de empreendimentos comercializando em rede | Unidade |
| XII | Ampliação da qualificação do setor da reciclagem | quantidade de pessoas qualificadas | Pessoas |
| XIII | Ampliação da conscientização para a reciclagem | quantidade de pessoas sensibilizadas | Pessoas |
| XIV | Ampliação do número de empreendimentos regularizados | Número de empreendimentos regularizados | Unidade |
| XV | Ampliação da Renda Média no setor da reciclagem | Renda por posto de trabalho no setor da reciclagem | Renda média/Pessoa |
| XVI | Ampliação de Postos de trabalho | quantidade de pessoas trabalhando no empreendimento de reciclagem | Unidade |
| XVII | Ampliação de Catadores em cargos de decisões | número de catadores em cargos de decisões | Unidade |
| XVIII | Produção acadêmica | Número de estudos e pesquisas realizada | Unidade |
| XIX | Outro | Detalhar resultado esperado com indicador no campo "Problemas a serem resolvidos" da proposta |: |

(I-X na p. 1; XI-XIX na p. 2.) Os rótulos exatos que aparecem na tela (se iguais a estes) não estão neste PDF.

## 6. Modelos de declaração (anexos da proposta LIR)

Todos terminam com o bloco de assinatura "[Representante Legal]" / "Assinatura Govbr", ou seja, o documento é
assinado com a assinatura eletrônica gov.br antes de ser anexado. Nenhum traz data, local ou campo de número da
proposta.

### 6.1 Comprovação da Capacidade Técnica (`modelo_comprovacao-de-capacidade-tecnica.pdf`, p. 1-2)

- **Para quê**: portfólio do proponente "refletindo suas experiências com as atividades no setor da reciclagem
  e/ou àquelas específicas da proposta apresentada", mais o currículo da equipe técnica.
- **Placeholders**:
  - `[Nome da Entidade]` (2 vezes, no parágrafo de abertura e no do portfólio)
  - Bloco "1. Atividade/Projeto: `[Nome do Projeto Relacionado]`", repetível ("Adicionar mais projetos conforme
    necessário"), com: Objetivo `[descreva o objetivo principal]`; Período `[data de Início - Data de Conclusão`
    (colchete não fechado no original); Descrição `[detalhe as atividades desenvolvidas, ações realizadas, os
    recursos mobilizados]`; Impacto `[inclua análises ou índices, apresente resultados quantitativos e qualitativos]`.
  - Bloco "2. Currículo da Equipe Técnica que estará a frente da execução do projeto.", repetível ("Adicionar mais
    profissionais conforme necessário"), com: `[Nome do Profissional 1]`; Cargo `[Cargo na Entidade]`; Formação
    Acadêmica (sem placeholder); Experiência Profissional (sem placeholder); Função `[Função desempenhada]`;
    Resultados Obtidos `[resultados que comprovam a experiência relativa` (colchete não fechado); Papel no Projeto
    Submetido `[descrever as atividades específicas que o profissional irá atual na execução do projeto` (idem).
  - Frase incompleta no modelo: "As atividades destacadas demonstram..." (o proponente completa).
  - Assinatura: `[Representante Legal]` / Assinatura Govbr.

### 6.2 Declaração de Inexistência de Sobreposição de Recursos (`modelo_declaracao-de-inexistencia-de-sobreposicao-de-recursos.pdf`, p. 1)

- **Para quê**: o representante legal declara que não há outra fonte de recursos financeiros para executar o
  mesmo objeto da proposta enviada.
- **Placeholders** (em CAIXA ALTA no texto, sem colchetes): `NOME DO DIRIGENTE DA ENTIDADE PROPONENTE`; CPF
  `0000000000-000` (máscara do modelo, com 10+3 dígitos, diferente do CPF real de 11); `NOME COMPLETO DA ENTIDADE
  PROPONENTE`; CNPJ Nº `0000000000`; "do (a)" para ajustar o gênero. Assinatura `[Representante Legal]` /
  Assinatura Govbr.
- O texto não cita a LIR; é o único dos três que poderia servir a outro programa.

### 6.3 Declaração de Responsabilidade (`modelo_declaracao-de-responsabilidade.pdf`, p. 1-2)

- **Para quê**: o proponente declara ciência das obrigações da LIR (incentivo fiscal) e se compromete a cumpri-las.
- **Placeholders**: só `[Representante Legal]` / Assinatura Govbr. Não há campo de nome, CPF, CNPJ ou proposta.
- **Estrutura** (resumo dos compromissos, não o texto legal):
  - TER CONHECIMENTO (I-V): informações de propostas da LIR são públicas e divulgadas na internet; execução sujeita a
    acompanhamento e avaliação de resultados; legislação do incentivo fiscal; gestão dos recursos captados é
    decisão exclusiva do proponente, considerando a possibilidade real de captação futura; uso incorreto sujeita
    incentivador e/ou proponente a sanções da legislação do Imposto de Renda.
  - MANTER (I-II): comprovantes documentais de todas as fases; dados cadastrais atualizados junto à SQA.
  - PERMANECER em regularidade fiscal, tributária e previdenciária durante toda a tramitação.
  - PROMOVER a execução no prazo e forma, aplicando os recursos captados só no objeto.
  - PERMITIR E FACILITAR fiscalização (auditorias, vistorias in loco, visitas técnicas) pela SQA ou parceiros.
  - DAR PUBLICIDADE ao apoio do Ministério do Meio Ambiente e Mudança do Clima, conforme manuais de uso das marcas.
  - AVALIAR OS RESULTADOS dos valores captados, depositados e aplicados.
  - COMPROMETO-ME a: ACOMPANHAR e SANAR solicitações da SQA; OBTER E APRESENTAR ao MMA, antes do início da
    execução, alvarás ou autorizações, se necessário.
  - ATESTO a veracidade das informações e documentos.

## 7. Regras e avisos destacados

- LIR: usar **modalidade 90** (aplicação direta) → códigos `3390xx` (Custeio) e `4490xx` (Investimento)
  (orientações de despesa, p. 2).
- Se Custeio (33) ou Investimento (44) não aparece na proposta, o programa não autorizou essa categoria (tutorial
  MMA, texto).
- Resultados esperados não qualificam a prestação de contas, mas a situação atual do indicador é obrigatória ao
  selecionar um resultado, e os valores reais são cobrados na Avaliação de Resultados (resultados, p. 1).
- Resultado "Outro" (XIX) é descrito no campo "Problemas a serem resolvidos" (resultados, p. 2).
- Modelos: assinatura via gov.br pelo representante legal; regularidade fiscal exigida durante toda a tramitação;
  alvarás/autorizações antes do início da execução (declaração de responsabilidade, p. 2).
- Nenhum destes PDFs fala de limite de tamanho/formato de arquivo nem de prazos em dias.


## 8. Lacunas

- Nenhuma tela, URL, breadcrumb, rótulo de campo ou mensagem INxxx/ATxxx/ERxxx. Os nomes dos campos onde as
  listas entram ("classificação da despesa", "unidade") vêm só do texto do tutorial MMA, não de screenshot.
- Não se sabe se o campo de classificação aceita código de 6 ou de 8 dígitos, nem se a busca é por prefixo.
- Não se sabe se o select de unidade usa a sigla, o nome ou "SIGLA - NOME".
- A lista de unidades não tem as unidades "População"/"Pessoas" usadas pelos indicadores da LIR; não está claro se
  o indicador usa outra lista interna.
- Os modelos não dizem em qual **tipo de anexo** do sistema cada um deve ser anexado, nem se são obrigatórios em
  todos os programas da LIR (o tutorial MMA fala em "anexos obrigatórios", sem detalhar aqui).
- Lista completa de classificação: sem data de referência/exercício; inclui códigos públicos (transferências a
  estados/municípios, pessoal militar etc.) que não se aplicam a OSC; não há indicação de quais estão ativos no
  sistema.
