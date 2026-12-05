# 💬 Chat com Sockets

Projeto da disciplina de **Projeto de Sistemas Distribuídos** (Sistemas de Informação – UFRPE), feito em equipe: um chat em Python com arquitetura **cliente-servidor**, usando sockets e threads.

## ✨ Funcionalidades

- Mensagens para um usuário ou para um grupo
- Mensagens para todos os usuários online, para os desconectados ou para todos
- Mensagens guardadas para quem está offline e entregues quando a pessoa volta
- Criação de grupos, entrada e saída de grupos e listagem dos membros

## 📋 Comandos

| Comando | O que faz |
|:--|:--|
| `-msg U NICK MENSAGEM` | Envia mensagem para um usuário |
| `-msg G GRUPO MENSAGEM` | Envia mensagem para um grupo |
| `-msgt C MENSAGEM` | Envia mensagem para todos os usuários online |
| `-msgt D MENSAGEM` | Envia mensagem para os usuários desconectados |
| `-msgt T MENSAGEM` | Envia mensagem para todos |
| `-listarusuarios` | Lista os usuários |
| `-criargrupo` | Cria um grupo |
| `-listargrupos` | Lista os grupos |
| `-listausrgrupo` | Lista os membros de um grupo |
| `-entrargrupo` | Entra em um grupo |
| `-sairgrupo` | Sai de um grupo |
| `-sair` | Desconecta o cliente |
| `-off` | Desliga o servidor (no terminal do servidor) |

## ▶️ Como executar

Em um terminal, inicie o servidor:

```bash
python server.py
```

Em outros terminais, abra um cliente para cada usuário:

```bash
python client.py
```

O servidor roda em `127.0.0.1`, na porta `5050`.

## 🛠️ Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Sockets](https://img.shields.io/badge/Sockets-555555?style=for-the-badge)
![Threads](https://img.shields.io/badge/Threads-555555?style=for-the-badge)
