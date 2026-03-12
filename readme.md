#DEV.InspiraTiOn.Claro

##Ferramentas base para apresentacao 
 - Copilot - https://copilot.github.com/ da maquina
 - Claude - https://claude.ai/ da maquina
 - Docker - https://www.docker.com/ da maquina ou rancher desktop


## Subindo o Banco de Dados
 - Entra pasta adventureworks
 - Executa o comando: docker compose up -d

 Isso subira o banco de dados com os dados do adventuresworks versao postgreSQL, o banco de dados é o seguinte:
    - Host: localhost
    - Port: 5432
    - User: postgres
    - Password: password


## Configuracao do Claude 
 - Entre na configuracao do claude desktop  ![](claude_1.png)
 - Escolha a opcao `Developer` ![](claude_2.png)
 - Clique em `Edit Config`
 - Abra o arquivo `claude_desktop_config.json` 
 e adicione a seguinte configuracao:
    ```json
    "mcpServers": {
        "dbhub-docker": {
        "command": "docker",
        "args": [
            "run",
            "-i",
            "--rm",
            "bytebase/dbhub",
            "--transport",
            "stdio",
            "--dsn",
            "postgres://postgres:postgres@host.docker.internal:5432/Adventureworks?sslmode=disable"
        ]
        }
    },
    ```
- seu arquivo deve ficar mais ou menos assim: ![](claud_3.png)

# Usando o Claude
* Inicie um novo chat e coloque o prompt abaixo para o claude:
``` 
todas as questões que vou fazer a partir de  agora são de negócio e para isso use o mcp dbhub para responde-las

```
![](claude_4.png)

(foguete decolando) Agora é só fazer as perguntas de negócio que o claude vai responder usando o banco de dados do adventuresworks, por exemplo:

- Liste os 10 produtos mais vendidos
- Crie um dashboard interativo de mapa com as vendas por regioes 



# ⚠️ Importante ⚠️: 
 - Contexto é tudo, sempre coloque o maximo de inforacoes que você puder para , isso vai ajudar a te dar respostas mais precisas e relevantes

# Usando copilot para analise de dados
 - Abra o Copilot 
 - Do lado esquerdo "Create Agent"
![alt text](copilot_1.png)
 - De nome e descreva o seu agente 
 - Coloque os dados do arquivo [prompt-copilot.md](prompt-copilot.md) em Instructions e clique em "Create"
 ![](copilot_2.png)
 - Clique em `Go to agent`
 - Clique no `+` e `Upload images and files` e envie os 3 arquivos de dados da pasta [arquivos-copilot](arquivos-copilot)
 - Agora é só fazer as perguntas de negócio que o copilot vai responder usando os arquivos que você enviou, por exemplo:
    - Qual a margem média por categoria?
    - Quais os 3 produtos mais caros e suas margens brutas?
    - Qual o valor total do estoque e qual categoria tem maior volume em estoque?

 - Agora é so interagir com o copilot