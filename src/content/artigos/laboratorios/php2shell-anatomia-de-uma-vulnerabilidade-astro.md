---
title: "PHP2Shell: quando uma falha no PHP derruba a segurança da aplicação"
description: "Uma análise das CVE-2026-109618 e CVE-2026-109619: como erros de memória no interpretador podem levar ao vazamento de informações e à execução remota de código, e o que equipes de defesa precisam fazer."
pubDate: 2026-11-03
category: "Cibersegurança"
author: "Matheus Gagliotti"
tags:
  - ciberseguranca
  - php
  - vulnerabilidades
  - blue-team
  - seguranca-web
  - analise-tecnica
draft: false
featured: false
---

*Anatomia de uma Vulnerabilidade #01 — O que duas CVEs críticas revelam sobre memória, infraestrutura e a segurança invisível por trás de um site.*

Imagine uma página web que praticamente não faz nada: recebe uma requisição e devolve uma mensagem simples. Sem login, sem banco de dados, sem funcionalidade de upload criada pelo desenvolvedor. À primeira vista, sua superfície de ataque parece mínima.

Agora imagine que essa página possa servir como porta de entrada para a execução de comandos no servidor — não por causa do código dela, mas por causa do interpretador responsável por executá-la.

É essa a questão central do **PHP2Shell**, nome dado à pesquisa sobre duas vulnerabilidades críticas divulgadas em outubro de 2026: **CVE-2026-109618** e **CVE-2026-109619**. Ambas receberam classificação **9,2 (Crítica) no CVSS v4.0**, e seus efeitos podem incluir corrupção de memória e execução remota de código (*Remote Code Execution*, ou RCE) sem autenticação, sob determinadas condições. Não é uma falha de WordPress, Laravel ou Drupal: a origem está no próprio PHP. [1][2][3]

O assunto me interessou especialmente porque pude estudar esse comportamento em um laboratório isolado. Mais do que observar uma ferramenta funcionar, foi uma oportunidade de conectar conceitos de sistemas operacionais, gerenciamento de memória, servidores web e segurança ofensiva — e de pensar sobre como uma equipe defensiva deveria responder.

## O recurso legítimo que abriu a porta

Para compreender o problema, precisamos começar com uma funcionalidade útil: **`session.upload_progress`**.

Quando alguém envia um arquivo grande, o PHP pode acompanhar quantos bytes já foram processados e disponibilizar informações de progresso à aplicação por meio da sessão. É um recurso legítimo, documentado oficialmente, cujo objetivo é melhorar a experiência do usuário. [4]

O detalhe decisivo está no **momento** em que esse trabalho acontece. Parte do processamento de um corpo HTTP do tipo `multipart/form-data` ocorre durante a preparação da requisição, antes de o script da aplicação ser executado. Assim, certas operações internas do PHP podem ser alcançadas mesmo quando a página de destino não implementa uma funcionalidade complexa.

Isso não significa que qualquer upload seja malicioso. Significa que o processamento de entrada do interpretador, por si só, compõe uma superfície de ataque. E a pesquisa do PHP2Shell identificou problemas de segurança de memória justamente nessa camada. Os avisos oficiais também descrevem outros caminhos de exploração; o progresso de upload é uma das peças relevantes, não a explicação exclusiva das duas CVEs. [1][2]

## Quando faltar memória deixa de ser apenas um erro

Em condições normais, um programa deve manter referências válidas para os objetos que utiliza e limpar seu estado corretamente ao encerrar uma operação. O PHP possui um limite configurável de memória por requisição, chamado `memory_limit`. Quando uma operação ultrapassa esse limite, o interpretador precisa interromper o processamento.

Historicamente, o PHP utilizou um mecanismo de saída de emergência conhecido como **bailout**, associado a `longjmp()`. Em vez de percorrer todos os retornos convencionais da execução, o mecanismo transfere o controle para um ponto de recuperação.

O problema aparece quando essa interrupção ocorre em um instante particularmente ruim: uma estrutura pode estar **parcialmente inicializada**, ou um ponteiro pode continuar apontando para memória que já foi liberada. Uma requisição posterior pode então encontrar um estado interno que deveria ter sido descartado. [1][2]

Uma analogia ajuda: imagine que um funcionário desocupe uma gaveta, mas deixe na planilha de inventário a informação de que ela ainda contém um documento. A gaveta é atribuída a outra pessoa. Quando o primeiro funcionário consulta a referência antiga, ele pode acabar lendo ou manipulando algo que já não lhe pertence.

Em programação, uma referência desse tipo é chamada de **ponteiro pendente** (*dangling pointer*). Quando o programa utiliza uma região de memória depois de liberá-la, temos uma situação de *use-after-free*. Dependendo do contexto, isso pode provocar falhas, divulgação de informações ou até desvio do fluxo de execução. A taxonomia MITRE descreve esse tipo de uso após liberação na **CWE-416**; outra categoria relacionada a ponteiros inválidos é a **CWE-824**, referente a ponteiros não inicializados. Elas não são sinônimos e a classificação exata depende do comportamento analisado. [5][6]

## Duas CVEs, uma família de problemas

É importante separar as vulnerabilidades sem simplificá-las demais.

A **CVE-2026-109618** trata de **corrupção de estado provocada por condições de falta de memória**. Se o PHP interrompe uma operação enquanto dados internos da requisição ainda estão incompletos, a fase de encerramento pode tratar esse estado inválido como se estivesse correto. O aviso oficial documenta caminhos capazes de chegar à **RCE**. [1]

A **CVE-2026-109619** trata de **estado global obsoleto**: um processo que atende múltiplas requisições pode conservar referências a dados pertencentes a uma requisição anterior, mesmo depois de a memória ter sido liberada. Uma requisição posterior pode acessar esse estado e desencadear um *use-after-free*, também com possibilidade de **RCE**. [2]

Portanto, não é rigoroso dizer que a primeira CVE *só* vaza memória e que a segunda *só* executa comandos. Essa divisão é útil para entender uma cadeia didática específica, mas **os dois avisos do projeto PHP descrevem potencial de execução remota de código**. Essa distinção importa em uma análise séria.

## Da memória exposta à quebra de ASLR

Uma proteção importante dos sistemas modernos é o **ASLR — Address Space Layout Randomization**. Ele distribui regiões de código e dados em posições variáveis da memória, dificultando a previsão dos endereços que um atacante precisaria conhecer para desviar a execução.

Um vazamento de memória pode reduzir essa proteção: se informações internas revelam endereços do processo, a aleatorização deixa de ser um obstáculo tão eficaz. Em algumas cadeias demonstradas na pesquisa, dados de memória eram expostos por mecanismos de resposta associados ao gerenciamento de sessões. A partir daí, a localização de estruturas internas ajudava a tornar outras etapas de exploração viáveis. [3][7]

O encadeamento conceitual é este:

**Entrada HTTP → processamento interno do PHP → estado de memória inconsistente → divulgação de endereços → redução da proteção oferecida pelo ASLR → possível desvio do fluxo de execução.**

Isso não é uma receita universal de exploração. Cada configuração de servidor, versão do PHP e modelo de processos altera os pré-requisitos e as possibilidades práticas. Mas a sequência mostra por que uma falha aparentemente pequena no gerenciamento de memória pode ter consequências muito maiores do que um simples travamento.

## O que observei em laboratório

Em um **ambiente educacional controlado e autorizado**, investiguei uma instalação deliberadamente vulnerável do PHP, executada em container com servidor web. Primeiro, validei a versão do interpretador, a resposta HTTP da aplicação e as configurações relevantes. Em seguida, observei como uma condição de falta de memória podia interromper uma operação.

A etapa mais significativa foi acompanhar uma demonstração controlada de **divulgação de endereços de memória** e, depois, de **execução de um comando de verificação no contexto do processo web**. Isso deixou claro que a identidade do usuário que administra a máquina não é a mesma identidade do processo comprometido: o impacto inicial depende dos privilégios concedidos ao serviço.

Esse é o limite do que vale publicar sobre o exercício enquanto o conteúdo educacional permanece ativo. Não vou reproduzir payloads, flags, endereços do alvo ou uma sequência de comandos que entregue a solução. O objetivo aqui é explicar o fenômeno e as lições técnicas, não substituir o aprendizado de quem está fazendo o laboratório.

A principal descoberta, para mim, foi perceber que **o código da aplicação pode ser trivial e ainda assim o ambiente de execução carregar uma vulnerabilidade crítica**. A segurança da aplicação não começa nem termina no repositório do desenvolvedor.

## O que um Blue Team deve observar?

A primeira reação não deve ser procurar apenas falhas no código do site. É preciso **inventariar onde o PHP realmente está rodando**: servidores físicos ou virtuais, containers, imagens-base, serviços gerenciados, aplicações legadas e instâncias esquecidas. Também é importante distinguir o PHP instalado na linha de comando daquele carregado pelo servidor web.

Do ponto de vista de detecção, alguns sinais merecem correlação:

- Erros de **esgotamento de memória** e interrupções inesperadas de workers do PHP ou Apache.
- Picos de requisições **POST multipart** com volume ou estrutura incomuns.
- Comportamentos anômalos de sessões e cabeçalhos de resposta, inclusive valores de cookies de sessão muito maiores que o padrão esperado.
- Processos filhos ou comandos inesperados iniciados pelo serviço web.

Nenhum desses indícios isoladamente confirma PHP2Shell. Um upload legítimo também pode ser grande; uma aplicação pode consumir muita memória por motivos comuns. O valor está na **correlação entre requisições, logs, falhas de workers e telemetria do host**. E há um detalhe operacional: nem todo servidor registra corpos HTTP ou cabeçalhos de resposta. A ausência do indicador no log não significa necessariamente ausência do evento.

Controles que só entram em funcionamento **depois** de o script PHP começar a executar podem não observar uma exploração ocorrida durante a preparação da requisição. Inspeção na borda, telemetria do processo e correção do interpretador exercem funções complementares.

## Como corrigir — e como não confundir mitigação com solução

O projeto PHP disponibilizou versões corrigidas em **21 de outubro de 2026**. Para os ramos suportados afetados, as versões de referência são: [1][2][8]

| Linha do PHP | Versão corrigida |
| --- | --- |
| 8.5 | **8.5.12** |
| 8.4 | **8.4.27** |
| 8.3 | **8.3.36** |
| 8.2 | **8.2.35** |

A ação prioritária é **aplicar uma atualização corrigida ou um pacote com backport de segurança confirmado pelo fornecedor**, reconstruir e redistribuir imagens de container quando necessário e **reiniciar os processos PHP** para eliminar workers antigos ainda carregados em memória. Versões fora de suporte exigem atenção redobrada e um plano de migração.

Existem medidas temporárias que podem reduzir determinados caminhos de ataque — por exemplo, alterações nas configurações de acompanhamento de upload ou limites de memória, conforme o modelo de execução. Mas elas podem afetar funcionalidades legítimas, introduzir novos riscos operacionais e **não cobrem todas as variantes**. A própria equipe do PHP é explícita: **não existe mitigação completa que substitua a atualização**. [8][9]

Uma aplicação WordPress atualizada sobre um PHP vulnerável continua exposta aos defeitos do interpretador. Da mesma forma, atualizar apenas o código de uma aplicação não corrige a imagem-base vulnerável que a executa.

## Uma vulnerabilidade antiga na era da inteligência artificial

Outro aspecto marcante do PHP2Shell foi a forma como a pesquisa reuniu pesquisadores humanos, organizações e ferramentas de IA. Wiz, Calif, OpenAI e o projeto PHP participaram de descobertas, análises, coordenação e validação de correções, conforme os relatos públicos de cada equipe. [3][7][9]

Isso não torna a IA uma descobridora infalível de falhas. O que o episódio sugere é algo mais interessante: técnicas de análise assistida podem ajudar especialistas a examinar caminhos difíceis de código e reduzir o tempo necessário para testar hipóteses. Ao mesmo tempo, a mesma redução de esforço pode beneficiar quem tenta explorar vulnerabilidades. A resposta defensiva precisa acompanhar essa mudança de ritmo.

## A camada invisível da confiança

Na segurança da informação, falamos muito em validação de entrada, autenticação, autorização e boas práticas de desenvolvimento. Tudo isso importa. Mas o PHP2Shell nos lembra de uma dependência menos visível: **o código que escrevemos confia em milhões de decisões tomadas pelas camadas abaixo dele**.

Uma página pode não conter uma única linha perigosa e, mesmo assim, depender de um interpretador, de bibliotecas, de um sistema operacional e de uma infraestrutura que precisam ser mantidos com rigor.

A pergunta que fica não é apenas *“meu código é seguro?”*. É também: **“até onde vai a confiança que deposito na tecnologia que executa meu código?”**

O PHP2Shell é uma boa lembrança de que segurança não é uma propriedade isolada da aplicação. É uma responsabilidade distribuída por toda a pilha.

---

### Fontes e leituras complementares

1. **PHP Security Advisory — CVE-2026-109618 (RCE via OOM corruption)** — [Consultar referência ↗](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w)
2. **PHP Security Advisory — CVE-2026-109619 (RCE via stale global state)** — [Consultar referência ↗](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp)
3. **Wiz Research — PHP2Shell: AI uncovers critical RCE vulnerabilities** — [Consultar referência ↗](https://www.wiz.io/blog/php2shell-php-rce)
4. **PHP Manual — Session Upload Progress** — [Consultar referência ↗](https://www.php.net/manual/pt_BR/session.upload-progress.php)
5. **MITRE — CWE-416: Use After Free** — [Consultar referência ↗](https://cwe.mitre.org/data/definitions/416.html)
6. **MITRE — CWE-824: Access of Uninitialized Pointer** — [Consultar referência ↗](https://cwe.mitre.org/data/definitions/824.html)
7. **Calif Research — PHP2Shell: A tale of two PHP remote vulnerabilities** — [Consultar referência ↗](https://calif.io/php2shell/)
8. **PHP — Aviso de segurança de outubro de 2026 e versões corrigidas** — [Consultar referência ↗](https://www.php.net/archive/2026.php#2026-10-21-5)
9. **The PHP Foundation — Today's PHP Security Release** — [Consultar referência ↗](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/)

---

**NOTA EDITORIAL**

*As observações apresentadas na seção de laboratório foram realizadas em ambiente educacional autorizado. Este artigo não divulga flags, respostas ou soluções de desafios ativos do TryHackMe.*
