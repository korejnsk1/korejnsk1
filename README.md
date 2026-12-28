# Guilherme Oliveira

**Desenvolvedor de Software Júnior com foco em DevOps e SRE** · Manaus, AM

Desenvolvo sistemas em Go e Node.js e também cuido deles em produção: containers, deploy, monitoramento, backup e resolução de falhas. Hoje faço isso na SEJUSC, secretaria do Governo do Amazonas.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logoColor=white)](https://linkedin.com/in/oliveiraguilherme03)

## Em destaque: HUB GTI

[![HUB GTI](https://raw.githubusercontent.com/korejnsk1/hub-gti-portfolio/main/docs/screenshots/painel.png)](https://github.com/korejnsk1/hub-gti-portfolio)

**[HUB GTI](https://github.com/korejnsk1/hub-gti-portfolio)** é a central de suporte de TI que projetei e construí do zero para a SEJUSC. Está em produção desde junho de 2026 e, no primeiro mês, atendeu 230 usuários ativos e mais de 430 chamados.

- **Chamados** em quadro kanban por núcleo, com aprovações do chefe do setor, pausas com motivo e conversa com o solicitante
- **SLA em horas úteis**, contado só no expediente e fora dos feriados, com avisos antes de vencer e relatório de cumprimento
- **Ordens de serviço**, inventário com tombo e termo eletrônico de entrega de equipamento
- **Mapa da rede** integrado ao Zabbix (porta do switch de cada PC, alertas com MITRE ATT&CK) e gerenciamento do Active Directory por LDAPS
- **Módulos para outros setores**, montados sem código: catálogo, formulário condicional e fluxo de status
- **Bot do Discord**, Web Push e notificações em tempo real com Socket.io

`React` `Node.js` `Prisma` `MySQL` `Socket.io` `Docker` · 320+ commits · 66 tabelas · 47 suítes de teste

O repositório público é a versão de portfólio, sem os dados da secretaria, e já vem com dados de demonstração para rodar localmente.

## O que faço em produção

| Área | Na prática |
|---|---|
| **Deploy** | Aplicações em Docker em servidores Linux, com deploy contínuo por GitHub Actions e Coolify |
| **Monitoramento** | Zabbix e Grafana para acompanhar a rede e as estações de trabalho |
| **Automação** | Instalação do agente do Zabbix em computadores Windows com PowerShell e GPO |
| **Backup** | Rotina diária dos bancos MySQL com Bash e systemd |
| **Backend** | APIs REST em Go e Node.js, com JWT, controle de acesso por papéis e criptografia de campos |

## Sistemas no trabalho

- **[HUB GTI](https://github.com/korejnsk1/hub-gti-portfolio)**: o projeto em destaque acima.
- **[SEJUSC RH](https://github.com/korejnsk1/sejusc-rh-portfolio)**: gestão de pessoas da secretaria, com servidores, estagiários, folha de frequência em PDF e documentos gerados a partir de modelos do Word. Sou responsável pelo backend em Go: dados pessoais criptografados campo a campo (AES-256-GCM), busca por CPF sem expor o CPF (blind index), bloqueio de conta, auditoria e testes de integração no CI. O frontend em React é do [Ricardo Costa](https://github.com/astreuw).<br>`Go` `React` `MySQL` `Docker`

  <a href="https://github.com/korejnsk1/sejusc-rh-portfolio"><img src="https://raw.githubusercontent.com/korejnsk1/sejusc-rh-portfolio/main/docs/screenshots/funcionarios.png" alt="SEJUSC RH" width="600"></a>

## Projetos abertos

- **[TaskMaster](https://github.com/korejnsk1/TaskMaster)**: aplicativo desktop de tarefas, com Kanban, calendário e dados locais.<br>`Go` `Wails` `React` `TypeScript` `SQLite`
- **[Code Explainer](https://github.com/korejnsk1/Code-Explainer)**: aplicação web que explica trechos de código com a API do Gemini, com resposta em tempo real.<br>`Go` `React` `SSE`
- **[Go File Manager](https://github.com/korejnsk1/Go-File-Manager)**: gerenciador de arquivos, feito para estudar Go.<br>`Go`

## Tecnologias

**Infraestrutura e operação**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Coolify](https://img.shields.io/badge/Coolify-6B16ED?style=flat-square&logo=coolify&logoColor=white)
![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat-square)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat-square)

**Desenvolvimento**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## Formação

Análise e Desenvolvimento de Sistemas na Estácio, com conclusão prevista para dezembro de 2027. Cursos de SRE, cultura DevOps e Go para DevOps e SREs.

Aberto a oportunidades de **DevOps, SRE e infraestrutura**, em Manaus ou remotas.
