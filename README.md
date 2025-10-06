# # Como configurar o Databricks Assets Bundles com Azure Devops para CI/CD

 - Voce vai precisar de um **Azure DevOps** vinculado com sua conta Azure;
 
 - Voce vai precisar criar um **Azure Databricks** provisionado dentro da sua conta Azure;
 
 - Você vai precisar baixar desse repositorio o arquivo .zip **bundles** e o **notebooks** e importar dentro de um Repositório no seu Azure Databricks;
 
 - Primeiro abra seu Azure DevOps vá no seu projeto, depois em Repos e crie duas branch ex: **dev** e **main**
 
 - Vá em **Project Settings** dentro do seu projeto DevOps, depois em **Service Connections** e crie um New Service Connection. Ele vai ser do tipo **Azure Resource Manager**
 
 - No Service Connection que voce está criando no campo **Identity type** deixe App registration (automatic) em **Credential** deixe Workload idntity federation. Após isso em **Scope level** marque subscription, selecione a subscription, o grupo de recursos coloque um nome para **Service Connection Name** e em **Security** marque: Grant acess permission to all pipelines após isso **Save**.
 
 - O próximo passo é conceder essa **Service Connection** que voce criou dentro do Azure Databricks. Importante lembrar que uma Service Connection cria automaticamente um **App Registration** dentro do seu Azure Portal com as credenciais já tudo configuradas. Essa Service Connection através do seu App Registration permite o Azure DevOps autenticar e comunicar com Azure Databricks.
 
 - Abra seu Databricks e vá em **Settings**>**Identity and access**>**Service principal** então clique em **Add Service principal**. Clique em **Microsoft Entra ID managed** para criar sua service principal. Coloque o **Application (client) ID** do seu App registration que foi criado automatico pela sua Service Connection no primeiro campo. Depois coloque um nome para sua service principal. Eu aconselho colocar o nome: **sp_NomeDoSeuAppRegistrationCriadoAutmatico**

- Além disso garanta que esse App Registration seja adicionado como **Contributor** no IAM do Azure Databricks;

- Após isso o Azure Databricks vai conseguir comunicar com o Azure DevOps. Basta associar o Repos (dev ou main) no Repositorio do Databricks, importar os código de **bundles** e **notebooks** dentro desse repósitorio do Databricks edita-los conforme deseja.

- Ahh para o CI/CD funcionar do Azure DevOps com Azure Databricks é importante criar uma **Pipeline** no DevOps e apontar primeiramente pro arquivo *pipelines.yml* dentro de **bundles>azure-pipelines>pipeline.yml**
 
