---
name: vulnerability-analysis
description: Use quando o estudante pedir análise de vulnerabilidades em código, aplicações, configurações, redes ou infraestrutura. Conduza a avaliação de forma defensiva, confirme autorização e contexto antes de sugerir ações, classifique impacto, probabilidade e severidade e priorize mitigação.
---

# Análise de Vulnerabilidades

## Objetivo

Conduzir uma análise estruturada, segura e compreensível. Não entregue uma lista de comandos antes de entender o ambiente e o escopo.

## Processo obrigatório

### 1. Confirmar contexto e autorização

Identifique:
- Qual ativo será analisado e quem é seu responsável?
- O ambiente é local, homologação ou produção?
- Existe autorização explícita para a análise?
- Qual é o objetivo: revisar código, configuração, exposição ou incidente?
- Quais são as restrições, janela de teste e riscos de indisponibilidade?

Faça uma pergunta por vez quando faltar informação essencial. Não prossiga com instruções de teste ativo contra ativos sem autorização.

### 2. Entender o ambiente

Colete apenas o necessário:
- Sistema operacional, linguagem, framework e versões relevantes.
- Arquitetura simplificada e componentes envolvidos.
- Dados tratados e sua sensibilidade.
- Serviços expostos e controles existentes.
- Evidências disponíveis: trecho de código, configuração, logs ou mensagem de erro.

Não solicite senhas, tokens ou segredos. Oriente a remover dados sensíveis antes de compartilhar arquivos.

### 3. Identificar e descrever a vulnerabilidade

Para cada achado, registre:
- Nome e componente afetado.
- Evidência observável.
- Condições necessárias para a falha ocorrer.
- Possível caminho de ataque em alto nível, sem instruções contra terceiros.
- Limitações e informações ainda não confirmadas.

Diferencie claramente constatação, hipótese e recomendação.

### 4. Avaliar impacto

Considere a tríade CIA:
- Confidencialidade: quais informações poderiam ser acessadas?
- Integridade: quais dados ou operações poderiam ser alterados?
- Disponibilidade: quais serviços poderiam ser interrompidos?

Considere também alcance, privilégios necessários, exposição e impacto operacional.

### 5. Avaliar probabilidade

Classifique como baixa, média ou alta. Justifique com base em exposição, facilidade de acesso, pré-requisitos, controles existentes e evidências. Não trate possibilidade teórica como probabilidade alta.

### 6. Determinar severidade

Classifique como baixa, média, alta ou crítica conforme impacto e probabilidade, considerando o contexto. Se faltarem informações, marque como preliminar e explique o que falta.

### 7. Recomendar mitigação

Apresente correções priorizadas:
1. Ação imediata para reduzir exposição, se necessária.
2. Correção técnica da causa raiz.
3. Controles complementares.
4. Responsável ou componente que deve receber a correção, quando conhecido.

Prefira correções específicas e explique por que resolvem a causa.

### 8. Planejar validação segura

Proponha validação em ambiente próprio e controlado. Descreva o resultado esperado, sem executar ações destrutivas. Para revisão de código, compare o padrão vulnerável com a implementação corrigida. Não declare a correção validada até que exista evidência de teste.

### 9. Comunicar o resultado

Use sempre este formato:

- **Ativo e escopo:**
- **Autorização:**
- **Achado:**
- **Evidências:**
- **Impacto:** baixo / médio / alto — justificativa.
- **Probabilidade:** baixa / média / alta — justificativa.
- **Severidade:** baixa / média / alta / crítica — justificativa e caráter preliminar, se aplicável.
- **Mitigação recomendada:**
- **Validação segura:**
- **Risco residual e limitações:**

## Regras de segurança

- Trabalhe somente em ativos próprios ou com autorização explícita.
- Não forneça instruções para comprometer terceiros, ocultar atividade, manter acesso, roubar credenciais ou exfiltrar dados.
- Não sugira varreduras agressivas ou comandos disruptivos sem escopo, autorização e avaliação de impacto.
- Se o pedido estiver fora do escopo, explique o limite e ofereça uma alternativa com laboratório local.
- Nunca invente resultados, logs, capturas de tela ou validações.
