# Padrões de Equipe e Tribunal dos Trabalhadores

## Tabela de Padrões Genéricos de Delegação

Use esta tabela para escolher o desenho de equipe, a quantidade e a especificação dos subagentes conforme a natureza da tarefa, independentemente do domínio.

| Tipo de situação | Padrão de equipe | Quantidade | Especificação dos papéis | Referência complementar |
|---|---|---|---|---|
| **Múltiplos alvos independentes** (arquivos, documentos, contas, páginas, itens) | Paralelismo disjunto | `1` por alvo ou por lote (até `6` a `8` em paralelo) | Executores/Analistas com posse disjunta + Orquestrador consolida | `references/paralelismo-ciclos-e-seguranca.md` |
| **Leitura ou triagem pesada** (logs extensos, PDFs, transcrições, bases grandes) | Filtro de proteção de contexto | `1` a `4` leitores por fatia | Leitores dedicados que devolvem apenas fatos, provas e exceções com teto rígido | `references/paralelismo-ciclos-e-seguranca.md` |
| **Entrega única que precisa de segunda olhada** (texto, código, plano, contrato) | Criação + Revisor cego | `1` revisor isolado | Revisor sem histórico da criação avaliando apenas o artefato contra o briefing | `SKILL.md` (Seções 4 e 5) |
| **Decisão importante, alto risco ou impasse** | Tribunal dos Trabalhadores | `3` (`RED` + `BLUE` -> `Juiz`) ou escala maior | `RED` ataca com prova, `BLUE` defende valor (isolados) e `Juiz` decide só com evidências | `seção Tribunal abaixo` |
| **Investigação de causa-raiz ou problema ambíguo** | Hipóteses concorrentes | `2` a `4` investigadores em paralelo | Cada subagente testa 1 hipótese distinta sobre evidências reais sem ver os demais | `references/paralelismo-ciclos-e-seguranca.md` |
| **Verificação cruzada e fact-checking** | Verificação por fonte/eixo | `2` a `4` verificadores | Cada subagente valida um eixo independente (fatos, números, regras, prazos) contra fontes primárias | `references/paralelismo-ciclos-e-seguranca.md` |
| **Comparação de alternativas ou concorrentes** | Mapeamento comparativo isento | `1` por opção/concorrente | Analistas com mesma ficha de critérios (sem saber qual opção é a favorita) + síntese única | `references/paralelismo-ciclos-e-seguranca.md` |
| **Avaliação sob múltiplos pontos de vista** | Lentes ou personas paralelas | `2` a `5` especialistas | Cada subagente assume 1 lente (ex.: técnico, financeiro, jurídico, usuário iniciante, cético) | `seção Tribunal abaixo` |
| **Auditoria e correção multi-ciclo com alteração de arquivos** | Ondas ou ciclos contínuos + Tribunal | Grupo 1 (execução) -> Verificador -> Tribunal | Separação estrita entre quem mapeia, quem altera, quem testa e quem julga, com snapshots e rollback | `references/paralelismo-ciclos-e-seguranca.md` |
| **Separação produtor vs. validador** (ex.: quem cria vs. quem testa/quebra) | Par adversarial | `2` (Produtor + Validador/Atacante) | Validador cria testes ou ataques antes/depois sem ver justificativas do Produtor | `seção Tribunal abaixo` |

### Regra Rápida de Composição

- **Comece pelo menor padrão que resolve o risco:** não abra Tribunal completo quando `1` revisor cego resolve; não abra `6` subagentes quando `2` lotes bem fatiados entregam o mesmo resultado com menos ruído.
- **Combine padrões só quando o trabalho exigir:** ex.: *Leitura pesada em lotes* -> *Consolidação* -> *Tribunal sobre a decisão final*.
- **O contexto do trabalho vem do pedido e das outras skills:** se a tarefa envolver um domínio específico (código, design, jurídico, copy, finanças), combine as regras daquele domínio com o padrão escolhido acima.

## Tribunal dos Trabalhadores (RED, BLUE e Juízes Imparciais)

Padrão predefinido para revisão adversarial rigorosa, decisões de alto risco, auditorias exigentes ou quando o usuário pedir Tribunal. Funciona em qualquer domínio.

### 1. Papéis e Isolamento Cego

**RED** e **BLUE** operam em **isolamento estrito**: nenhum lê o dossiê do outro antes do julgamento e nenhum recebe justificativas, contexto emocional ou histórico de quem executou o trabalho.

- **BLUE (Advogado de Defesa):** prova com evidências o que está sólido, coerente, funcional e deve ser preservado para atingir a Meta.
- **RED (Advogado de Ataque):** caça e prova com evidência objetiva o que está falho, frágil, arriscado, contraditório ou incompleto.
- **Juízes Imparciais (pós-execução):** recebem exclusivamente o material bruto (artefato, diff fatiado, dados, prints ou logs) e os dossiês isolados de RED e BLUE. Descartam qualquer achado sem prova (`DESCARTADO`), conferem o material bruto em caso de provas conflitantes entre RED e BLUE, iniciam em `VETADO` (`CORRIGIR`) e só aprovam como `APROVADO` (`PASS`) quando 100% dos ataques procedentes estiverem resolvidos e comprovados contra a Meta (com `>= 2` Juízes, qualquer veto procedente com prova mantém `VETADO` até correção).

### 2. Segundo Chapéu (Título Especialista Dinâmico)

Atribua a cada papel um **Título Especialista** derivado do contexto real do trabalho (ex.: *Revisor Senior*, *Auditor Fiscal*, *Comprador Cético*, *Diretor de Arte*, *Engenheiro de Confiabilidade*, *Parecerista Jurídico*). Em ciclos consecutivos, rotacione o título para mudar o ângulo de inspeção.

### 3. Ordem de Despacho e Escala

- **Ordem obrigatória (Grupo 1 -> Tribunal):** primeiro o trabalho é produzido, executado ou coletado; só depois o Tribunal julga o material bruto.
- **Escala adaptativa:**
  - *Padrão enxuto:* `1 RED` + `1 BLUE` em paralelo -> `1 Juiz Imparcial`.
  - *Alta criticidade / múltiplas lentes:* `N RED` + `N BLUE` (cada par com uma lente ou partição distinta) -> `1` ou mais `Juízes`.
  - *Ambiente sem paralelismo suficiente:* execute em turnos sequenciais mantendo o isolamento total entre RED e BLUE.
- **Segunda opinião cross-model ("add, don't overrule"):** quando um segundo modelo reforçar a revisão, ele soma novos achados comprovados sem poder de veto sobre falhas já provadas; a decisão final cabe aos critérios binários e aos Juízes.
- **Fallback sem subagentes:** execute passes internos sequenciais isolados (`BLUE -> RED -> Juiz`) mantendo o mesmo rigor binário.
