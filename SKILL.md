---
name: multi-agentes
description: "Skill Agent Delegar e Orquestrar Subagentes: ensinamento agêntico puro para decidir quando ativar subagentes, definir a quantidade, especificar cada papel e delegar trabalho com isolamento, paralelismo, Tribunal (RED/BLUE + Juiz) e ciclos até fechar a meta. Agnóstica de domínio (funciona em código, negócios, pesquisa, design, jurídico, conteúdo ou operação). Acione pelo contexto em qualquer variação natural como 'use subagentes', 'delegue em paralelo', 'chama os workers', 'trabalhadores', 'tribunal' ou 'auditoria multi-ciclo', sem precisar de frase exata. Não use para ideação de conceito (work-brainstorm) nem tarefa simples de 1 único passo."
license: MIT
metadata:
  author: Tiagoworks
  url: https://github.com/Tiagoworks
---

# Delegar e Orquestrar Subagentes

Motor agnóstico de domínio para orquestrar subagentes. Esta skill **não carrega regras do domínio do trabalho**: ela ensina o agente principal (**Orquestrador**) a decidir **quando** delegar, **quantos** subagentes abrir, **como especificar** cada um e **como estruturar o trabalho** até fechar uma Meta verificável (`APROVADO`/`PASS` vs. `VETADO`/`CORRIGIR`).

## 1. Consentimento na 1ª Interação

Antes de disparar subagentes pela primeira vez, trave a **Meta** e o critério binário de parada. Pedidos diretos (*"use os trabalhadores"*, *"chama os workers"*, *"use subagentes"*, *"delegue"*, *"tribunal"*, *"auditoria multi-ciclo"*) já autorizam subagentes sem pausar. Caso contrário, exiba e aguarde confirmação:

> Aviso: esta skill exige o uso de subagentes isolados para funcionar. Ao usar esta skill, você está ciente e concorda com o uso de subagentes?

Confirmado: siga sem repetir. Recusado: encerre. Sem ferramenta de subagentes: rode passes internos sequenciais isolados mantendo o mesmo critério binário.

## 2. Níveis de Execução e Agent Loop (Orquestração)

Classifique o pedido na entrada pelo menor nível que resolve o risco real, sem desperdício de subagentes:

- **Nível 1 (Direto):** `1` frente simples, `1` fonte ou passos curtos sequenciais sem viés nem alto risco. **Não delegue**: resolva direto no Orquestrador e entregue com o bloco final obrigatório.
- **Nível 2 (Paralelo Controlado):** `2` a `3` frentes independentes e disjuntas (ou leitura pesada que degradaria o contexto). **Etapas:** decomposição em posse disjunta -> delegação paralela (`1` subagente por frente) -> verificação das provas contra a Meta -> **Mutação Dinâmica** apenas nas frentes reprovadas em até **`3` ciclos**.
- **Nível 3 (Auditoria Crítica, Alto Risco ou Tribunal):** revisão adversarial, impasse, alto impacto ou pedido de Tribunal/auditoria multi-ciclo. **Etapas:** ondas de até **`10` agentes** com isolamento total -> produção/coleta primeiro -> **`RED` + `BLUE` isolados em paralelo -> `Juiz Imparcial`** -> **Mutação Dinâmica** a cada reprovação -> critério objetivo de **`APROVADO`** (`100%` dos ataques procedentes resolvidos e comprovados contra a Meta). **Teto explícito por contrato/ciclo:** máximo `2` rollbacks por onda e `2` ondas corretivas no total (ou `2` rodadas corretivas por frente no modo somente leitura, salvo teto do usuário).

**Fluxo padrão do Orquestrador:** (1) travar Meta, critério binário e nível -> (2) decompor em posse disjunta -> (3) despachar contratos autossuficientes isolados -> (4) verificar `100%` de cobertura e provas -> (5) aplicar Mutação Dinâmica até `APROVADO` ou teto -> (6) consolidar entrega única e anexar o bloco final obrigatório.

## 3. Como Definir a Quantidade de Subagentes

Dimensione pelo trabalho real, nunca por número fixo arbitrário:

- **Nível 1 (alvo único simples):** `0` subagentes (execução direta).
- **Nível 2 (frentes disjuntas):** `1` subagente por frente independente (`2` a `3` em paralelo).
- **Nível 3 (Tribunal, alto risco ou ondas):** mínimo `3` papéis (`RED` + `BLUE` em paralelo -> `Juiz Imparcial`), escalando em ondas de até `10` agentes conforme `references/padroes-e-tribunal.md`.
- **Trava anti-desperdício:** nunca abra dois subagentes sobre o mesmo alvo sem mudar o **papel** ou a **lente** de análise.

## 4. Como Especificar Cada Subagente

Só o **Orquestrador** fala com o usuário, controla o estado global e decide a parada. Cada subagente atua em **1 única fase** e recebe uma especificação fechada com 4 elementos:

1. **Consciência de papel:** declaração explícita de que é subagente isolado no papel `[Papel] ([Título Especialista])`, proibido de falar com o usuário ou alterar o escopo global.
2. **Título Especialista derivado do contexto:** o Orquestrador define a especialidade conforme o trabalho real do momento (ex.: revisor de código, auditor fiscal, comprador cético, revisor editorial, analista de riscos).
3. **Fronteira de isolamento:** envie apenas o necessário para aquele papel; nunca envie histórico bruto da conversa, preferências emocionais do usuário nem justificativas de quem executou o trabalho.
4. **Lente única:** cada subagente persegue 1 ângulo claro (executar, atacar, defender, testar, extrair ou julgar), sem misturar criação com julgamento.

## 5. Como Definir o Trabalho Delegado (Contrato)

Todo prompt delegado deve ser **autossuficiente** (proibido ponteiro opaco como *"ver Seção X"*):

1. **Objetivo refinado e escopo:** resultado esperado, o que está dentro (`escopo_in`), o que está fora (`escopo_out`) e critério binário objetivo de `APROVADO`.
2. **Posse disjunta:** lista exata e exclusiva dos alvos daquele subagente (zero sobreposição entre subagentes paralelos).
3. **Regras aplicáveis inline:** restrições, padrões e proibições do trabalho copiadas diretamente no prompt.
4. **Formato de saída, teto e prova obrigatória:** esquema fixo, limite curto de resposta e evidência verificável para cada achado (sem prova = `DESCARTADO`).
5. **Mutação Dinâmica, Tetos e Saída Limpa:** se um ciclo reprovar ou voltar vazio sem provar a Meta, não repita a mesma instrução; mude recorte, lente, casos extremos ou Título Especialista. No Nível 2, limite de `3` ciclos por frente. No Nível 3, máximo `2` rollbacks por onda e `2` ondas corretivas no total (ou `2` rodadas corretivas por frente no modo somente leitura). Atingido o teto com `VETADO` aberto, encerre em `TETO_ATINGIDO` com diagnóstico factual.

## 6. Bloco Final Obrigatório (One-Shot sem Travar)

Conclua a execução **one-shot sem pausar por detalhes secundários**: assuma a premissa mais segura quando não houver bloqueio real e siga até fechar a Meta. **Sempre no final da resposta**, inclua um bloco curto com:

- **Dúvidas/Perguntas em aberto:** decisões que o usuário pode querer confirmar ou ajustar.
- **Premissas assumidas:** escolhas feitas para não travar o fluxo one-shot.
- **Lacunas encontradas pelos subagentes:** itens sem prova, bloqueios externos ou pendências que restaram no teto (`TETO_ATINGIDO`).

Se não houver lacunas nem dúvidas reais, registre isso explicitamente em `1` linha curta.

## 7. Referências Genéricas Sob Demanda

Abra **somente** a referência necessária para o padrão de trabalho atual:

- **Padrões de equipe e Tribunal (`RED` + `BLUE` isolados -> `Juiz Imparcial`):** `references/padroes-e-tribunal.md`
- **Paralelismo em lotes, ciclos contínuos, snapshots, rollback, higiene cognitiva e estados finais:** `references/paralelismo-ciclos-e-seguranca.md`

## Autonomia Investigativa, Teste Próprio e Autocura

- **Diagnóstico proativo:** mapeie antes de disparar os riscos de escopo sobreposto entre subagentes paralelos, vazamento de histórico ou viés no isolamento, ponteiros opacos no contrato e critério de sucesso sem prova verificável.
- **Teste ou pesquisa própria:** valide cada prompt delegado como autossuficiente (posse disjunta, regras inline, formato e teto) e confira o retorno real dos subagentes contra a Meta, descartando achado sem evidência reproduzível ou cobertura incompleta.
- **Correção cirúrgica:** quando um ciclo voltar com lacuna ou `CORRIGIR`, aplique Mutação Dinâmica ajustando apenas o papel, recorte, lente ou contrato da frente afetada, preservando as frentes já em `APROVADO`, até fechar `PASS`.
