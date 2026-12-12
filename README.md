# Escola Nobre RP — endereço do servidor

Este repositório tem **um arquivo só que importa**: o `servidores.json`.

O launcher da Escola Nobre pergunta aqui, toda vez que abre, onde o servidor
está hoje. Por isso este endereço nunca pode mudar — é o ponto fixo.

## Mudou o IP do servidor?

Edite o `endereco` no `servidores.json`, salve, e pronto. Todo mundo pega
sozinho na próxima vez que abrir o launcher. Ninguém precisa baixar nada.

## O campo `recado`

Se você escrever alguma coisa aí, o launcher mostra para os jogadores. Serve
para avisar de manutenção, por exemplo:

    "recado": "Servidor em manutencao, voltamos as 20h"

Deixe `""` quando não houver recado.

## O que NÃO vem para cá

O código do servidor, as chaves e o banco de contas ficam fora daqui, de
propósito. Este repositório é público e tem só este endereço.

---

Escola Nobre RP · Império Group
