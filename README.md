# Kelvin Oliveira

[English](README.en.md)

Construo software com agentes. Eu escrevo a especificação, defino os limites de cada tarefa e reviso o resultado. Os agentes escrevem o código, rodam os testes e produzem a evidência. Eu opero o que sai desse loop.

Sou desenvolvedor júnior de IA e automação em Ananindeua, PA. Estudo Ciência da Computação no IFPA e Análise e Desenvolvimento de Sistemas na Uniasselvi, no período noturno. Trabalho com agentes de IA, RAG, MCP, automação com n8n, backend Java com Spring Boot e dados com Python. Busco vaga remota em empresa brasileira.

Portfólio: https://kelvinoliveiracode.github.io/portfolio/ · Projetos: https://kelvinoliveiracode.github.io/portfolio/projetos/ · Certificados: https://kelvinoliveiracode.github.io/portfolio/certificados/ · LinkedIn: https://www.linkedin.com/in/kelvin-oliveira-code/

## Números

| | |
|---|---|
| Repositórios públicos | 118 |
| Testes no OPIN BOT | 138 rápidos, 142 na suíte completa |
| Testes no SelfEvoPI | 1.303 (1.296 passam, 7 pulados) |
| Formação DIO em 2026 | 310 horas em 7 bootcamps corporativos |
| Cloud4All | 145 serviços de 16 provedores catalogados |
| Detecção de fraude | 284 mil transações, ROC AUC 0,94 |
| Trabalho acadêmico | Resumo expandido aprovado no XV CONNEPI 2026 |
| Oficina ministrada | SIEPEX 2026, IFPA Ananindeua |
| Inglês | B2, intermediário-avançado |

Todo número desta página vem de comando executado, certificado verificável ou fonte primária. Os links de verificação estão nas tabelas abaixo.

## Como trabalho

- Desenho o problema, as restrições e o critério de pronto antes de pedir código.
- Orquestro agentes com papéis, permissões e limites de contexto explícitos.
- Verifico com testes, evals determinísticos e checagem contra a fonte. Se o gate fica vermelho, o delta é desfeito.
- Publico e mantenho. Site no ar, repositório atualizado e número conferido valem mais que promessa.

## Obras

### OPIN BOT

Meu projeto principal hoje: assistente pessoal local, daemon Node com interface web própria rodando na minha máquina, usando o Pi Coding Agent como motor de raciocínio. Zero dependências npm, interface sem build, escuta só em 127.0.0.1. O agente de código continua no terminal; o OPIN BOT é a camada em volta.

- Conversa principal e conversas paralelas, cada uma com sessão e histórico próprios, status e especialista ativo.
- Memória em Markdown na minha máquina, revisada pelo modelo de fundo e editável à mão, com busca, histórico de versões e restauração.
- Aprovações com regras permanentes e auditoria: ação externa proposta pelo bot só acontece com decisão registrada.
- Metas em background com formato fechado e validação, pesquisa de fundo somente leitura, rotinas, especialistas, notícias diárias, tarefas e ideias.
- Teto diário de custo, fallback de modelos e acesso remoto por túnel com token, nunca por porta aberta.
- 138 testes rápidos em `node --test`, sem rede e sem provider; 142 na suíte completa, com os testes reais do Pi.

Código: https://github.com/KelvinOliveiraCode/opin-bot · Caso de estudo: https://kelvinoliveiracode.github.io/portfolio/projetos/opin-bot/

### SelfEvoPI

Harness de agente de código na versão 2.0.0, Windows nativo, zero dependências npm. A CLI é a única superfície e o motor é um processo externo falado por RPC. Ele executa o próprio ciclo: detecta uma lacuna, escreve o artefato, verifica, aplica o gate e promove ou desfaz.

- 1.303 testes no `npm test`: 1.296 passam e 7 são pulados. `npm run verify` fecha 33/33 URLs.
- O loop percorre detect, specify, generate, verify, gate e promote. Cada etapa é testável.
- Contexto tratado como orçamento: +499 tokens sobre o teto de 1.500. Cold start médio de ~82 ms em 7 execuções.
- Equipes persistentes com quadro e passo determinístico, barramento de eventos com cursor salvo e memória com redação de segredo.
- Auditoria de refutação com juiz externo na CLI, ledger de segurança para decisões block e warn, gate estático de 13 regras.
- 48 modelos com capacidades conferidas, nove papéis de modelo e cooldown para modelos que falham.

Site: https://kelvinoliveiracode.github.io/SelfEvoPI-site/ · Código: https://github.com/KelvinOliveiraCode/SelfEvoPI

### Cloud4All Brasil

Atlas aberto da nuvem: catálogo de 145 serviços de 16 provedores (AWS, Azure, Google Cloud, Oracle, IBM, Alibaba, Cloudflare, Vercel, Netlify, Render, DigitalOcean, Supabase, Firebase, MongoDB Atlas, Fly.io e Google), com preços, gratuidade, complexidade, glossário, módulos de aprendizagem e recomendador. Site estático em HTML, CSS e JavaScript puro, sem build, com tema claro e escuro.

O trabalho virou resumo expandido aprovado no XV CONNEPI 2026, em Fortaleza, com apresentação no congresso.

Site: https://kelvinoliveiracode.github.io/cloud4all/ · Código: https://github.com/KelvinOliveiraCode/cloud4all

### Detecção de fraude em cartão

Pipeline de machine learning sobre 284 mil transações, com 0,17% de fraude na base. O desbalanceamento foi tratado e três modelos foram comparados por critério declarado. O modelo final chegou a ROC AUC 0,94.

Código: https://github.com/KelvinOliveiraCode/deteccao-de-fraudes

### Kodaros

Empresa que fundei com meu sócio Daniel. Vendemos agentes de IA, bots de WhatsApp, sites e landing pages, sistemas sob medida e automações. A plataforma de produtos digitais reúne oito e-books e seis páginas de serviço; o diagnóstico de três perguntas devolve um PDF. As ferramentas rodam 100% no navegador: 53 calculadoras e geradores, PWA offline-first e 19 asserts no smoke test com jsdom em CI. O mostruário tem 50 demos por nicho.

Site: https://kodaroslanding.vercel.app/ · Mostruário: https://kodarosmostruario.vercel.app/ · Ferramentas: https://kelvinoliveiracode.github.io/kodaros-ferramentas/

### Garimpo

Curadoria de ofertas com 131 itens no catálogo, publicada e mantida em 2026. Encerrei o projeto em dezembro de 2026 para focar em vagas e nos demais produtos.

## Apresentações e oficinas

| Evento | Trabalho | Quando |
|---|---|---|
| XV CONNEPI, Fortaleza/CE | Resumo expandido "Cloud4All Brasil", aprovado e apresentado (submissão nº 1644648) | 09–11/12/2026 |
| VIII SIEPEX, IFPA Ananindeua | Oficina "Harness, Automações e Orquestração: Desenvolvimento e Utilização de Agentes de IA na Criação de Tecnologias Emergentes", ministrante único, 2h | 26/11/2026 |

## Certificações

310 horas em sete bootcamps corporativos da DIO em 2026, cada um com projeto final publicado e certificado verificável:

| Bootcamp | Carga | Concluído em | Verificação |
|---|---|---|---|
| AWS · Cibersegurança | 46h | 12/12/2026 | [dio.me/certificate/7HXBUUV0](https://www.dio.me/certificate/7HXBUUV0) |
| Santander · Dados com Python e IA | 50h | 08/11/2026 | [dio.me/certificate/BLMI3G3P](https://www.dio.me/certificate/BLMI3G3P) |
| CI&T · Java AI Copilot | 53h | 11/09/2026 | [dio.me/certificate/MF1MLIW4](https://www.dio.me/certificate/MF1MLIW4) |
| Itaú · Java com Inteligência Artificial | 45h | 07/09/2026 | [dio.me/certificate/BSZ0F9C2](https://www.dio.me/certificate/BSZ0F9C2) |
| Santander · Excel com IA e Claude | 29h | 23/08/2026 | [dio.me/certificate/GVYJJU4L](https://www.dio.me/certificate/GVYJJU4L) |
| Riachuelo · Criando Produtos com IA | 35h | 20/07/2026 | [dio.me/certificate/LFLKAR7D](https://www.dio.me/certificate/LFLKAR7D) |
| Bradesco · GenAI, Dados & Cyber | 52h | 18/07/2026 | [dio.me/certificate/KMAJ7SSK](https://www.dio.me/certificate/KMAJ7SSK) |

Participação em eventos acadêmicos: XV CONNEPI 2026 (24h) e VIII SIEPEX 2026 (40h), certificados emitidos pela Even3.

## Onde atuo

- **Agentes e automação:** harnesses, orquestração multiagente, RAG, MCP, evals, n8n e Claude Code, com validação anti-alucinação.
- **Backend:** APIs REST com Java 21, Spring Boot 3 e Spring AI, padrões de projeto com propósito, testes e CI.
- **Dados e IA:** pipelines em Python, machine learning com scikit-learn e XGBoost, dashboards e análise.
- **Web e produto:** React e TypeScript, sites estáticos em HTML, CSS e JavaScript puro, PWAs offline-first, publicação e manutenção.
- **Cibersegurança:** pentest com relatório por CWE, detecção com alertas MITRE ATT&CK, SIEM com 7 regras, honeypot e conformidade LGPD.
- **Redes e infraestrutura:** topologia LAN, Modbus TCP do zero, survey de Wi-Fi, VPC em três camadas e infraestrutura como código.
- **TI e suporte:** service desk com SLA, automação de estações, backup com verificação por hash e onboarding.

```text
KELVIN OLIVEIRA
+-- agentes     OPIN BOT, SelfEvoPI, orquestração, evals
+-- dados       detecção de fraude, churn, KB-search
+-- cyber       pentest 11 CWE, SIEM 7 regras
+-- infra       VPC 3 camadas, Modbus do zero
+-- backend     Kodapay 6 GoF, Java 21, Spring Boot 3
+-- web         Kodaros, Cloud4All, Garimpo 131 ofertas
+-- ti          service desk, backup com hash, onboarding
```

## Laboratório

<details>
<summary>Índice de projetos por área</summary>

- Agentes e IA: OPIN BOT, SelfEvoPI, BIA, agente de suporte bancário RAG, gerador de currículos ATS
- Dados: detecção de fraude, análise de churn, previsão de inadimplência com XGBoost, previsão de demanda, KB-search, MLOps de drift
- Backend: Kodapay, KodaBudget, portal com OAuth2 e RBAC, JavaForge, marketplace de serviços
- Web: Kodaros, Cloud4All, Garimpo, portfólio, Olaria, SlideStage, FinVibe AI
- Cibersegurança: pentest lab, SIEM, honeypot, scanner OWASP Top 10, auditoria de headers, detector de deepfake, forense de memória
- Infraestrutura: VPC em três camadas, Modbus TCP, WiFi survey, pipeline IoT de energia, FinOps, Terraform
- TI: service desk, inventário de ativos, backup GFS criptografado, onboarding de workstation

</details>

## Formação

- Ciência da Computação, IFPA Campus Ananindeua, jan/2026–dez/2029, período noturno.
- Análise e Desenvolvimento de Sistemas, Uniasselvi, jan/2026–jul/2028, período noturno.
- Inglês B2, intermediário-avançado. Leio, escrevo e participo de entrevista em inglês.

## Contato

- Portfólio: https://kelvinoliveiracode.github.io/portfolio/
- LinkedIn: https://www.linkedin.com/in/kelvin-oliveira-code/
- Email: kelvinrebelosw@gmail.com
- WhatsApp: +55 91 98613-4599
- Ananindeua, PA, Brasil. Trabalho remoto.
