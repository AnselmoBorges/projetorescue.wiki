Nesse tópico vamos configurar as ferramentas necessárias para que possamos tanto gravar o nosso CSV no Storage Account para acesso se necessário e cadastrarmos a Plataforma de dados que vai ser a base de consulta e analise dos nossos dados, no caso o Azure Databricks.

Pra que isso ocorra precisamos das seguintes informações do lado da Azure:
* Um usuário de serviço para o Airflow no Azure AD
* Dar acesso ao usuário de serviço no Storage Account, mais especificamente ao container dados.
* Cadastrar esse usuário de serviço no Unity Catalog
* Criar um Token de acesso desse usuário no Databricks
* Cadastrar o Storage Account no Airflow
* Cadastrar o Databricks no Airflow

## Criando usuário de serviço:
Vamos criar esse usuário de serviço usando a opção App Registration no Portal Azure, para criar siga os passos abaixo:

Para criar um App Registration com nome `srv_airflow` no Azure, siga os seguintes passos:

1. Acesse o portal do Azure em https://portal.azure.com/.
2. Na barra de pesquisa, digite "App registrations" e selecione a opção "App registrations" nos resultados da pesquisa.
3. Clique em "New registration" na parte superior da página.
4. Na página "Register an application", digite "srv_airflow" no campo "Name".
5. Escolha o tipo de conta adequado. Por exemplo, se estiver criando um registro de aplicativo para uso interno, escolha "Single tenant".
6. Especifique a URI de redirecionamento, se necessário. Isso é usado para autenticação baseada em navegador e é opcional. Você pode deixar em branco para este exemplo.
7. Clique em "Register" para criar o registro do aplicativo.
8. Na página do registro do aplicativo, anote o valor do "Application (client) ID". Você precisará disso para configurar o Airflow.
9. Na seção "Certificates & secrets", crie um novo segredo clicando em "New client secret". Anote o valor do segredo criado.
10. Na seção "API permissions", clique em "Add a permission" e escolha a API apropriada para sua necessidade.
11. Selecione as permissões necessárias e clique em "Add permissions".
12. Na seção "Overview", anote o valor do "Directory (tenant) ID". Você precisará disso para configurar o Airflow.

Pronto! Agora você criou um App Registration com nome `srv_airflow` no Azure e configurou as permissões e segredos necessários. Lembre-se de manter o valor do "Application (client) ID", do segredo e do "Directory (tenant) ID" seguros e não compartilhá-los com outras pessoas.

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


