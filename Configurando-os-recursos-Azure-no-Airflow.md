Nesse tópico vamos configurar as ferramentas necessárias para que possamos tanto gravar o nosso CSV no Storage Account para acesso se necessário e cadastrarmos a Plataforma de dados que vai ser a base de consulta e analise dos nossos dados, no caso o Azure Databricks.

Pra que isso ocorra precisamos das seguintes informações do lado da Azure:
* Criar um SAS Token no Storage Account
* Cadastrar conexao com o blob storage no Airflow
* Criar um Token de acesso desse usuário no Databricks
* Cadastrar o Storage Account no Airflow
* Cadastrar o Databricks no Airflow

## Criando um SAS Token no Storage Account:
Para criar um SAS Token para um Storage Account Azure de nome `projetorescue`, siga os seguintes passos:

1. Acesse o portal do Azure em https://portal.azure.com.
2. Selecione o seu Storage Account `projetorescue`.
3. Na barra de navegação à esquerda, clique em "Shared access signature".
4. Defina as opções de tempo e permissões para o SAS Token. Por exemplo:
   - Defina a duração do token no campo "Start time" e "Expiration time", deixe um tempo de uma semana por exemplo.
   - Selecione as permissões necessárias somente em "Allowed resource types", coloque service, container e object, de resto tá tudo certo por padrao pro que vamos usar. Essas permissoes nos darao acesso no nivel de blob, container e acesso aos objetos do container.
5. Clique em "Generate SAS and connection string".

Nós vamos usar os 2 parametros da imagem abaixo, copie em algum bloco de notas pois vamos usar no Airflow:
![SAS Token](https://github.com/AnselmoBorges/projetorescue/blob/main/imagens/sas_token.png)

## Configurando Blob Storage no Airflow:
No nosso caso vamos configurar apenas usando esse SAS Token gerado, o ideal mesmo seria criar um user de servico, mas para fins didáticos vamos nesse metódo mais simples. Seguem os dados abaixo que vamos precisar:
1. Para logar no Airflow acesse o endereço: `http://localhost:8080/connection/add`, logue com o usuário e senha padrão (admin/admin) e esse link já te leva direto para a criação de uma nova conexão, caso vá pra home, no menu roxo lá de cima clique em `Admin` e depois `Connections`.
2. Agora vamos criar a conexão com os itens:
* **Connection Id:** Como já esta configurado no script python, se atente a usar esse mesmo nome, o nome da conexão vai ser `dados_rescue`.
* **Connection Type:** Escolha `Azure Blob Storage`
* **Description:** Coloque `Area do Storage Account para armazenamento de dados`
* **Account Name (Active Directory Auth):** Coloque o endereço https do Blob Storage `https://projetorescue.blob.core.windows.net/`
* **Blob Storage Connection String (optional):** Coloque o connection string que copiamos na geração da chave SAS.
* **SAS Token (optional):** O SAS token mesmo.
3. Clique em Test e veja se rolou uma mensagem verdinha lá em cima, lembrando que os outros parâmetros pode deixar em branco mesmo.
4. Salve a conexão.



## Criando um token de acesso no Databricks com o user de serviço criado:
Para criar um usuário de serviço e token no Azure Databricks para ter acesso a esse Databricks via Airflow, siga os seguintes passos:

1. Faça login no portal do Azure em https://portal.azure.com.
2. Navegue até o seu workspace do Databricks e selecione-o.
3. Clique na guia "Users" na barra de navegação do lado esquerdo.
4. Clique em "Add" e selecione "User" no menu suspenso.
5. Digite o nome do usuário de serviço e o endereço de e-mail associado.
6. Selecione as funções adequadas para o usuário de serviço, como "Admin" ou "Contributor".
7. Clique em "Create User" para criar o usuário de serviço.
8. Clique no nome do usuário de serviço recém-criado e, em seguida, na guia "Access Tokens".
9. Clique em "Generate New Token" e dê um nome ao token.
10. Anote o valor do token gerado.

Agora, você pode usar o usuário de serviço e o token para autenticar o Airflow com o Azure Databricks. 


