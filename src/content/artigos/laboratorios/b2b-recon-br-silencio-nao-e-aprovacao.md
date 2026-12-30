---
title: "B2B-Recon-BR: quando o silêncio não é aprovação"
description: "Uma ferramenta aberta que investiga fornecedores brasileiros com dados públicos, os dois erros que ela cometeu fora do laboratório e por que “não sei” também é um resultado."
pubDate: 2026-12-30
category: "Laboratórios"
author: "Matheus Gagliotti"
tags:
  - OSINT
  - Cadeia de Suprimentos
  - Python
  - DNS
  - Due Diligence
  - Blue Team
draft: false
featured: false
---

*Diário de laboratório — Construí uma ferramenta para investigar fornecedores com dados públicos. A coisa mais útil que ela aprendeu foi dizer “não sei”.*

Na madrugada de 30 de junho de 2025, 166 transferências via Pix tiraram dinheiro da conta que uma instituição financeira mantinha no Banco Central. A polícia registrou R$ 541 milhões só nesse caso, e outras instituições também foram atingidas. Os criminosos não entraram pelo Banco Central nem pela instituição. Entraram por um fornecedor: a C&M Software, empresa que fazia a ligação entre os dois. [1]

Dois meses depois foi a vez da Sinqia, outra fornecedora do setor, com um desvio estimado em R$ 710 milhões. O Banco Central reagiu limitando a R$ 15 mil as transferências de quem se conecta por prestadores como esses e exigindo deles um capital mínimo de R$ 15 milhões. [2]

Costumamos imaginar a segurança de uma empresa como um muro. Casos assim lembram que parte desse muro pertence a outros. Quem olha para esse pedaço antes de assinar o contrato?

O **B2B-Recon-BR** é minha tentativa de responder a uma versão mais modesta dessa pergunta: o que dá para descobrir sobre um fornecedor brasileiro usando apenas dados públicos, sem tocar no site dele?

## O que dá para saber antes de assinar

A ferramenta recebe o site ou o CNPJ de um fornecedor e monta um dossiê. São 42 verificações, que cruzam a base da Receita Federal, as listas públicas de sanções, o registro do domínio, o DNS, a configuração de e-mail e os certificados emitidos para o site. No modo padrão, ela só consulta terceiros.

Cada fonte, sozinha, diz pouco. O interessante aparece quando elas se contradizem. Na empresa fictícia que acompanha a ferramenta como demonstração:

- o site fala em “tradição desde 2009”, mas o CNPJ tem quatro meses e o domínio, pouco mais de um;
- o rodapé mostra um CNPJ diferente daquele que vai assinar o contrato;
- o domínio não bloqueia e-mail falsificado, então um golpista poderia enviar um boleto com o endereço exato do fornecedor. [3]

![Início do relatório: carimbo de risco crítico, dados cadastrais e linha do tempo da empresa fictícia Aurora Transportes.](/images/b2b-recon-br/relatorio.png)

*Figura 1 — Início do relatório da empresa fictícia usada na demonstração.*

Nada disso prova má-fé. Empresas mudam de nome, compram outras, esquecem configurações. Por isso cada achado vem com uma pergunta para levar ao fornecedor, como “que documento comprova a atuação da empresa desde o ano divulgado?”. O dossiê prepara a conversa. Quem conclui é gente.

## O primeiro erro: aprovar um fantasma

Com todos os testes passando, apontei a ferramenta para um alvo real, este blog:

```text
Risco baixo   índice 4 de 100, cobertura 79%
```

Parecia um bom resultado. Só que o Códigos Filosóficos não é uma empresa. Não tem CNPJ, não tem sócios e não assina contratos. A ferramenta tinha acabado de aprovar um fornecedor que não existe.

A conta estava certa. O problema era a conclusão. Como nada grave apareceu, ela chamou o risco de baixo e deixou passar uma diferença importante: **não encontrar problemas é uma coisa; saber que não há problemas é outra**.

Hoje o nível só sai como “baixo” quando a empresa foi confirmada na Receita e pelo menos 60% das verificações tiveram resposta. Sem isso, o relatório diz “inconclusivo” e aponta o que falta descobrir.

## O segundo erro: contar o que talvez não exista

O alvo seguinte foi um domínio brasileiro grande. A ferramenta informou 146 subdomínios ativos em 150 analisados. O número era bom demais. Em qualquer organização, sistemas são desligados, renomeados e esquecidos. Uma lista em que quase tudo continua vivo merece desconfiança.

Os nomes vinham dos registros públicos de certificados, que só aceitam acréscimos: o que entra não sai mais. [4] Para saber quais ainda existiam, a ferramenta perguntava ao DNS. E o DNS tem um recurso chamado **curinga**: um registro como `*.hml.empresa.com.br` responde por qualquer nome abaixo dele, inclusive por um que foi apagado há anos ou que nunca existiu. [5]

Era como interrogar uma testemunha que responde “sim” para tudo. Existe um jeito antigo de lidar com ela: perguntar algo que você sabe que é falso.

Foi o que a ferramenta passou a fazer. Em cada nível do domínio, ela sorteia um nome que ninguém criou e compara as respostas:

| Nome real | Nome sorteado | O que dá para concluir |
| --- | --- | --- |
| Responde | Não existe | O nome tem registro próprio e conta como ativo. |
| Responde | Responde igual | O “sim” não prova nada. O nome sai da conta. |

*Esquema 1 — O nome sorteado funciona como grupo de controle.*

Na execução seguinte, com uma lista maior, 147 dos 300 nomes analisados tinham registro próprio. Outros 113 só respondiam por causa do curinga.

## “Não sei” também é um resultado

Os dois erros têm a mesma raiz. No primeiro, a falta de más notícias virou boa notícia. No segundo, uma resposta automática virou prova. Nenhum deles era um defeito comum de programação: o código fazia exatamente o que tinha sido escrito para fazer, e os testes confirmavam.

Por isso, cada verificação pode terminar de três formas: em ordem, com um achado ou sem resposta. Quando uma fonte sai do ar, a verificação não é aprovada por omissão. Ela vira uma lacuna visível, e a cobertura do relatório cai.

O mesmo vício aparece longe do terminal. Um painel todo verde, um selo de conformidade, uma nota de crédito e uma resposta de IA são feitos para entregar conclusões. Raramente dizem quando não têm base para concluir. Um sistema que só conhece “aprovado” e “reprovado” precisa encaixar a própria ignorância em uma das duas palavras.

Falo disso também por causa da forma como o projeto foi feito. Boa parte do código foi escrita com ajuda de inteligência artificial. Já escrevi aqui sobre [a terceirização do pensamento na era das LLMs](/filosofia/terceirizacao-do-pensamento-na-era-das-llms/), e este foi um caso prático. A IA acelerou o código e os testes. Mas testes respondem apenas ao que alguém pensou em perguntar. Os dois erros só apareceram quando a ferramenta saiu do laboratório.

## O que ela não enxerga

Seria desonesto terminar sem o limite principal: **o B2B-Recon-BR não teria evitado o ataque que abre este texto**. Segundo a Polícia Civil, um funcionário da C&M vendeu o próprio acesso. [1] Nenhuma fonte pública mostraria isso a tempo.

Dados públicos mostram a fachada: se a empresa existe, se a história que ela conta fecha e se as portas visíveis estão cuidadas. Controles internos, pessoas e cultura de segurança ficam do lado de dentro. A ferramenta também não consulta processos, protestos nem dívidas. O dossiê serve como primeira pergunta de uma investigação, nunca como a última.

## Para testar

O código é aberto, em Python puro, sem nenhuma dependência. A demonstração roda sem internet:

```bash
git clone https://github.com/codigosfilosoficos/b2b-recon-br
cd b2b-recon-br
python3 -m b2brecon --demo
```

Para um fornecedor de verdade, use o site ou só o CNPJ:

```bash
python3 -m b2brecon fornecedor.com.br
python3 -m b2brecon 12.ABC.345/01DE-35
```

O [repositório no GitHub](https://github.com/codigosfilosoficos/b2b-recon-br) traz o catálogo das 42 verificações e a arquitetura explicada. Use com finalidade legítima: avaliar um fornecedor, cuidar da própria superfície externa ou estudar.

## A pergunta que fica

O manifesto deste blog diz que questionar é uma forma de defesa. Este projeto me lembrou de incluir na lista as ferramentas que fazem as perguntas por nós.

Quando um sistema disser que está tudo certo, vale perguntar: **ele saberia dizer se não estivesse?**

---

### Fontes e leituras complementares

1. **Apura Cyber Intelligence, no blog do LACNIC — Análise do ataque à C&M Software** — [Consultar referência ↗](https://blog.lacnic.net/wp-content/uploads/2025/08/ataque-bilionaario-ao-sistema-financeiro.pdf)
2. **Gazeta do Povo — Medidas do Banco Central após os ataques à C&M e à Sinqia** — [Consultar referência ↗](https://www.gazetadopovo.com.br/economia/pix-bc-medidas-seguranca-ataques/)
3. **IETF — RFC 9989: DMARC** — [Consultar referência ↗](https://www.rfc-editor.org/rfc/rfc9989.html)
4. **Certificate Transparency — Como funcionam os registros públicos de certificados** — [Consultar referência ↗](https://certificate.transparency.dev/howctworks/)
5. **IETF — RFC 4592: o papel dos curingas no DNS** — [Consultar referência ↗](https://www.rfc-editor.org/rfc/rfc4592.html)
6. **B2B-Recon-BR — Código, catálogo de verificações e arquitetura** — [Consultar referência ↗](https://github.com/codigosfilosoficos/b2b-recon-br)

---

**NOTA EDITORIAL**

*A empresa da Figura 1 é fictícia. O domínio do segundo teste não foi identificado de propósito: expor nomes de sistemas internos de terceiros não acrescentaria nada ao argumento.*
