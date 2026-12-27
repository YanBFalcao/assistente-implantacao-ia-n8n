# 🤖 Agente de Implantação com IA — Workflow n8n

## 📋 Início

| Campo | Informação |
| :--- | :--- |
| **Autor da Documentação** | Yan Falcão |
| **Data de Conclusão** | 2026-12-27 |
| **Título** | Agente de Implantação IA (n8n + Wiki GraphQL) |

## 📝 Resumo

Fluxo automatizado no **n8n** que expõe um chat com tema claro/escuro customizado, consulta páginas permitidas de uma base de conhecimento via **GraphQL**, higieniza o conteúdo HTML removendo seções internas e responde dúvidas de implantação com apoio de **Google Gemini** e memória de sessão.

## 🧱 Stack & Estrutura

* **Stack:** n8n, LangChain nodes, Google Gemini Chat Model, GraphQL (Bearer Auth), JavaScript (`Code` nodes), CSS customizado
* `assistente-implantacao-ia-n8n.json` — workflow exportado e higienizado para importação no n8n
* `assets/` — capturas de tela e GIF de demonstração do projeto
* `README.md` — documentação do repositório

## 🔍 Principais pontos levantados

* **Filtro por allowlist:** valida URLs permitidas antes de buscar o conteúdo completo da página.
* **Sanitização de material:** remove comentários, scripts, estilos e blocos bloqueados (como scripts, e-mails internos e trechos de desenvolvimento) antes de enviar ao modelo.
* **Guardrails de prompt:** limita respostas ao material recuperado, evita exposição de comandos/SQL e mantém memória curta por sessão (`contextWindowLength: 10`).
* **Higienização para publicação:** URLs reais, nomes de credenciais e identificadores de instância foram substituídos por placeholders.

## 🛠️ Programas e outros utilizados

* **n8n** — orquestração do fluxo, trigger de chat e nós de IA
* **Google Gemini API** — modelo de linguagem para atendimento guiado
* **Wiki / API GraphQL** — fonte documental consultada via HTTP Request

## 🖼️ Imagens e Vídeos

* **Fluxo completo no n8n:** visão geral dos nós de entrada, consulta ao Wiki, higienização do HTML e agente de IA.  
  ![Fluxo no n8n](./assets/FLUXO%20N8N.jpg)

* **Base de conhecimento:** estrutura/páginas de documentação utilizadas como fonte para responder dúvidas de implantação.  
  ![Base de conhecimento](./assets/BASE%20DE%20CONHECIMENTO.jpg)

* **Execução do fluxo:** acompanhamento do processamento dos nós e retorno dos dados no n8n.  
  ![Execução do fluxo](./assets/EXECU%C3%87%C3%83O%20FLUXO.jpg)

* **Chat do agente:** interface de conversação com o assistente para tirar dúvidas práticas do sistema.  
  ![Chat do agente](./assets/CHAT%20AGENTE.jpg)

* **Execução do agente em vídeo/GIF:** demonstração ponta a ponta da pergunta do usuário até a resposta gerada.  
  ![Execução do agente SAMIA](./assets/SAMIA_execucao.gif)
