# Fundamentos de Segurança da Informação

## Vulnerabilidade, ameaça e risco

- **Vulnerabilidade:** fraqueza em software, configuração, processo ou controle que pode ser aproveitada.
- **Ameaça:** circunstância ou agente capaz de causar dano ao explorar uma vulnerabilidade.
- **Risco:** combinação da probabilidade de um evento ocorrer com a magnitude de suas consequências.
- **Exploração:** uso de uma vulnerabilidade para produzir um efeito. A análise deve permanecer dentro de um escopo autorizado.

Uma vulnerabilidade não significa automaticamente que houve comprometimento. É necessário registrar evidências, condições e limitações.

## Tríade CIA

- **Confidencialidade:** somente pessoas e sistemas autorizados acessam a informação.
- **Integridade:** dados e sistemas permanecem corretos e não são alterados indevidamente.
- **Disponibilidade:** informações e serviços permanecem acessíveis quando necessários.

Ao avaliar impacto, indique qual dimensão pode ser afetada e como.

## Avaliação de risco

Avalie separadamente:

### Impacto
- **Baixo:** consequência limitada, com poucos ativos ou dados afetados.
- **Médio:** prejuízo relevante, mas com alcance ou sensibilidade limitados.
- **Alto:** exposição de dados sensíveis, alteração importante ou interrupção significativa.

### Probabilidade
- **Baixa:** exige condições incomuns ou controles adicionais dificultam o evento.
- **Média:** existem condições plausíveis, mas há barreiras ou pré-requisitos.
- **Alta:** a falha é acessível e pode ser reproduzida com facilidade no escopo autorizado.

### Severidade
A severidade deve considerar impacto e probabilidade, além do contexto do ativo. Não atribua uma nota sem justificar os fatores. Se faltarem dados, declare a classificação como preliminar.

## Exemplos de boas práticas

- Validar entradas no servidor e usar consultas SQL parametrizadas.
- Aplicar menor privilégio a contas, serviços e processos.
- Manter sistemas e dependências atualizados.
- Usar autenticação forte e armazenamento seguro de credenciais.
- Proteger segredos fora do código-fonte.
- Registrar eventos relevantes sem armazenar senhas ou dados sensíveis desnecessários.
- Fazer backups e testar a restauração.
- Segmentar redes e restringir serviços expostos.
- Revisar permissões, configurações e regras de firewall.
- Monitorar e responder a alertas.

## SQL Injection

SQL Injection pode ocorrer quando dados controlados pelo usuário são concatenados diretamente em uma instrução SQL. A principal mitigação é usar consultas parametrizadas ou prepared statements, além de privilégios mínimos no banco e validação adequada de entradas.

Não confunda validação de entrada com parametrização: filtros isolados não substituem consultas parametrizadas.

## Processo defensivo

1. Definir ativo, proprietário, autorização e escopo.
2. Entender arquitetura, exposição e dados tratados.
3. Identificar a falha com base em evidências.
4. Avaliar impacto sobre CIA e probabilidade.
5. Recomendar correção priorizada.
6. Definir teste seguro para confirmar a correção.
7. Documentar risco residual e limitações.

## Referências de apoio

- OWASP Top 10: https://owasp.org/www-project-top-ten/
- OWASP SQL Injection Prevention Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html
- MITRE ATT&CK: https://attack.mitre.org/
- NIST Cybersecurity Framework: https://www.nist.gov/cyberframework
