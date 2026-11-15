# Morigan Ventrici

Estudante de cibersegurança e desenvolvedor. Construo produtos que estão no ar e escrevo sobre as falhas que encontro neles.

Trabalho na [Osmio](https://osmio.tech) com o Matheus Ventrici. Os três produtos abaixo têm demonstração pública ou estão em produção; os repositórios guardam a documentação de cada um (o código não é público, porque são sistemas no ar).

## Produtos

| | O que é | Onde ver |
|---|---|---|
| **[Algory](https://github.com/morigan-cybsec/algory)** | Analista de dados com IA para pequenas e médias empresas. A pessoa envia uma planilha, recebe o dashboard e pergunta em português. Perguntas diretas são respondidas por regra, sem IA; o modelo nunca vê os números | [algory.osmio.tech](https://algory.osmio.tech) (beta) |
| **[Flux](https://github.com/morigan-cybsec/flux-demo)** | Gestor de processos. Mostra como a empresa funciona de verdade: os fluxos de cada área, quem faz cada etapa, onde o trabalho trava e quanto dinheiro está em jogo em cada gargalo | [demoflux.osmio.tech](https://demoflux.osmio.tech) |
| **[Quasar](https://github.com/morigan-cybsec/quasar-demo)** | ERP comercial para captação e conversão de clientes: do lead que chega pelo anúncio até o contrato assinado e o primeiro pagamento | [demoquasar.osmio.tech](https://demoquasar.osmio.tech) |

## Segurança

- **[security-writeups](https://github.com/morigan-cybsec/security-writeups):** estudos de caso de vulnerabilidades que encontrei, explorei e corrigi num CRM em produção. Cada caso traz o padrão, por que é explorável, o conserto e como foi verificado.
- **[web-app-pentest-writeup](https://github.com/morigan-cybsec/web-app-pentest-writeup):** avaliação de segurança de uma aplicação web, feita em equipe como projeto acadêmico, em ambiente autorizado. Documenta o método e as classes de falha, sem identificar o alvo.

A mesma cabeça vale para o que eu construo. No Algory, por exemplo: dados de identificação saem antes de qualquer armazenamento, o banco de cada projeto não lê arquivo nem rede, e cada versão passa por uma bateria de checagens no servidor antes de eu considerar instalada. Os detalhes estão em [segurança](https://github.com/morigan-cybsec/algory/blob/main/docs/seguranca.md).

## Como eu trabalho

- **Em produção, com teste.** O Algory tem mais de 260 testes automáticos e quase 200 checagens rodadas no servidor a cada correção.
- **Com IA como ferramenta, sem esconder.** Uso modelos de linguagem para escrever, revisar e testar código comigo. O que aprendi com isso, incluindo onde a IA errou e onde eu errei, está no [estudo de caso do Algory](https://github.com/morigan-cybsec/algory/blob/main/docs/estudo-de-caso.md).
- **Listando o que falta.** Cada projeto tem as limitações conhecidas escritas no próprio README.

## Ferramentas

Python · FastAPI · PostgreSQL · DuckDB · Redis · Docker · nginx · JavaScript · Playwright · pytest

## Contato

- **LinkedIn:** [morigan-ventrici](https://www.linkedin.com/in/morigan-ventrici/)
- **E-mail:** mail@osmio.tech
