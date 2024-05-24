![Modelo de Domínio](https://github.com/daikisuga/BICO/blob/main/Modelo%20de%20Dom%C3%ADnio/image.png)


# Dicionário de Dados <br>

| Classe | Descrição |
| --- | --- |
| Cliente | - O cliente deve inserir o nome, e-mail e senha para ter acesso ao sistema  |
| Prestador de Trabalho | - O Prestador de trabalho deve inserir o nome, e-mail e senha para ter acesso ao sistema |
| BICO(Serviço) | - O sistema deve mostrar o nome do cliente que publicou o BICO, o tipo de serviço, descrição, região e pagamento proposto <br> - O cliente deve selecionar o tipo de serviço (Babá, Carpenteiro, entre outros) <br> - A descrição será preenchida com informações que o cliente achar relevantes para o trabalho <br> - A região será determinada pelo sistema ao extrair o endereço que o cliente inseriu quando foi feito o cadastro <br> - O pagamento é proposto pelo cliente, este valor pode ser negociado via chat com o prestador de serviço <br> - O prestador de serviço pode inserir o limite de distância máxima e o tipo de BICO que deseja fazer <br> - O sistema deve mostrar apenas os bicos relevantes para os prestadores de serviço que inseriram a distância máxima e o tipo de BICO que deseja realizar |
| Histórico | - O Sistema deve mostrar o histórico de serviços prestados para os prestadores de serviços e serviços solicitados para os clientes <br> - O sistema irá mostrar o bico realizado ou solicitado junto de suas especificações e a data que o BICO foi concluído |
| Denúncia | - O sistema deve permitir que o cliente ou prestador de serviço faça uma denúncia inserindo a razão e descrição do acontecido <br> - O sistema deve permitir o envio de imagens ou vídeos para melhor tomada de decisão em relação a denúncia <br> - O sistema deve banir a conta denunciada caso seja comprovada a legitimidade da denúncia|
| Avaliação | - Após a conclusão de um BICO, o sistema deve permitir que o cliente avalie o prestador de serviço e, também, que o prestador de serviço avalie o cliente <br> - A avaliação deve ser feita escolhendo a quantidade de uma a cinco estrelas <br> - O sistema deve permitir que o usuário faça um comentário em relação ao BICO |
| Pagamento | - O sistema deve mostrar duas opções de pagamento para o cliente: PIX ou cartão de crédito <br> - O cliente deve escolher a forma de pagamento |
| Pagamento(PIX) | - O sistema deve mostrar a página de pagamento(PIX) que exige as seguintes informações para serem preenchidas pelo cliente: <br> 'Nome do pagante' <br> 'Data de nascimento' <br> 'CPF' <br> 'Telefone' |
| Pagamento(Cartão de crédito) | - O sistema deve mostrar a página de pagamento(Cartão de crédito) que exige as seguintes informações para serem preenchidas pelo cliente: <br> 'Número do cartão' <br> 'Nome no cartão' <br> 'Data de vencimento' <br> 'CVC' |
