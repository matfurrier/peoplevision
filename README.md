# PeopleVision - Dashboard de RH & Inteligência de Negócios

Plataforma de Business Intelligence desenvolvida em Next.js, combinando indicadores de RH, análise comportamental com IA e comparativo comercial. Dados originados do VetorH (SQL Server) via ETL para PostgreSQL.

---

## Módulos da Plataforma

### Dashboard de RH

Indicadores operacionais de folha de pagamento e gestão de pessoas, com filtro de período avançado em todas as páginas.

| Página | Rota | Descrição |
|--------|------|-----------|
| Resumo | `/` | KPIs principais: headcount, FOPAG, turnover, absenteísmo |
| Turnover | `/turnover` | Histórico de admissões e demissões com tendência mensal |
| Absenteísmo | `/absenteismo` | Faltas, atrasos e atestados por colaborador |
| Horas Extras | `/horas-extras` | Análise de horas extras por centro de custo |
| Cargos | `/cargos` | Distribuição de folha por cargo |
| Composição | `/composicao` | Composição salarial: proventos vs descontos |
| Demográfico | `/demografico` | Escolaridade, gênero, estado civil, faixa etária |
| Tempo de Casa | `/tempo-casa` | Distribuição por tempo de empresa |
| Detalhamento | `/detalhamento` | Base de dados completa com filtros avançados |

### Comparação Comercial

Indicador de eficiência entre custo de folha de pagamento e margem bruta comercial, comparado por colaborador (supervisor) e regional, com status de saúde e alternância de visão por abas.

| Página | Rota | Descrição |
|--------|------|-----------|
| Comparativo | `/comparacao-comercial` | KPIs de faturamento, custo de folha, resultado e % Folha/Margem Bruta; ranking por colaborador/regional com status Saudável/Atenção/Crítico, busca e paginação |

### Mindsight — RH Estratégico com IA

Módulo de gestão estratégica de pessoas orientado por dados e inteligência artificial. Composto por cinco submódulos:

#### Recrutamento Preditivo (`/mindsight/recrutamento`)

- Gestão de vagas com status, urgência e funil de candidatos
- Pipeline Kanban visual por etapa (triagem → contratado)
- Score preditivo de candidatos (0–100) com alinhamento cultural
- Upload de currículo em PDF ou Word (DOCX) com análise de aderência via IA (OpenAI GPT-4o-mini)
- Geração automática de relatório de fit para cada candidato
- KPIs: vagas abertas, candidatos em processo, taxa de conversão, tempo médio de contratação

#### Avaliação Comportamental (`/mindsight/avaliacao`)

- Geração de links públicos únicos por token para aplicação do teste DISC
- Teste DISC de 28 perguntas aplicado via link público (`/assessment/[token]`)
- Perfil comportamental com 4 dimensões: Executor (D), Comunicador (I), Planejador (S), Analista (C)
- Análise de perfil dominante com subcaracterísticas e indicadores situacionais
- Relatório Profiler com: área de talentos, competências, fatores positivos/negativos, estilo de tomada de decisão e relacionamento
- **Exportação do relatório comportamental para PDF** com layout profissional
- Scorecard de competências com comparativo ideal vs real

#### Performance e Recompensa (`/mindsight/performance`)

- Acompanhamento de OKRs individuais e de equipe com progresso visual
- Avaliações de desempenho com nota e potencial por colaborador
- Matriz Nine-Box (desempenho × potencial) para mapeamento de talentos
- KPIs: nota média de desempenho, colaboradores acima da meta, OKRs no prazo

#### Pesquisa de Engajamento (`/mindsight/engajamento`)

- Histórico de eNPS por período com tendência
- Score por dimensão de engajamento com benchmark de mercado
- Mapeamento de fatores de risco com tendência (subindo / estável / descendo)
- KPIs: eNPS, taxa de participação, satisfação geral

#### Ciclo de Vida do Colaborador (`/mindsight/ciclo-vida`)

- Visão individual do colaborador com status: onboarding, ativo, férias, afastado, offboarding, desligado
- Timeline de movimentações: admissão, promoção, transferência, treinamento, feedback, desligamento
- Distribuição por etapa do ciclo com indicadores de documentos pendentes
- KPIs: colaboradores em onboarding, no prazo de experiência, absenteísmo do período

---

## Funcionalidades Transversais

- **Filtro de Período Avançado** — Seleção por intervalo (mês/ano) com atalhos rápidos, aplicado globalmente em todas as páginas do dashboard de RH
- **Integração com IA (OpenAI GPT-4o-mini)** — Análise de currículos, geração de relatórios comportamentais e scoring preditivo
- **Links Públicos Tokenizados** — Testes DISC acessíveis sem autenticação via `/assessment/[token]`
- **Exportação para PDF** — Relatórios comportamentais gerados client-side com layout profissional
- **Fallback para dados mock** — Todos os módulos Mindsight funcionam com dados simulados quando o BD está indisponível
- **Formatação de moeda/números** — Tratamento consistente entre servidor e cliente para evitar hydration mismatch

---


## 🚀 Tecnologias

| Camada | Tecnologia |
|--------|-----------|
| Frontend | Next.js 15, React 19, TypeScript |
| UI | ShadCN UI, Tailwind CSS |
| Gráficos | Recharts |
| IA | OpenAI GPT-4o-mini (análise de currículos e perfis) |
| Banco (destino) | PostgreSQL |
| Banco (origem) | SQL Server (VetorH) |
| ETL | Python (pyodbc, psycopg2, pandas) |

---

