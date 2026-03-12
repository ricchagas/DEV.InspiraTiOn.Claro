# DEV.InspiraTiOn.Claro

## Ferramentas base para apresentação 
 - Copilot - https://copilot.github.com/ da máquina
 - Claude - https://claude.ai/ da máquina
 - Docker - https://www.docker.com/ da máquina ou Rancher Desktop


## Subindo o Banco de Dados
 - Entre na pasta adventureworks
 - Execute o comando: docker compose up -d

 Isso subirá o banco de dados com os dados do Adventureworks versão PostgreSQL. As credenciais são:
- Host: _localhost_ ou _host.docker.internal_ (dependendo da sua configuração de Docker)
- Port: _5432_
- User: _postgres_
- Password: _postgres_


## Configuração do Claude 
 - Entre na configuração do Claude Desktop  
 ![](claude_1.png)
 - Escolha a opção `Developer`  
 ![](claude_2.png)
 - Clique em `Edit Config`
 - Abra o arquivo `claude_desktop_config.json` 
 e adicione a seguinte configuração:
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
- Seu arquivo deve ficar mais ou menos assim: ![](claud_3.png)

# Usando o Claude
* Inicie um novo chat e coloque o prompt abaixo para o Claude:
``` 
Todas as questões que vou fazer a partir de agora são de negócio; use o MCP DBHub para respondê-las.

```
![](claude_4.png)

🚀 Agora é só fazer as perguntas de negócio que o claude vai responder usando o banco de dados do adventuresworks, por exemplo:

- Liste os 10 produtos mais vendidos
- Crie um dashboard interativo de mapa com as vendas por regiões 

# Usando Copilot para análise de dados
 - Abra o Copilot 
 - No lado esquerdo, clique em "Create Agent"

 ![alt text](copilot_1.png)
 - Dê nome e descreva o seu agente 
 - Coloque os dados do arquivo [prompt-copilot.md](prompt-copilot.md) em Instructions e clique em "Create" 

![a](copilot_2.png)
 - Clique em `Go to agent`
 - Clique no `+`, escolha `Upload images and files` e envie os 3 arquivos de dados da pasta [arquivos-copilot](arquivos-copilot)
 - Agora é só fazer as perguntas de negócio que o Copilot vai responder usando os arquivos que você enviou, por exemplo:
    - Qual a margem média por categoria?
    - Quais os 3 produtos mais caros e suas margens brutas?
    - Qual o valor total do estoque e qual categoria tem maior volume em estoque?

 - 🚀 Agora é só interagir com o Copilot


# ⚠️ Importante ⚠️: 
 - Contexto é tudo: sempre coloque o máximo de informações que você puder, isso vai ajudar a fornecer respostas mais precisas e relevantes
 - Caso encontre erros, explique o que estava fazendo, copie e cole em outro chat e pergunte como resolver o problema, LLMs são boas nisso. 