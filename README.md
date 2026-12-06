# Morigan Ventrici

Estudante de cibersegurança e desenvolvedor. Construo sistemas que ficam no ar de verdade e escrevo sobre as falhas que encontro neles.

> **Prefere ver em vez de ler?** O mesmo conteúdo desta página está no meu portfólio, **[morigan-cybsec.osmio.tech](https://morigan-cybsec.osmio.tech)**, separado por áreas (Cyber Security, Code, Infra & DevOps e IA), com os projetos, CTFs e certificados ligados a cada habilidade. Como navegar por ele: [guia](https://github.com/morigan-cybsec/portfolios/blob/main/morigan-cybsec/README.md#como-navegar).

## Competências

| Área | O que eu faço | Onde dá para ver |
|---|---|---|
| **Back-end** | APIs em Python com FastAPI, PostgreSQL, DuckDB e Redis; contas, pagamento por Pix, limites de uso | [Algory](https://github.com/morigan-cybsec/algory/blob/main/docs/tecnologias.md) |
| **IA aplicada** | Integração de modelos de linguagem com controle: o modelo não vê os números, perguntas simples são respondidas por regra, e a resposta é medida contra um gabarito | [Como a LLM trabalha](https://github.com/morigan-cybsec/algory/blob/main/docs/como-a-llm-trabalha.md) |
| **Segurança de aplicação** | Achar, explorar e corrigir falhas; defesa contra injeção de prompt; isolamento de dados; auditoria de bibliotecas | [security-writeups](https://github.com/morigan-cybsec/security-writeups) · [segurança do Algory](https://github.com/morigan-cybsec/algory/blob/main/docs/seguranca.md) |
| **CTFs** | Forense, logs, redes, esteganografia, criptografia e firmware IoT, com o raciocínio e os comandos de cada desafio, sem flags | [ctf-writeups](https://github.com/morigan-cybsec/ctf-writeups) |
| **Testes** | Testes automáticos (pytest), testes de tela em navegador (Playwright) e bateria de checagens no servidor a cada versão | [Estudo de caso](https://github.com/morigan-cybsec/algory/blob/main/docs/estudo-de-caso.md) |
| **CI/CD** | Pipelines no GitHub Actions com gates obrigatórios (lint, testes, build da imagem), ruleset na branch principal, dependências travadas por hash, Dependabot, release por tag com imagem no GHCR e decisões registradas em ADRs | [uptime-monitor](https://github.com/morigan-cybsec/uptime-monitor) · [ADRs](https://github.com/morigan-cybsec/uptime-monitor/tree/main/docs/adr) |
| **Infra** | Deploy em VPS com Docker e nginx, HTTPS, cópia de segurança, alertas de queda e de gasto | [Arquitetura](https://github.com/morigan-cybsec/algory/blob/main/docs/tecnico/arquitetura.md) |
| **Front-end** | Telas em JavaScript, HTML e CSS, com versão para celular | [Como usar o Algory](https://github.com/morigan-cybsec/algory/blob/main/docs/uso.md) |

## Projetos

Os repositórios guardam a documentação de cada projeto. O código não é público, porque são sistemas no ar. A exceção é o uptime-monitor, que é aberto.

| | O que é | Onde ver |
|---|---|---|
| **[Algory](https://github.com/morigan-cybsec/algory)** | Analista de dados com IA para pequenas e médias empresas. A pessoa envia uma planilha, recebe o dashboard e pergunta em português | [algory.osmio.tech](https://algory.osmio.tech) (beta) |
| **[Flux](https://github.com/morigan-cybsec/flux-demo)** | Gestor de processos. Mostra os fluxos de cada área, onde o trabalho trava e quanto custa cada gargalo | [demoflux.osmio.tech](https://demoflux.osmio.tech) |
| **[Quasar](https://github.com/morigan-cybsec/quasar-demo)** | ERP comercial para captação e conversão de clientes, do lead ao contrato assinado | [demoquasar.osmio.tech](https://demoquasar.osmio.tech) |
| **[uptime-monitor](https://github.com/morigan-cybsec/uptime-monitor)** | Monitor de disponibilidade das demos acima, com página de status. Checagens a cada ~15 min pelo GitHub Actions, proteção contra SSRF e histórico publicado no GitHub Pages | [página de status](https://morigan-cybsec.github.io/uptime-monitor/) |
| **[Portfólio](https://github.com/morigan-cybsec/portfolios/tree/main/morigan-cybsec)** | Este portfólio, em forma de monitor de tubo: trilhas de Cyber e Code, um Windows 95, CTFs, projetos e certificados. Conteúdo em Markdown, publicado por um painel próprio | [morigan-cybsec.osmio.tech](https://morigan-cybsec.osmio.tech) |
| **[Lune Frois](https://github.com/morigan-cybsec/portfolios/tree/main/lune-frois)** | Portfólio de uma diretora de arte: Windows 95, dither em WebGL e a identidade visual dela. Ela publica sozinha por um painel com prévia ao vivo | [lunefrois.osmio.tech](https://lunefrois.osmio.tech) |

### Como o portfólio foi feito

- **Front-end:** React, Three.js (modelos 3D em glTF, carregados só quando a tela chega perto), shaders WebGL, JavaScript, HTML e CSS, com versão própria para celular. Empacotado com esbuild num arquivo só.
- **Conteúdo:** arquivos Markdown num repositório privado. Um script em Python monta e confere tudo antes de publicar.
- **Painel:** servidor em Python, sem banco de dados, com senha em PBKDF2, sessão em cookie HttpOnly, limite de tentativas e checagem de origem.
- **Infra:** VPS Linux, nginx em Docker sem root e com sistema de arquivos só leitura, HTTPS com certbot, compressão gzip. Cada atualização é um instalador que guarda cópia, confere o site como visitante e sabe desfazer.
- **Testes:** Playwright em várias larguras de tela (de 285 px ao computador), conferindo estouro de layout, links e navegação antes de cada versão.

## Como eu trabalho

- **Em produção, com teste.** O Algory tem mais de 260 testes automáticos e quase 200 checagens rodadas no servidor a cada correção.
- **Com IA como ferramenta, sem esconder.** Uso modelos de linguagem para escrever, revisar e testar código comigo. O que aprendi com isso, incluindo onde a IA errou e onde eu errei, está no [estudo de caso do Algory](https://github.com/morigan-cybsec/algory/blob/main/docs/estudo-de-caso.md).
- **Listando o que falta.** Cada projeto tem as limitações conhecidas escritas no próprio README.

## Ferramentas

**Back-end e dados:** Python · FastAPI · PostgreSQL · pgvector · DuckDB · Redis · SQL · APIs REST

**Front-end:** JavaScript · HTML · CSS · React · Three.js · WebGL · esbuild

**Infra e entrega:** Linux · systemd · Docker · Docker Compose · nginx · HTTPS · Git · GitHub · GitHub Actions · GitHub Pages · GHCR · Dependabot · pip-tools

**Qualidade:** pytest · ruff · Playwright · testes de regressão · avaliação de LLM por gabarito

**IA:** LangChain · LangGraph · RAG · agentes com tool calling · Claude · Gemini · Groq · Cloudflare AI · n8n

**Segurança:** Nmap · Wapiti · curl · Wireshark/tshark · Scapy · hashcat · binwalk · OWASP Top 10 · OWASP Top 10 para LLM · CVSS · injeção de prompt (direta e indireta) · controle de acesso quebrado (IDOR, sessão e cabeçalho forjados) · autorização em código e menor privilégio · minimização de dados (LGPD)

## Estudos


**Projetos**
- [uptime-monitor](https://github.com/morigan-cybsec/uptime-monitor) — projeto do curso de CI/CD da Alura, feito do zero só com PRs: 21 PRs, gates de lint, testes e build, lockfile com hash, Dependabot, release por tag no GHCR e página de status no ar. Os problemas reais do caminho (uma dependência que quebrou a branch principal, o agendador do Actions pulando execuções) estão registrados em [9 ADRs](https://github.com/morigan-cybsec/uptime-monitor/tree/main/docs/adr).
- [agente-orientador-seguranca](https://github.com/morigan-cybsec/agente-orientador-seguranca) — agente LangChain/LangGraph com falhas de segurança propositais (prompt injection, cookie e cabeçalho forjados, IDOR, vazamento de segredo) e a correção em código. Duas fases, antes e depois, com os ataques medidos em dois modelos e a autorização checada em código.
- [agente-orientador-langchain](https://github.com/morigan-cybsec/agente-orientador-langchain) — agente de orientação acadêmica em LangChain, mostrando a evolução de um agente em fases, com registro da variação das respostas entre execuções.

**Certificados**
- Alura — [CI/CD e DevOps: implementar pipelines automatizados e seguros](https://cursos.alura.com.br/certificate/358bac8c-efa4-4882-a975-c2b396dfd88d)
- Alura — [AWS Certified Cloud Practitioner: Domain 1 e 2](https://cursos.alura.com.br/certificate/1ac118c7-206c-4203-8eaf-949c62861f95) (curso preparatório para a certificação)
- Alura — [AWS Certified Cloud Practitioner: Domain 3 e 4](https://cursos.alura.com.br/certificate/df899a66-a406-4a81-b65c-4b288c27289d) (curso preparatório para a certificação)
- Alura — [LangChain: desenvolva agentes de inteligência artificial](https://cursos.alura.com.br/certificate/33d8eb7d-ad64-4a09-b88b-ece896259565)
- Alura — [LangChain e Python: criando ferramentas com a OpenAI](https://cursos.alura.com.br/certificate/ef085df7-049d-4747-bb69-19cd9c38bd76)
- Alura — [Cibersegurança: conhecendo os usos de IA para segurança](https://cursos.alura.com.br/certificate/094a12f1-e51f-42da-96c0-48e8a022afd9)
- Alura — [Flash Skills: automação de processos com n8n e IA](https://cursos.alura.com.br/certificate/f858b157-01c8-43e3-87fa-73a0394d8435)

## Contato

[LinkedIn](https://www.linkedin.com/in/morigan-ventrici/)
