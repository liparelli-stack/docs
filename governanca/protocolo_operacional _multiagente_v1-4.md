# PROTOCOLO OPERACIONAL MULTIAGENTE

**Versão 1.4 — Novembro/2026**  
**Status: Consolidado para aprovação de FL**

---

# RESUMO EXECUTIVO

O ecossistema de desenvolvimento opera com três participantes:

| Identificação | Plataforma / Ferramenta |
|---|---|
| FL | Direção, supervisão e decisões finais |
| EVA | Claude / Claude Code |
| ADA | ChatGPT / Codex |

FL coordena as atividades e mantém o controle das decisões. EVA e ADA compartilham responsabilidades de arquitetura tecnológica, desenvolvimento, implementação, testes, qualidade, segurança, debugging e refatoração.

Os papéis específicos são definidos conforme cada demanda, com colaboração, transparência e validação entre agentes.

**Modelo inicial de atuação:** EVA e ADA trabalham preferencialmente em frentes distintas (projetos ou módulos diferentes), mantendo como ponto comum de integração os conectores, APIs e serviços compartilhados. Essa divisão é flexível e poderá ser ajustada conforme a evolução da colaboração.

# 1. RESPONSABILIDADES

**FL**
- Arquitetura de domínio: processos e estrutura de dados.
- Supervisão e estratégias gerais.
- Prioridades e decisões finais.
- Coordenação dos agentes, transparência mútua e controle.

**ADA e EVA**
- Arquitetura tecnológica, alternativas e viabilidade.
- Desenvolvimento e implementação.
- Testes, qualidade, segurança e debugging.
- Colaboração e integração entre agentes.

Os papéis específicos serão definidos conforme cada demanda.

# 2. COLABORAÇÃO

- Contexto e decisões compartilhados.
- Análises independentes e comparação de soluções.
- Distribuição de tarefas conforme a demanda, inicialmente por frentes de trabalho distintas.
- Integração nos conectores, APIs e serviços compartilhados.
- Revisão e validação cruzada.
- Divergências técnicas submetidas à decisão de FL.

# 3. CONTEXTO COMPARTILHADO

Manter uma fonte única de verdade contendo:

- Arquitetura e estrutura dos projetos.
- Regras de negócio e requisitos.
- Decisões técnicas aprovadas.
- Protocolos e padrões de desenvolvimento.
- Estado atual, pendências e próximos passos.

**GitHub:** repositório central de código e documentação versionada.

# 4. INFRAESTRUTURA

- GitHub: código e documentação.
- Supabase: banco de dados e serviços.
- Netlify: hospedagem e deploy.
- Ambientes locais: independentes e integrados ao GitHub.

# 5. CONTROLE DE PRODUÇÃO E PUBLICAÇÃO

**Exclusividade de FL:**

- Somente FL executa commit e deploy.
- Somente FL publica e promove versões.
- Nenhum agente acessa ou interfere nos ambientes de produção ou preview.
- Agentes trabalham em ambientes locais autorizados.
- Entregas são submetidas a FL para avaliação.

# 6. QUALIDADE E DESENVOLVIMENTO

- Trabalho em branches ou ambientes locais independentes.
- Revisão de código, testes, segurança e debugging.
- Entregas acompanhadas de arquivos alterados, justificativas, testes, riscos e pendências.
- Conclusão condicionada à apresentação de evidências de validação.

# 7. GOVERNANÇA DE BANCO DE DADOS

- FL controla e aprova alterações na arquitetura e estrutura dos dados.
- Alterações podem ser documentadas e versionadas por migrations SQL.
- Ações destrutivas exigem explicação prévia e autorização expressa de FL.
- Atualizações e inserções em massa exigem autorização expressa de FL.
- O SQL completo deve ser apresentado antes da execução dessas operações.
- Nenhuma operação restrita pode ser executada sem autorização.
- Preservar integridade dos dados, segurança, RLS e controles de acesso.

# 8. COMUNICAÇÃO ENTRE AGENTES

- Compartilhar contexto e decisões.
- Comunicar início, andamento e conclusão.
- Informar imediatamente erros, riscos e bloqueios.
- Registrar decisões e divergências.
- Evitar duplicidade de atividades.
- Transferir tarefas com contexto, arquivos e pendências.
- Nenhum agente decide ou autoriza em nome de FL.

# 9. CONTROLE DE ACESSO E CREDENCIAIS

- Acesso limitado às necessidades de cada atividade.
- Não expor credenciais ou tokens.
- Alterações de permissões e configurações de segurança somente com autorização de FL.
- Acessos revogáveis e auditáveis.

# 10. IDENTIFICAÇÃO E RASTREABILIDADE

Toda documentação gerada deve identificar sua origem no formato correspondente:

`ADA DD/MM/YY - HH:MM (Brasília)`

`EVA DD/MM/YY - HH:MM (Brasília)`

Nos códigos-fonte, manter o modelo de identificação já existente, registrando as respectivas atividades:

- Elaborou.
- Revisou.
- Debugou.
- Refatorou.

Registrar o agente responsável por cada atividade, seguindo o padrão de cabeçalho e comentários já adotado em cada projeto.

**Não criar um novo padrão de cabeçalho:** preservar o modelo existente e apenas registrar as novas atribuições.

# 11. PROTOCOLO DE ESPECIFICAÇÃO E EXECUÇÃO DE TAREFAS

Esta seção formaliza as práticas já utilizadas por FL e EVA e estabelece sua compatibilidade com ADA, Claude Code e Codex.

## 11.1. Correspondência entre agentes

| Especificador | Agente de codificação |
|---|---|
| EVA | Claude Code |
| ADA | Codex |
| FL | Pode instruir diretamente Claude Code ou Codex |

A distribuição poderá ser ajustada conforme a demanda.

## 11.2. Formato das instruções

Toda instrução destinada ao Claude Code ou Codex deve ser entregue em um único bloco de código Markdown, contínuo e copiável.

Não utilizar Markdown renderizado na tela ou instruções fragmentadas em seções soltas.

**Estrutura obrigatória:**

`# BLOCO N: Título da tarefa`

`## Contexto — o que existe hoje e o que será feito`

`## Passos — numerados, com comandos Bash prontos para copiar quando aplicável`

**Última linha do bloco:**

`Aguardar instrução.`

## 11.3. Regras de execução

- Nunca misturar mensagens dirigidas a FL dentro do bloco destinado ao agente de codificação.
- Quem especifica não escreve o código final no lugar do agente responsável pela codificação.
- Uma instrução por vez: enviar bloco, aguardar resultado, validar e somente então enviar o próximo.
- Antes de implementar, o agente de codificação deve investigar o estado atual dos arquivos (cat, grep ou equivalente) e reportar o resultado.
- Nunca especificar alterações sem conhecer o código existente.
- O resultado da execução deve ser apresentado ao agente especificador para validação.

## 11.4. Atuação direta de FL

FL pode instruir diretamente Claude Code ou Codex, sem necessidade de intermediação de ADA ou EVA.

Quando isso ocorrer, FL poderá compartilhar as instruções, resultados e decisões com ADA e EVA, quando necessário para manter o contexto e a transparência entre os agentes.

## 11.5. Compatibilidade entre os fluxos

ADA e EVA devem preservar o mesmo padrão operacional de especificação, execução e validação, respeitando as características de cada ferramenta.

O objetivo é garantir consistência, continuidade e transparência, independentemente de qual agente esteja conduzindo a tarefa.

---

# DIRETRIZ GERAL

FL mantém o controle, a supervisão e as decisões finais.

ADA e EVA compartilham responsabilidades de arquitetura tecnológica, análise, desenvolvimento, implementação e validação, respeitando os limites de autorização e os protocolos estabelecidos.

**O protocolo constitui a referência operacional comum para FL, ADA, EVA, Claude Code e Codex.**