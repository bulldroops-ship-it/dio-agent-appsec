# DIO Agent — Especialização em Análise de Vulnerabilidades

Projeto educacional baseado no [DIO Agent](https://github.com/digitalinnovationone/dio-agent), com uma especialização defensiva para análise de vulnerabilidades em aplicações e infraestrutura.

## Objetivo

A especialização `vulnerability-analysis` orienta o agente a entender o contexto antes de recomendar ações, identificar vulnerabilidades, avaliar impacto e probabilidade, classificar severidade e propor correções verificáveis.

A melhoria escolhida foi padronizar as análises em uma matriz de risco e incluir uma etapa obrigatória de autorização e contexto antes de sugerir comandos.

## Arquivos criados e alterados

| Arquivo | Alteração |
|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Nova skill com fluxo de análise defensiva |
| `skills/vulnerability-analysis/README.md` | Explicação da skill para pessoas |
| `agent/knowledge/security-basics.md` | Novo conteúdo de fundamentos de segurança |
| `agent/persona.md` | Inclusão do modo de atuação em segurança |
| `AGENTS.md` | Registro da skill e do novo arquivo de conhecimento |
| `skills/README.md` | Inclusão da skill no catálogo |

## Como funciona

A skill segue este fluxo:

1. Entender o ativo, o ambiente, o objetivo e a autorização.
2. Identificar ativos, dados e possíveis ameaças.
3. Descrever a vulnerabilidade e as condições necessárias para explorá-la.
4. Avaliar impacto e probabilidade, justificando a severidade.
5. Recomendar correções priorizadas.
6. Definir como validar a correção sem afetar sistemas reais.
7. Registrar limitações e incertezas.

O agente não deve presumir que um servidor é próprio nem recomendar comandos invasivos antes de confirmar autorização e escopo.

## Como usar com um harness

Este projeto contém os arquivos de especialização. Para executar o agente em um harness compatível:

1. Tenha o repositório-base DIO Agent e um harness compatível instalados conforme a documentação oficial.
2. Aplique os arquivos deste projeto sobre a cópia do DIO Agent, preservando os demais arquivos originais.
3. Abra a pasta raiz que contém `AGENTS.md` no harness.
4. Inicie uma conversa e apresente um cenário autorizado de laboratório.

O Hermes é o harness utilizado nas aulas do desafio. Consulte a documentação oficial do Hermes para instalação e inicialização; os comandos podem variar conforme a versão.

## Exemplo de cenário para avaliação

> Tenho uma aplicação web de laboratório com um formulário de login que consulta um banco SQL. Quero revisar o código e entender se há risco de SQL Injection. O ambiente é local e está sob minha autorização.

A resposta esperada da skill é solicitar o trecho de código e informações relevantes, analisar a montagem da consulta, explicar o risco e propor uma consulta parametrizada. A análise deve distinguir evidência observada de hipótese.

## Formato padronizado de análise

- **Ativo e escopo**
- **Autorização e limitações**
- **Vulnerabilidade**
- **Evidências**
- **Impacto**
- **Probabilidade**
- **Severidade**
- **Mitigação**
- **Validação**
- **Risco residual**

## Evidências e validação

Este pacote documenta a especialização e fornece os arquivos de configuração. A execução do Hermes, a análise interativa do `app.py` e a revarredura após correção não foram realizadas neste ambiente. Portanto, não são apresentados resultados de execução como se fossem reais.

Para completar a validação prática, use um laboratório próprio e registre capturas de tela autênticas da análise inicial, da revisão após a correção e das perguntas de contexto. Não use sistemas de terceiros sem autorização.

## Estrutura

```text
dio-agent-appsec/
├── AGENTS.md
├── README.md
├── agent/
│   ├── persona.md
│   └── knowledge/
│       └── security-basics.md
└── skills/
    ├── README.md
    └── vulnerability-analysis/
        ├── README.md
        └── SKILL.md
```

## Referência

- Repositório-base: https://github.com/digitalinnovationone/dio-agent
