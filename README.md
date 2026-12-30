# Marlon Vinicius Correa

## Analista de Projetos | IA aplicada à gestão de projetos industriais

[![LinkedIn](https://img.shields.io/badge/LinkedIn-marlon--correa-blue)](https://www.linkedin.com/in/marlon-correa-1956a317b/)
[![GitHub](https://img.shields.io/badge/GitHub-marlon--vinicius--correa-black)](https://github.com/marlon-vinicius-correa)
[![E-mail](https://img.shields.io/badge/E--mail-marlonviniciuscorrea%40gmail.com-red)](mailto:marlonviniciuscorrea@gmail.com)

> Transformo tarefas repetitivas e dados dispersos em processos claros, verificáveis e eficientes, com agentes de IA, automação e análise de dados aplicados a projetos industriais de alta complexidade.

---

## Sobre mim

Analista de Projetos em fabricação industrial sob encomenda, estudante de Engenharia de Produção. No dia a dia, uso inteligência artificial de forma prática e contínua: agentes com regras de negócio fixas, automações de documentos e e-mails, dashboards executivos e análises que apoiam decisões de escopo, prazo, custo e qualidade.

Meu diferencial não é "usar IA", é **estruturar o método**: definir a chave de cruzamento certa, escrever a regra de negócio, separar o que é confirmado do que é estimativa e manter revisão humana onde a decisão importa. Segurança, qualidade e compliance vêm antes da velocidade.

> **Nota de confidencialidade:** todos os casos abaixo foram anonimizados. Não há nomes de clientes, colegas ou fornecedores, nem números de pedidos, notas fiscais, valores contratuais ou dados internos. Onde não houve medição formal de ganho, isso está dito.

## Competências

| Área | O que aparece nos projetos |
|---|---|
| Gestão de projetos | Escopo, cronograma, marcos, compras, faturamento, Curva S, fluxo de caixa |
| Rastreabilidade e compliance | Cruzamento NF × PO × OM × BOM × OS, auditoria documental, controle de revisões de engenharia |
| Qualidade e segurança | Notificações de qualidade, PDCA, observações comportamentais |
| Governança de IA | Mapeamento de casos de uso, inventário de agentes, classificação da informação, LGPD |
| Melhoria contínua | Lean, Kaizen, 5S, Kanban, padronização, mais de 80 ideias de melhoria registradas |
| Dados | Excel avançado, Power BI, tratamento e limpeza de dados, indicadores acionáveis |

---

## Projetos em destaque

### 1. Agente de rastreabilidade de materiais fornecidos pelo cliente (Free Issue)
- **Problema:** em fabricação sob encomenda, centenas de componentes do cliente precisam estar ligados, sem erro, ao equipamento certo, em nota fiscal, pedido, ordem de montagem e BOM. Falhas travam auditoria e devolução fiscal.
- **Solução:** agente de IA com instruções e regras de negócio fixas. A cada ciclo cruza exportações do ERP, BOM e relatório de serialização por chave composta, classifica cada item em status de controle e detecta exceções como itens "turnkey" que são matéria-prima do cliente. Gera uma versão enxuta para a fábrica e uma base completa de auditoria.
- **Ferramentas:** Claude Projects, Skill dedicada, Python (pandas, openpyxl, regex), Excel, ERP.
- **Resultado:** controle único por equipamento, ciclos periódicos de atualização e cobranças objetivas às áreas. O modelo está sendo replicado para um segundo projeto.

### 2. Validador de Notas Fiscais (PO × OS)
- **Problema:** identificar manualmente a qual Ordem de Serviço pertence cada nota recebida, e se ela terá retorno, é lento e sujeito a erro.
- **Solução:** o agente extrai o texto de lotes de DANFEs em PDF, normaliza o número do pedido e cruza com a base oficial de pedidos × OS. Detecta duplicidade pela chave de acesso e sinaliza casos especiais como remessa para teste e triangulação, respondendo no layout que o setor Fiscal já usa.
- **Ferramentas:** Claude Projects, Python, extração de texto de PDF.
- **Resultado:** histórico incremental por lote, separação clara entre "confirmado pela base" e "validação manual" e documento de transferência de conhecimento para a equipe reproduzir o fluxo.

### 3. Auditor de mudanças de engenharia (ECN)
- **Problema:** mudanças de engenharia críticas chegam por e-mail ao longo de meses; era preciso saber quais afetam os equipamentos do projeto.
- **Solução:** o agente busca os e-mails pelo conector Microsoft 365, deduplica por número de ECN, cruza com a lista de pedidos e classifica a evidência como PDF, corpo do e-mail ou apenas índice, abrindo o anexo quando necessário.
- **Ferramentas:** Claude, conector Microsoft 365 (Outlook), Python, Excel.
- **Resultado:** lista auditada de mudanças com nível de evidência e pendências de escopo destacadas.

### 4. Plataforma de treinamento baseada em procedimentos
- **Problema:** treinamentos sobre procedimentos internos precisam gerar evidência formal para auditorias.
- **Solução:** plataforma em um único arquivo HTML, com módulos e questionários gerados a partir das instruções de trabalho oficiais, identificação do participante, retomada automática e painel de progresso. Evoluiu para um hub modular com várias academias.
- **Ferramentas:** HTML, CSS, JavaScript, IA, PowerPoint e Word para requisitos de implantação corporativa.
- **Resultado:** duas academias com dezenas de módulos e questões, mais apresentação executiva. Implantação corporativa em avaliação de TI e Governança.

### 5. Fluxo de caixa e Curva S de projetos
- **Problema:** gerentes de projeto sem visão financeira em tempo real comparando linha de base comercial e execução real.
- **Solução:** arquitetura em camadas (planilha comercial, ERP/workflow, SharePoint, Power BI) com modelo de dados de projetos, eventos, condições de pagamento, recebimentos, despesas e revisões. No piloto, montagem do fluxo mensal, eventos de faturamento e Curva S, com recálculo de mão de obra por custo-hora real.
- **Ferramentas:** Claude Projects, Python/openpyxl, Excel, SharePoint, Power BI.
- **Resultado:** pasta de trabalho completa e Curva S do piloto, com identificação do mês de pior posição de caixa.

### 6. Mapeamento de casos de uso de IA da equipe
- **Problema:** a equipe usava IA de forma dispersa, sem visão do que existia nem prioridade.
- **Solução:** coleta e estruturação dos casos de uso de cada integrante, categorização e priorização alinhadas ao modelo de gestão.
- **Ferramentas:** IA, PowerPoint, dashboard HTML interativo, relatório executivo.
- **Resultado:** mais de uma centena de casos de uso mapeados, entregues em apresentação, dashboard, relatório e workshop executivo. Governança de IA começa com inventário.

### 7. Dashboard de observações comportamentais (segurança)
- **Problema:** acompanhar o cumprimento das metas de observações comportamentais de segurança por observador e por mês.
- **Solução:** a cada exportação do sistema, os dados são comparados com a versão anterior e o dashboard é atualizado, com filtros, mapa de calor, tendência e lista de pendentes, além de imagem mensal pronta para divulgar.
- **Ferramentas:** Python (pandas), D3, HTML/CSS/JS.
- **Resultado:** indicador atualizado a cada ciclo, usado para lembretes e conversas de segurança. O indicador serve para promover cultura, não para avaliar pessoas.

### 8. Dashboard executivo de faturamento e quadros em PDF por OS
- **Problema:** visualizar faturamento do mês (previsto × faturado × pendente) por gerente de projeto e gerar quadros individuais por Ordem de Serviço.
- **Solução:** dashboard interativo com status OK/Atenção/Crítico e categorização das causas de eventos retirados; geração automatizada de PDFs por OS a partir da planilha de eventos, com sinalização de duplicidades e erros de descrição na base.
- **Ferramentas:** HTML/CSS/JavaScript, Python, pandas, ReportLab.
- **Resultado:** visão executiva em uma página e PDFs padronizados por OS mais consolidado.

### 9. Biblioteca de Skills personalizadas
- **Problema:** repetir contexto e método a cada conversa gerava respostas inconsistentes.
- **Solução:** instruções reutilizáveis (Skills) para análise de projetos, relatórios executivos, rastreabilidade, governança de IA e estruturação de ideias de melhoria, sempre na ordem diagnóstico, causa raiz, impactos, riscos, alternativas, recomendação e plano de ação.
- **Ferramentas:** Claude Skills (Markdown), engenharia de prompts.
- **Resultado:** respostas consistentes e método documentado, reutilizável pela equipe.

### 10. Mapa de ideias de melhoria contínua (Kaizen)
- **Problema:** consolidar anos de ideias registradas no programa interno de melhoria para análise e conteúdo profissional.
- **Solução:** extração automatizada do portal, leitura de cada ideia e inventário por período, classe e status, separando ganho comprovado de valor padrão do sistema.
- **Ferramentas:** automação de navegador, JavaScript, documento estruturado.
- **Resultado:** mais de 80 ideias mapeadas, com regras claras do que pode ser divulgado publicamente.

---

## Outros projetos e análises

**Agentes e automações**
- Métricas semanais de notificações de qualidade, com conferência aritmética e alerta de itens que somem sem fechamento
- Controle de relatórios diários de obra (RDO) de mão de obra terceirizada, com leitura assistida de documentos digitalizados
- Organização automática de caixa de e-mail, com regras por tema e movimentação do histórico
- Automação de navegador para download e atualização de documentos técnicos em portal de fornecedores
- Preenchimento automatizado de formulários repetitivos, com parada antes do envio e dados pessoais digitados por humano
- Extração de informações de relatórios em PDF para planilhas de conferência

**Análises**
- Lacunas entre requisição de cotação e proposta comercial, com checklist reutilizável
- Reconciliação de revisões de desenhos entre sistema do cliente e GED interno, conferindo o carimbo dos PDFs
- Consolidação de pedidos de compra e variações de escopo, com extração de PDFs e OCR
- Impacto de mudança legislativa em contratos, citando cláusula e página, sem deduzir onde não há evidência
- Compras pendentes a partir do ERP, com detecção de anomalias e premissas registradas
- Comparativo técnico-comercial de propostas de fornecedores, normalizado para a mesma base
- Avaliação crítica de plano de ação PDCA, com verificação de eficácia
- Tratamento de dados de prazos, alertas de vencidos e painel de indicadores de suprimentos

**Governança de IA e melhoria contínua**
- Inventário de agentes de IA para governança, com campos não confirmados marcados como "a estimar"
- Guia para a IA sugerir melhorias automaticamente no formato do programa interno
- Proposta de base de conhecimento corporativa curada, consumível por diferentes assistentes
- Plano de adoção de IA em projetos, priorizado por impacto, esforço e dependências

**Documentos e padronização**
- Instrução de trabalho de gestão de fretes e transportes, com fluxo, critérios e matriz RACI
- Integração bilíngue PT/EN para clientes estrangeiros, com terminologia padronizada
- Tradução técnica de requisição de cotação EN para PT-BR, preservando formatação

---

## Stack

- **IA aplicada:** Claude (Projects, Skills, conectores), Microsoft Copilot, Gemini, engenharia de prompts, agentes com regras de negócio
- **Automação:** Power Automate, Microsoft Forms, automação de navegador, extração de PDF e OCR
- **Dados:** Excel avançado, Power BI, Python (pandas, openpyxl, ReportLab), tratamento e limpeza de dados
- **Desenvolvimento:** HTML, CSS, JavaScript, D3, Markdown
- **Gestão:** ERP TOTVS RM, Fluig, SharePoint, Microsoft 365, GED, Lean/Kaizen

## Formação

- **Engenharia de Produção**, cursando o 8º período, conclusão prevista para 2027
- **Técnico em Mecânica Industrial**, SENAI
- **IA Aplicada**, curso prático de engenharia de prompts, agentes e automação de processos, realizado duas vezes em 2026
- **Inglês** básico, em curso

## Princípios de trabalho

1. Segurança, qualidade e compliance antes da velocidade.
2. Não assumir sem evidência: separar dado confirmado de estimativa.
3. Revisão humana obrigatória em decisões, envios e dados pessoais.
4. Governança primeiro: impacto em processos ou dados passa por TI e Governança.
5. Toda análise termina com uma oportunidade de melhoria estruturada.

## Contato

- E-mail: [marlonviniciuscorrea@gmail.com](mailto:marlonviniciuscorrea@gmail.com)
- LinkedIn: [linkedin.com/in/marlon-correa-1956a317b](https://www.linkedin.com/in/marlon-correa-1956a317b/)
- GitHub: [github.com/marlon-vinicius-correa](https://github.com/marlon-vinicius-correa)
