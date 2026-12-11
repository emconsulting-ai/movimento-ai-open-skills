# Movimento.ai Open Skills

Skills de IA, kits e templates que a [Movimento.ai](https://www.movimento.ai) usa em projetos reais de backoffice, publicados de forma aberta e **anonimizada** (sem dados, nomes ou valores de clientes). A maioria é uma **Agent Skill** (formato `SKILL.md`) pronta para o Claude e outros agentes compatíveis.

*English:* AI skills, kits and templates from Movimento.ai's real-world back-office projects, open-sourced and anonymized.

## Auditoria e conformidade

| Projeto | O que faz |
|---|---|
| [web-app-audit-skill](https://github.com/emconsulting-ai/web-app-audit-skill) | Auditoria não invasiva de aplicações web: segurança, LGPD, acessibilidade e performance |
| [android-apk-audit-skill](https://github.com/emconsulting-ai/android-apk-audit-skill) | Auditoria de APKs Android entregues por fornecedores |
| [secrets-leak-response-skill](https://github.com/emconsulting-ai/secrets-leak-response-skill) | Resposta a vazamento de segredos (.env, chaves, tokens) |
| [payroll-audit-clt-skill](https://github.com/emconsulting-ai/payroll-audit-clt-skill) | Auditoria mensal de folha de pagamento (CLT/CCT) |
| [ledes-1998b-billing-skill](https://github.com/emconsulting-ai/ledes-1998b-billing-skill) | Gera e valida LEDES 1998B por cliente (e-billing jurídico) |

## Estratégia e governança de IA

| Projeto | O que faz |
|---|---|
| [ai-use-case-prioritization-skill](https://github.com/emconsulting-ai/ai-use-case-prioritization-skill) | Priorização de casos de uso de IA e roadmap em 3 ondas |
| [municipal-ai-governance-kit-skill](https://github.com/emconsulting-ai/municipal-ai-governance-kit-skill) | Governança de IA para prefeituras: etapas, CoE e modelos |
| [ai-agent-policy-review-skill](https://github.com/emconsulting-ai/ai-agent-policy-review-skill) | Revisão de políticas internas de IA e agentes contra a ISO/IEC 42001 |
| [school-ai-maturity-assessment-skill](https://github.com/emconsulting-ai/school-ai-maturity-assessment-skill) | Assessment de maturidade em IA para escolas |
| [hr-ai-training-discovery-interview-skill](https://github.com/emconsulting-ai/hr-ai-training-discovery-interview-skill) | Roteiro de entrevista com RH sobre capacitação e uso seguro de IA |

## Dados, relatórios e documentos

| Projeto | O que faz |
|---|---|
| [data-insights-report-skill](https://github.com/emconsulting-ai/data-insights-report-skill) | Relatório de insights em .docx a partir de planilhas |
| [executive-data-deck-skill](https://github.com/emconsulting-ai/executive-data-deck-skill) | Apresentação executiva .pptx de dados |
| [elearning-survey-analysis-skill](https://github.com/emconsulting-ai/elearning-survey-analysis-skill) | Análise de NPS e comentários de cursos EaD |
| [proposal-generator-docx-skill](https://github.com/emconsulting-ai/proposal-generator-docx-skill) | Propostas comerciais .docx a partir de JSON |
| [meeting-minutes-from-video-skill](https://github.com/emconsulting-ai/meeting-minutes-from-video-skill) | Ata de reunião a partir de vídeo ou transcrição |
| [weekly-status-report-skill](https://github.com/emconsulting-ai/weekly-status-report-skill) | Status report semanal em 3 colunas (.pptx) |

## Setores

| Projeto | O que faz |
|---|---|
| [fhir-health-data-skill](https://github.com/emconsulting-ai/fhir-health-data-skill) | Projetos de dados de saúde com HL7 FHIR e RNDS |
| [solar-pv-proposal-skill](https://github.com/emconsulting-ai/solar-pv-proposal-skill) | Proposta de usina solar própria vs energia por assinatura |
| [substation-maintenance-plan-skill](https://github.com/emconsulting-ai/substation-maintenance-plan-skill) | Checklists e procedimentos de manutenção de subestações e UFVs |
| [substation-maintenance-plan-skill / om-skills](https://github.com/emconsulting-ai/substation-maintenance-plan-skill/tree/main/om-skills) | 31 skills de O&M: fichas, planos por equipamento e plano mestre (conteúdo ilustrativo) |

## Conteúdo e treinamento

| Projeto | O que faz |
|---|---|
| [ai-content-carousel-skill](https://github.com/emconsulting-ai/ai-content-carousel-skill) | Carrosséis de conteúdo sobre IA |
| [social-thumbnail-skill](https://github.com/emconsulting-ai/social-thumbnail-skill) | Thumbnails com foto e frase para redes sociais |
| [training-deck-trilha-skill](https://github.com/emconsulting-ai/training-deck-trilha-skill) | Decks de aulas e treinamentos no estilo "Trilha" |
| [fde-training-curriculum](https://github.com/emconsulting-ai/fde-training-curriculum) | Currículo de formação de Forward Deployed Engineers |
| [ai-literacy-glossary-skill](https://github.com/emconsulting-ai/ai-literacy-glossary-skill) | Glossários de literacia em IA para não técnicos |

## Como usar uma skill

1. Baixe o repositório como `.zip` (ou `git clone`).
2. No Claude, adicione a pasta como skill, ou copie para `~/.claude/skills/` no Claude Code.
3. Peça a tarefa em linguagem natural.

## Contribuições

Issues e pull requests são bem-vindos em cada repositório. Novos projetos são publicados aqui regularmente.

## Sobre a Movimento.ai

Consultoria de estratégia e implementação de IA: assessment, governança, agentes, skills e treinamento. [www.movimento.ai](https://www.movimento.ai) · [Agende uma conversa](https://calendly.com/eniomoraes/30min)

## Licença

[MIT](LICENSE) © 2026 Movimento.ai
