# GuardAI - Agente Especializado em Cibersegurança e Análise de Vulnerabilidades

## Especialização Criada
O agente foi especializado para atuar como mentor de cibersegurança defensiva, avaliando contexto antes de sugerir comandos e analisando **Impacto**, **Probabilidade** e **Severidade** das falhas encontradas.

## Ficheiros Criados e Alterados
- `skills/vulnerability-analysis/SKILL.md` e `skills/vulnerability-analysis/README.md`: roteiro e documentação da skill de análise de vulnerabilidades.
- `agent/knowledge/security-basics.md`: base de conhecimento com conceitos de vulnerabilidade, ameaça, risco, tríade CIA e boas práticas.
- `agent/persona.md`: definição da postura defensiva e análise de contexto antes da ação.
- `AGENTS.md`: registo da skill `vulnerability-analysis` na tabela oficial de habilidades.
- `agent/app.py`: correção da falha de SQL Injection (MITRE ATT&CK T1190) utilizando consultas parametrizadas (`?`).

## Execução e Melhoria Escolhida
- **Ambiente:** Executado diretamente no painel Chat (modo Agent) do VS Code no Windows, utilizando os ficheiros Markdown de instrução e conhecimento do repositório.
- **Melhoria:** Padronização da resposta de análise de risco exigindo contexto do ambiente antes de qualquer ação e classificação por impacto, probabilidade e severidade.