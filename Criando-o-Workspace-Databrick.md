## Vídeo do conteúdo 

## O que é o Databricks?
A Databricks desenvolve uma plataforma baseada na web para trabalhar com o Spark, que fornece [gerenciamento automatizado de cluster](https://pt.m.wikipedia.org/wiki/Gestor_de_cluster) e notebooks no estilo [IPython](https://pt.m.wikipedia.org/wiki/IPython)

Ele permite que com o uso do Hive (um banco de dados diferentão) e os arquivos armazenados no lake, permite que eu crie Grupos de databases e tabelas, Com base nos arquivos armazenados de diversos formatos no Lake. Esse uso visa integrar diversas fontes de dados realizando análises extremamente performáticas E com gerenciamento simples através de consultas sparkSQL ou Python.

## Como ele é dividido
O Databricks é dividido em duas camadas, a primeira delas é o chamado control plane, Que fica por total responsabilidade do fornecedor. Trata-se de uma interface web por onde gerencio aplicação, todo o controle de acesso E gerenciamento de funções é realizado por lá. Existe uma segunda camada chamada data Plan, essa é por nossa conta, nela configuro o local onde serão armazenados os dados e os clusters, que serão usados no processo computacional de análise dos dados.

O Databricks somente cobra pela segunda parte, mais especificamente pelo poder computacional. Existe também a cobrança pela licença a qual eu contrato, que pode ser standard ou premium, mas seriam somente essas as cobranças, ou seja, você paga pelo uso.

## Criando o Workspace Databricks no Azure
Para criar um Azure Databricks, siga os seguintes passos:

Acesse o portal do Azure em https://portal.azure.com/.
1. Clique em "Criar um recurso" na barra de navegação à esquerda.
2. Na página de criação de recursos, pesquise por "Databricks" na barra de pesquisa.
3. Selecione "Databricks Workspace" na lista de resultados e clique em "Criar".
4. Preencha as informações necessárias para criar o workspace do Databricks, como o nome, o grupo de recursos e a assinatura.
5. Em seguida, escolha a região em que o workspace será hospedado.
6. Escolha o plano de preços que melhor atenda às suas necessidades.
7. Configure as opções avançadas, como a rede virtual, se desejar.
8. Revise e confirme as configurações e, em seguida, clique em "Criar".

Depois de criar o workspace, você pode acessá-lo através do portal do Azure ou pelo URL que foi criado para o workspace. Em seguida, você pode criar clusters do Databricks, notebooks e outros recursos dentro do workspace para começar a trabalhar com o Databricks. Certifique-se de seguir as boas práticas de segurança, como a configuração de autenticação e controle de acesso apropriados, para garantir a segurança dos seus dados e recursos no Databricks.

