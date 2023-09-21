## Atores
| Ator | Descrição |
|------------|-----------|
| Solicitante | ﾠO Solicitante é um usuário que possui um celular Android/iOS com pouca bateria e necessita carrega-lo, porém não possui um carregador disponível. Ele pode solicitar um um carregador através do aplicativo WeCharge, com possibilidade de cancelamento e visualização do seu histórico de solicitações. Em cada etapa notificações serão enviadas para ambos os lados. |
| Mutuante | ﾠO Mutuante é um usuário que possui um carregador Android/iOS e deseja ganhar dinheiro ou ajudar os outros enquanto está em posse de seu carregador. Ele cria sua conta de Mutuante e é notificado quando há uma solicitação de empréstimo para seu tipo de carregador nas proximidades, com possibilidade de cancelamento e visualização do seu histórico de empréstimos. Em cada etapa notificações serão enviadas para ambos os lados. |

## Casos de Uso
| Caso | Ator | Nome | Descrição |
|------|------|------|-----------|
| CSU 001 | Solicitante | Solicita um carregador | O Solicitante faz o pede um carregador de um modelo específico |
| CSU 002 | Solicitante | Determina um tempo para que tenha posse do carregador | O Solicitante determina quanto será o tempo de uso do empréstimo |
| CSU 003 | Mutuante | Aceita realizar o empréstimo do carregador | O Mutuante é notificado se tiver em posse o carregador específico e avalia se emprestará o carregador |
| CSU 004 | Solicitante | Realiza o pagamento pelo tempo pedido | O Solicitante realiza o pagamento mediante ao tempo de uso que especificou anteriormente |
| CSU 005 | WeCharge | Processa o pagamento |A Empresa avalia e aceita o pagamento |
| CSU 006 | WeCharge | Providencia um local de encontro | A Empresa envia o local de encontro mais próximo e viável para ambos os usuários |
| CSU 007 | Solicitante/Mutuante | Se dirige ao local de encontro | Ambos os usuários se dirigem ao local determinado pela empresa |
| CSU 008 | Mutuante | Aciona o timer | O Mutuante aciona o timer, função que será liberada quando ambos chegarem ao local destinado |
| CSU 009 | Solicitante | Utiliza o carregador até o final do timer | O Solicitante fica com a posse do carregador até o timer acabar |
| CSU 010 | WeCharge | Envia o pagamento pelos serviços | A Empresa envia o pagamento para o Mutuante ao fim do serviço |
| CSU 011 | Solicitante | Avalia o Mutuante | O Solicitante avalia o Mutuante com base em seu comportamento e carisma |
| CSU 012 | Mutuante | Avalia o Solicitante | O Mutuante avalia o Solicitante com base em seu comportamento e carisma |