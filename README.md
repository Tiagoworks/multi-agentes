# Delegar e Orquestrar Subagentes

Skill Agent agnóstica de domínio para ensinar o agente principal (Orquestrador) a **decidir quando ativar subagentes**, **definir a quantidade certa**, **especificar cada papel com isolamento** e **delegar trabalho com contrato claro** até fechar uma Meta verificável (`APROVADO`/`VETADO`).

Esta skill passou por **compactação e otimização de instruções com carregamento progressivo sob demanda**, mantendo o protocolo de delegação e Tribunal enxuto **sem encher a janela de contexto**.

## Estrutura

- `SKILL.md`: núcleo de ensinamento agêntico (sem contexto específico de domínio) com consentimento, 3 níveis de execução (Agent Loop), regra de quantidade, especificação de papéis, contrato de trabalho, tetos e saída limpa (`TETO_ATINGIDO`).
- `references/padroes-e-tribunal.md`: tabela rápida de padrões genéricos por tipo de situação e protocolo do Tribunal dos Trabalhadores (`RED` + `BLUE` isolados -> `Juiz Imparcial`).
- `references/paralelismo-ciclos-e-seguranca.md`: posse disjunta, proteção de janela de contexto, lotes, ciclos contínuos, snapshots/rollback, higiene cognitiva, Mutação Dinâmica e os 4 estados finais.

## Licença

MIT (ver `LICENSE`).
