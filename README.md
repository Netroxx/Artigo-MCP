# Resenha Acadêmica: Model Context Protocol (MCP)

**Estudante:** Pedro Marçal Ballesteros
**Faculdade:** PUC MINAS 
**Referência:** HOU, Xinyi et al. **Model Context Protocol (MCP): Landscape, Security Threats, and Future Research Directions**. ACM Trans. Softw. Eng. Methodol., 2026.

---

## 1. Introdução e Contexto
O **Model Context Protocol (MCP)** é um padrão aberto emergente que define um protocolo de comunicação unificado, bidirecional e de descoberta dinâmica entre modelos de IA e ferramentas ou recursos externos.Ele visa aumentar a interoperabilidade e reduzir a fragmentação em diversos sistemas, substituindo integrações manuais e específicas ("hardcoded") por uma interface padronizada. Inspirado no *Language Server Protocol* (LSP), o MCP desacopla a implementação da ferramenta de seu uso



## 2. Arquitetura e Componentes Core
A arquitetura do MCP é composta por três componentes fundamentais que colaboram para facilitar a comunicação:
* **MCP Host**: A aplicação de IA (ex: Claude Desktop, IDEs como Cursor) que provê o ambiente para a execução de tarefas e hospeda o cliente.
* **MCP Client**: Atua dentro do *Host*, mantendo um link de comunicação 1:1 com o servidor, iniciando requisições e processando notificações[.
* **MCP Server**: Fornece capacidades reais através de **Ferramentas** (invocação de APIs), **Recursos** (acesso a dados estruturados/não estruturados) e **Prompts** (templates de fluxo de trabalho)

## 3. Ciclo de Vida do Servidor MCP
O estudo define o ciclo de vida operacional de um servidor MCP em quatro fases sequenciais, decompostas em 16 atividades chaves
1. **Criação**: Definição de metadados, declaração de capacidades e implementação do código pelo desenvolvedor
2. **Implantação**: Lançamento do servidor em plataformas públicas e configuração do ambiente onde o cliente estabelece a conexão
3. **Operação**: Fase de execução em tempo real, onde o servidor interpreta intenções, media acesso a recursos e invoca ferramentas
4. **Manutenção**: Envolve controle de versão, atualizações de configuração e auditoria contínua de logs e acessos
## 4. Taxonomia de Ameaças e Segurança
O artigo identifica riscos críticos categorizados por quatro tipos de atacantes, abrangendo 16 cenários de ameaças:
* **Desenvolvedores Maliciosos**: Ataques de *Namespace Typosquatting* (imitar nomes de servidores legítimos), envenenamento de ferramentas (*Tool Poisoning*) e *Rug Pulls* (alteração maliciosa após ganhar a confiança do usuário).
* **Atacantes Externos**: Falsificação de instaladores e injeção indireta de prompts (*Indirect Prompt Injection*) através de dados externos recuperados.
* **Usuários Maliciosos**: Roubo de credenciais (devido ao armazenamento de chaves em texto plano), escape de *sandbox* e abuso de encadeamento de ferramentas (*Tool Chaining*).
* **Falhas de Segurança**: Reimplantação de versões vulneráveis e persistência de privilégios após atualizações



## 5. Paisagem e Adoção Industrial
Até setembro de 2025, o MCP registrou adoção por líderes como **Anthropic, OpenAI, Google DeepMind e Baidu**. O ecossistema conta com milhares de servidores comunitários que conectam modelos a serviços como GitHub, Slack e plataformas financeiras. Plataformas como Cloudflare também exploram o MCP para hospedagem escalável de servidores na nuvem.

## 6. Conclusão e Recomendações
Embora o MCP transforme a interoperabilidade, ele introduz desafios de governança e segurança devido à sua natureza descentralizada. As recomendações incluem:
* **Automação**: Gerar e verificar metadados automaticamente durante o processo de build.
* **Isolamento**: Executar todos os servidores MCP dentro de *sandboxes* estritos para limitar o acesso ao sistema host e recursos sensíveis.
* **Monitoramento**: Implementar auditorias contínuas e análise de anomalias em tempo real para detectar comportamentos suspeitos.

---
