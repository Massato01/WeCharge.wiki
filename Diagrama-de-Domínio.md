![DiagramaDominio](https://github.com/Massato01/WeCharge/assets/68063338/6a292511-018f-4801-af93-39dfadaee1bd)

## Dicionário de Domínio
### Solicitação
Atributos | Descrição
-- | --
ID_Solicitação | Identificador da solicitação
ID_Solicitante | Identificador do Solicitante
Status | Estado da solicitação: Aceita, Pendente ou Cancelada
Data | Data atual
Hora | Hora atual
Tempo de empréstimo | Tempo que o Solicitante registrou para ter posse do carregador
Tipo de carregador | Tipo de carregador que o Solicitante necessita
Localização_Solicitante | Localização atual do Solicitante

### Pagamento
Atributos | Descrição
-- | --
ID_Pagamento | Identificador do pagamento
ID_Solicitação | Identificador da solicitação
Status | Estado do pagamento: Aprovada, Reprovada ou Cancelada
Data | Data atual
Hora | Hora atual
Método de pagamento | Método que o Solicitante escolheu pagar
Valor | Valor que o Solicitante deve pagar, referente ao Tempo de empréstimo

### Solicitante
Atributos | Descrição
-- | --
ID_Solicitante | Identificador do Solicitante
Nome | Nome do Solicitante
Senha | Senha da conta do Solicitante
Telefone | Telefone do Solicitante
Email | Email do Solicitante
Localização_Solicitante | Localização atual do Solicitante

### Empréstimo
Atributos | Descrição
-- | --
ID_Empréstimo | Identificador do empréstimo
ID_Solicitação | Identificador da solicitação
ID_Mutuante | Identificador do Mutuante
Status | Estado do empréstimo: Aprovado, Em decorrência ou Cancelada
Data | Data atual
Hora | Hora atual
Tempo de empréstimo | Tempo que o Solicitante registrou para ter posse do carregador
Localização_Solicitante | Localização atual do Solicitante
Localização_Mutuante | Localização atual do Mutuante

### Mutuante
Atributos | Descrição
-- | --
ID_Mutuante | Identificador do Mutuante
Nome | Nome do Mutuante
Senha | Senha da conta do Mutuante
Telefone | Telefone do Mutuante
Email | Email do Mutuante
Localização_Mutuante | Localização atual do Mutuante
Carregadores disponíveis | Tipos de carregadores disponíveis para empréstimo
Conta bancária | Agência e Conta do Mutuante

### Recebimento
Atributos | Descrição
-- | --
ID_Mutuante | Identificador do Mutuante
ID_Pagamento | Identificador do pagamento
ID_Solicitação | Identificador da solicitação
Status | Estado do pagamento: Aprovada, Reprovada ou Cancelada
Data | Data atual
Hora | Hora atual
Valor | Valor que o Solicitante deve pagar, referente ao Tempo de empréstimo
Conta bancária | Agência e Conta do Mutuante

### Local de Encontro
Atributos | Descrição
-- | --
ID_Local | Identificador do local
ID_Empréstimo | Identificador do empréstimo
Status | Estado do empréstimo: Se encontraram, Não se encontraram, Cancelado
Data | Data atual
Hora | Hora atual
Localização mais próxima | Localização mais próxima entre a Localização_Solicitante e Localização_Mutuante
Tempo de empréstimo | Tempo que o Solicitante registrou para ter posse do carregador
Localização_Solicitante | Localização atual do Solicitante
Localização_Mutuante | Localização atual do Mutuante

### Avaliação
Atributos | Descrição
-- | --
ID_Avaliação | Identificador da avaliação
ID_Local | Identificador do local
ID_Empréstimo | Identificador do empréstimo
Data | Data atual
Hora | Hora atual
Avaliação do Solicitante | Localização do Solicitante referente ao comportamento do Mutuante e serviços da WeCharge
Avaliação do Mutuante | Localização do Mutuante referente ao comportamento do Solicitante e serviços da WeCharge
Localização mais próxima | Localização mais próxima entre a Localização_Solicitante e Localização_Mutuante