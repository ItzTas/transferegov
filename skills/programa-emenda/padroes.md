# Padrões de preenchimento

Os padrões de preenchimento mudam com o tempo e de um órgão para outro (em 2026, a cláusula
suspensiva mudou de um programa para o outro no mesmo dia). Por isso a skill guarda só o método para
descobrir e anotar o que cada usuário escolhe. As escolhas em si ficam num registro pessoal, fora do
repositório.

## Onde fica o registro

Sempre em **`~/.local/share/transferegov-skills/padroes/`**, dentro ou fora do repositório das
skills, com uma pasta por estado (sigla) e um arquivo por órgão:

```
padroes/
└── RR/
    ├── geral.md     o que vale para o estado todo
    ├── SESAU.md     só o que é da SESAU
    └── SECULT.md
```

Separar por órgão evita aplicar o padrão de um órgão no programa de outro (em 2026, a SECULT marcou a
cláusula suspensiva e a SESAU desmarcou, no mesmo dia). Não separe por ano: cada linha já tem a data,
e o histórico de um órgão fica num arquivo só, com uma seção por ano. Crie a pasta e o arquivo do
órgão se não existirem. Se não estiver claro se uma anotação é do estado ou do órgão, pergunte ao
usuário.

Não anote neste arquivo nem na cópia instalada do plugin: a cópia é sobrescrita a cada atualização,
e este arquivo é distribuído para todo mundo que instala a skill.

## Como usar

1. **Antes de preencher**, leia o `geral.md` do estado e o arquivo do órgão do programa, se
   existirem. Depois abra em Gerenciar Programa os 2 ou 3 programas mais recentes do mesmo órgão
   (olho ou lápis, sem gravar nada) e leia todas as abas. Se der, veja também programas de outros
   órgãos que o vínculo mostra.
2. **Se a tela diverge do registro**, mostre a diferença ao usuário e pergunte qual vale. O programa
   mais novo costuma ganhar, mas pode ser erro de quem cadastrou.
3. **Durante o preenchimento**, toda vez que o usuário corrigir um campo, ou disser "igual aos
   outros", anote no arquivo do órgão (ou no `geral.md`): data, programa, campo, o que era e o que
   ficou, e quem deu a orientação, se ele disser.
4. **Ao terminar**, veja se alguma anotação é um fato do sistema (próxima seção).

Formato de cada linha, numa seção por ano (`## 2026`):

```
- 04/12/2026 · 2026-00084 · Conta: nome personalizado "EMENDA N - SESAU" (pedido do usuário)
```

## O que sobe para a skill

Pergunta: **o sistema se comporta assim para qualquer pessoa?**

- **Sim** → vai para a skill (`SKILL.md`, `telas.md`, `erros.md`). Exemplos: com código BB Ágil
  preenchido, o Nome Personalizado é obrigatório (ER148); a Configuração de Anexos define o que a OSC
  anexa na proposta, não os PDFs do programa.
- **Não, é escolha do usuário ou do órgão** → fica só no registro pessoal. Exemplos: o nome da conta,
  o código BB Ágil de uma ação, marcar ou não a cláusula suspensiva.

Na dúvida, deixe no registro e pergunte ao usuário.
