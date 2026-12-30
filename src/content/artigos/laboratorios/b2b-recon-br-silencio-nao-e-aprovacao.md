---
title: "Minha ferramenta de investigar fornecedor aprovou o meu blog"
description: "Fiz um programa que levanta dados públicos de empresas brasileiras. Quando rodei de verdade, ele errou duas vezes."
pubDate: 2026-12-30
category: "Laboratórios"
author: "Matheus Gagliotti"
tags:
  - OSINT
  - Python
  - DNS
  - Blue Team
draft: false
featured: false
---

Fiz uma ferramenta em Python que investiga fornecedor. Você passa o site ou o CNPJ e ela junta o que é público: Receita Federal, listas de sanções, registro do domínio, DNS, configuração de e-mail e certificados. No fim, sai um relatório com um nível de risco.

O nome é [B2B-Recon-BR](https://github.com/codigosfilosoficos/b2b-recon-br) e o código está aberto.

A ideia é simples: muita empresa contrata sem olhar nem se o CNPJ está ativo. E fornecedor é porta de entrada. No ataque à C&M Software, em 2025, [a polícia registrou R$ 541 milhões desviados de uma única instituição](https://blog.lacnic.net/wp-content/uploads/2025/08/ataque-bilionaario-ao-sistema-financeiro.pdf), e o caminho foi a empresa que ligava ela ao Banco Central.

![Início do relatório de demonstração, com risco crítico, dados cadastrais e linha do tempo de uma empresa inventada.](/images/b2b-recon-br/relatorio.png)

*Relatório de demonstração. A empresa é inventada.*

## Aí eu rodei no meu blog

Os testes passavam todos. Rodei neste site aqui e saiu isto:

```text
Risco baixo   índice 4 de 100, cobertura 79%
```

Só que o Códigos Filosóficos não é empresa. Não tem CNPJ. A ferramenta deu risco baixo para um fornecedor que não existe.

Ela não achou nada de grave e concluiu que estava tudo bem. Agora só sai "baixo" se a Receita confirmar que a empresa está ativa e se pelo menos 60% das verificações tiverem resposta. Fora disso, aparece "inconclusivo".

## Depois rodei num domínio grande

Ela disse que 146 de 150 subdomínios estavam ativos. Achei estranho, porque toda empresa tem sistema velho que já saiu do ar.

Era o DNS. Existe um tipo de registro, o curinga (`*.empresa.com.br`), que responde por qualquer nome, até por um que nunca existiu. A ferramenta perguntava "esse aqui existe?" e o DNS dizia sim para tudo.

Para resolver, ela passou a perguntar também por um nome sorteado, que ninguém criou. Se a resposta for igual, aquele "sim" não vale nada e o nome sai da conta. Rodei de novo com uma lista maior: de 300 nomes, 147 tinham registro próprio e 113 só respondiam por causa do curinga.

## O que ela não faz

Ela não teria evitado o caso da C&M. Segundo a polícia, um funcionário vendeu o próprio acesso, e isso não aparece em base pública nenhuma. Ela também não olha processo, protesto nem dívida. Serve para saber o que perguntar antes de assinar o contrato.

E boa parte do código eu fiz com ajuda de IA. Os testes também. Nenhum deles pegou esses dois erros, que só apareceram quando rodei em site de verdade.

## Se quiser testar

Não precisa instalar nada além do Python:

```bash
git clone https://github.com/codigosfilosoficos/b2b-recon-br
cd b2b-recon-br
python3 -m b2brecon --demo
python3 -m b2brecon site-da-empresa.com.br
```

Se ela errar com você também, abre uma issue no GitHub.
