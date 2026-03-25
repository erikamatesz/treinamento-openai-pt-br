# Treinamento Azure OpenAI

## Criando o recurso

1. Faça login no Azure: https://portal.azure.com/
2. Procure por **Azure OpenAI**.
3. Crie um novo recurso em **+ Create**.
4. Como vamos focar nos modelos da OpenAI, ao clicar em **+ Create**, selecione *Azure OpenAI*.
5. Na tela seguinte, você precisa escolher uma **Subscription** e um **Resource group**. Também precisa escolher outros detalhes como **Region**, **Name** e **Pricing tier**. Quando preencher tudo, clique em **Next**. 
6. Para POCs ou finalidade de estudo, podemos só ir clicando em **Next**, mas para projetos reais, é necessário configurar a parte de *Network* conforme necessidade.
7. Quando chegar em **Review + submit**, aguarde a validação e clique em **Create**.

## Fazendo o deploy dos modelos

1. Depois de criar seu recurso, acesse: https://portal.azure.com/
2. Na barra superior, você verá um menu dropdown que mostra todos os recursos criados. O seu recurso estará identificado pelo nome que você deu na criação e pela tag Azure OpenAI. Selecione no menu.
3. Você verá a página de configuração do recurso. No menu lateral, clique em **Deployments**. Essa opção aparece dentro da seção **Shared resources**.
4. Ao acessar essa opção, você verá o painel de **Model deployments**. Clique em **+ Deploy Model** para e em seguida **Deploy base model**.
5. Escolha o modelo no menu lateral e depois clique em **Confirm**.
6. Na tela seguinte, você pode renomear o deployment. Particularmente, prefiro manter o nome. Clique em **Deploy** e aguarde.

## Pegando as informações necessárias

1. Em **Deployments**, você consegue visualizar todos os modelos que foram implantados e estão acessíveis. Clique em um deles para ver as informações necessárias para o projeto.
2. Na tela seguinte, você obtém o endpoint, versão, nome do modelo, etc. além de exemplos de código com o SDK da OpenAI ou a versão do SDK Azure OpenAI. Pode ver o código para Python ou outras linguagens de programação. **Dica**: para a versão, veja o que está no exemplo de código.


