1. # Diagrama de Casos de Uso  

![Casos de uso](https://github.com/daikisuga/BICO/blob/main/CasosdeUsoBICO.png)  

# Tabela de Rastreabilidade   

| Requisitos  | Caso de Uso   |
| ------- | -------- |
| RF01 RF03    |  uc-01   |
| RF02 RF03    | uc-02    |
| RF05   | uc-03    |
| RF08   | uc-04    |
| RF09   | uc-05    |
| RF04 RF06 RF07   | uc-06    |
| RF14   | uc-07    |
| RF10 RF11   | uc-08    |
| RF15   | uc-09    |  

# Especificações
## UC-01
| Categoria | Descrição |
| --- | --- |
| Identificação | Se cadastrar |
| Função| Criar uma conta para o usuário para poder usar as funções do software |
| Atores| Prestadores de serviço e cliente |
| Pré-Condição| possuir um e-mail |
| Pós-Condição| Confirmar a realização de um cadastro, inserir informações no banco de dados |
| Fluxo Principal|  1. Selecionar a opção "criar cadastro" <br> 2. Inserir informações pessoais como e-mail, número de celular, endereço, criar uma senha e confirmar a senha inserida  <br> 3. Confirmar a abertura de conta no e-mail |
| Fluxo Alternativo| 1. Selecionar a opção "criar cadastro" <br> 2. Selecionar a opção "Continuar com conta Google" <br> 3. repetir o processo 3 do fluxo principal |
| Fluxo de Exceção| 1. inserir e-mail que já está em uso <br> 2. A senha é muito fácil |  

## UC-02
| Categoria | Descrição |
| --- | --- |
| Identificação | Fazer login no sistema |
| Função| Inserir os dados para acessar a conta e as funcionalidades do software |
| Atores| Cliente e prestadores de serviço |
| Pré-Condição| ter as informações cadastrados no banco de dados |
| Pós-Condição| Confirmar os dados e abrir a página principal do BICO |
| Fluxo Principal| Selecionar o botão Login e inserir o e-mail e a senha correta vinculada à conta |
| Fluxo Alternativo| Selecionar Continuar com conta Google, Inserir conta Google cadastrado no banco de dados |
| Fluxo de Exceção| Mostrar "informações inválidas" caso erre a senha ou um e-mail sem cadastro |  

## UC-03
| Categoria | Descrição |
| --- | --- |
| Identificação | Solicitar Serviço |
| Função| Permitir que o cliente consiga solicitar um serviço no aplicativo |
| Atores| Cliente |
| Pré-Condição| Estar Logado |
| Pós-Condição| Estar Logado |
| Fluxo Principal| 1- O cliente seleciona Anunciar no menu principal <br>2- O sistema mostra um menu para o cliente adicionar os dados da solicitação<br> 3- O cliente insere os dados relacionados ao serviço que esta solicitando <br>4- O cliente aperta Cadastrar<br> 5- O sistema mostra uma mensagem de sucesso e manda um e-mail para o cliente, detalhando o serviço listado |
| Fluxo Alternativo|  |
| Fluxo de Exceção| 1- O cliente selecionar Anunciar no menu principal <br>2- O cliente insere informações com caracteres não reconhecidos<br>3- O sistema mostra uma mensagem de erro|    

## UC-04
| Categoria | Descrição |
| --- | --- |
| Identificação | Aceitar um serviço |
| Função| Confirmar a aceitação de um serviço |
| Atores| Cliente e prestadores de serviço |
| Pré-Condição| Estar logado |
| Pós-Condição| Notificação para o cliente e prestador de serviço sobre a aceitação do serviço |
| Fluxo Principal| 1 - Entrar no aplicativo <br> 2 - Realizar Login ou cadastro <br> 3 - Ir para a página principal <br> 4 - Escolher algum tipo de serviço <br> 5 - Observar descrição do serviço <br> 6 - Aceitar o serviço |
| Fluxo Alternativo|  |
| Fluxo de Exceção| 1 - Entrar no aplicativo <br> 2 - Realizar Login ou cadastro <br> 3 - Ir para a página principal <br> 4 - Escolher algum tipo de serviço <br> 5 - Observar descrição do serviço <br> 6 - Aceitar o serviço <br> 6 - Serviço acaba de ser aceito por outra pessoa e impossibilitando o usuário de aceitar o serviço. |   

## UC-05
| Categoria | Descrição |
| --- | --- |
| Identificação | Avaliar |
| Função| Avaliar Perfis de Prestador de Serviços e Cliente |
| Atores| Prestador de Serviços, Cliente |
| Pré-Condição| Estar Logado, Ter o outro perfil em seu histórico |
| Pós-Condição| Nota do avaliado é atualizada |
| Fluxo Principal| 1- O Cliente e Prestador são pedidos para avaliar um ao outro no final do BICO|
| Fluxo Alternativo| 1- Cliente ou Prestador seleciona Bicos no menu principal<br>2- Cliente ou Prestador seleciona Histórico<br>3- O sistema mostra todos os BICOs onde o Cliente ou o Prestador fizeram parte<br>4- O Cliente ou Prestador seleciona o BICO onde o perfil que quer avaliar está<br>5- O sistema mostra mais detalhes sobre o BICO selecionado<br>6-O Cliente ou Prestador seleciona o perfil a ser avaliado<br>7- O sistema mostra mais detalhes sobre o perfil selecionado<br>8- O Cliente ou Prestador seleciona a opção avaliar<br>9- O sistema mostra a página de avaliação<br>10- O Cliente ou Prestador insere uma nota e comentário opcional|
| Fluxo de Exceção| 1- A nota dada é 0 estrelas|  

## UC-06
| Categoria | Descrição |
| --- | --- |
| Identificação | Visualizar serviços |
| Função|  |
| Atores|  |
| Pré-Condição|  |
| Pós-Condição|  |
| Fluxo Principal|  |
| Fluxo Alternativo|  |
| Fluxo de Exceção|  |  

## UC-07
| Categoria | Descrição |
| --- | --- |
| Identificação | Realizar denúncias |
| Função|  |
| Atores|  |
| Pré-Condição|  |
| Pós-Condição|  |
| Fluxo Principal|  |
| Fluxo Alternativo|  |
| Fluxo de Exceção|  |  

## UC-08
| Categoria | Descrição |
| --- | --- |
| Identificação | Visualizar histórico |
| Função|  |
| Atores|  |
| Pré-Condição|  |
| Pós-Condição|  |
| Fluxo Principal|  |
| Fluxo Alternativo|  |
| Fluxo de Exceção|  |  

## UC-09
| Categoria | Descrição |
| --- | --- |
| Identificação | Realizar pagamento |
| Função|  |
| Atores|  |
| Pré-Condição|  |
| Pós-Condição|  |
| Fluxo Principal|  |
| Fluxo Alternativo|  |
| Fluxo de Exceção|  |  

