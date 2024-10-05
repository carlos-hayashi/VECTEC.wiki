## Edson Luiz Cardoso Ohira: Cancelar Reserva (Hóspede)

<details>
<summary>Caso de Uso: Cancelar Reserva (Hóspede)</summary> 

| **Identificador** | UC001 |
|-------------------|-------|
| **Nome**          | Cancelar Reserva (Hóspede) |
| **Atores**        | Hóspede |
| **Sumário**       | Este caso de uso permite que o hóspede cancele uma reserva confirmada antes da data de check-in. O hóspede pode acessar suas reservas e selecionar qual deseja cancelar. |
| **Complexidade**  | Média. O caso de uso envolve verificações de status da reserva, autenticação do hóspede e notificação do anfitrião. |
| **Regras de Negócio** | - O hóspede pode cancelar a reserva até 48 horas antes do check-in sem penalidades. <br>- Se o cancelamento for feito entre 48 e 24 horas antes do check-in, uma taxa de 20% do valor total da reserva será aplicada. <br>- Cancelamentos realizados com menos de 24 horas de antecedência resultam na perda total do valor da reserva. <br>- A notificação ao anfitrião deve ocorrer imediatamente após o cancelamento ser confirmado. |
| **Pré-condições** | - O hóspede deve ter uma reserva confirmada na plataforma. <br>- O hóspede deve estar autenticado no sistema (logado em sua conta). <br>- O hóspede deve ter acesso à internet para realizar o cancelamento. |
| **Pós-condição**  | - A reserva é atualizada para o status "Cancelada" no sistema. <br>- O hóspede recebe uma confirmação do cancelamento, incluindo informações sobre qualquer penalidade aplicada, se houver. <br>- O anfitrião é notificado sobre o cancelamento, permitindo que ele atualize a disponibilidade de sua propriedade. |
| **Pontos de Inclusão** | - |
| **Pontos de Extensão** | - |

</details>

<details>
<summary>Fluxo Principal:</summary>

| **Ações do Ator**                                                | **Ações do Sistema**                                             |
|------------------------------------------------------------------|-----------------------------------------------------------------|
| 1. O hóspede faz login na plataforma.                           | 2. O sistema autentica o hóspede e exibe a página inicial.    |
| 3. O hóspede navega até a seção "Minhas Reservas".             | 4. O sistema exibe a lista de reservas do hóspede.             |
| 5. O hóspede seleciona a reserva que deseja cancelar.           | 6. O sistema exibe os detalhes da reserva selecionada, incluindo as informações de cancelamento. |
| 7. O hóspede clica no botão "Cancelar Reserva".                 | 8. O sistema verifica se o cancelamento é permitido com base nas regras de negócio. |
| 9. O hóspede confirma o cancelamento na mensagem de aviso.      | 10. O sistema processa o cancelamento e atualiza o status da reserva para "Cancelada". |
| 11. O sistema aplica penalidades, se houver, e calcula o reembolso. | 12. O sistema notifica o hóspede sobre a confirmação do cancelamento e qualquer penalidade aplicada. |
| 13. O sistema envia uma notificação ao anfitrião sobre o cancelamento. | 14. O anfitrião recebe a notificação do sistema sobre a reserva cancelada. |
| 15. O hóspede pode retornar à página inicial ou visualizar outras reservas. | 16. O sistema exibe a página inicial ou a lista de reservas atualizada do hóspede. |
| 17. O hóspede faz logout da plataforma.                         | 18. O sistema encerra a sessão do hóspede.                     |

</details>

<details>
<summary>Fluxos alternativos:</summary>
<details>
<summary>Fluxo Alternativo 1 – Cancelamento não permitido</summary>

| **Ações do Ator**                                                | **Ações do Sistema**                                             |
|------------------------------------------------------------------|-----------------------------------------------------------------|
| 1. O hóspede tenta cancelar uma reserva.                        | 2. O sistema verifica se o cancelamento é permitido.           |
| 3. O sistema determina que o cancelamento não é permitido (por exemplo, porque o hóspede está tentando cancelar a reserva menos de 24 horas antes do check-in). | 4. O sistema exibe uma mensagem de erro informando que o cancelamento não é permitido e explica as regras de cancelamento. |


</details>

<details>
<summary>Fluxo Alternativo 2 – Cancelamento com penalidade</summary>

| **Ações do Ator**                                                | **Ações do Sistema**                                             |
|------------------------------------------------------------------|-----------------------------------------------------------------|
| 1. O hóspede tenta cancelar uma reserva.                        | 2. O sistema verifica as regras de cancelamento.               |
| 3. O sistema determina que o cancelamento pode ocorrer, mas com uma penalidade (por exemplo, entre 48 e 24 horas antes do check-in). | 4. O sistema apresenta uma mensagem ao hóspede informando sobre a penalidade que será aplicada. |
| 5. O hóspede confirma o cancelamento.                           | 6. O sistema processa o cancelamento, aplica a penalidade e calcula o reembolso. |


</details>

<details>
<summary>Fluxo Alternativo 3 – Erro no sistema</summary>

| **Ações do Ator**                                          | **Ações do Sistema**                                         |
|------------------------------------------------------------|-------------------------------------------------------------|
| 1. O hóspede tenta cancelar uma reserva.                  | 2. O sistema inicia o processo de cancelamento.            |
| 3. O sistema encontra um erro.                             | 4. O sistema exibe uma mensagem de erro informando que não foi possível processar o cancelamento no momento. |


</details>


</details>


<details>
<summary>Fluxos de exceção:</summary>
<details>
<summary>Fluxo de Exceção 1 - Hóspede não autenticado</summary>

| **Ações do Ator**                                          | **Ações do Sistema**                                         |
|------------------------------------------------------------|-------------------------------------------------------------|
| 1. O hóspede tenta acessar suas reservas sem estar autenticado. | 2. O sistema detecta que o hóspede não está logado.       |
| 3. O hóspede é redirecionado para a página de login.     | 4. O sistema exibe a mensagem solicitando autenticação.    |


</details>

<details>
<summary>Fluxo de Exceção 2 - Reserva não encontrada</summary>

| **Ações do Ator**                                         | **Ações do Sistema**                                       |
|-----------------------------------------------------------|-----------------------------------------------------------|
| 1. O hóspede tenta cancelar uma reserva.                 | 2. O sistema tenta localizar a reserva na base de dados.  |
| 3. O sistema não encontra a reserva.                     | 4. O sistema exibe uma mensagem informando que a reserva não foi encontrada. |


</details>

<details>
<summary>Fluxo de Exceção 3 - Falha de comunicação com o servidor</summary>

| **Ações do Ator**                                         | **Ações do Sistema**                                       |
|-----------------------------------------------------------|-----------------------------------------------------------|
| 1. O hóspede tenta cancelar uma reserva.                 | 2. O sistema inicia o processo de cancelamento.           |
| 3. O sistema enfrenta uma falha de comunicação com o servidor. | 4. O sistema exibe uma mensagem de erro informando que a operação não pôde ser concluída. |


</details>


</details>


<details>
<summary>Regras de Negócio Casos de Uso:</summary>

| **Número** | **Regra de Negócio**                                                                                                                                           |
|------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| RN1        | O hóspede pode cancelar uma reserva sem penalidades até 48 horas antes da data de check-in.                                                                  |
| RN2        | Se o cancelamento ocorrer entre 48 e 24 horas antes do check-in, uma taxa de 20% do valor total da reserva será aplicada.                                   |
| RN3        | Cancelamentos realizados com menos de 24 horas de antecedência resultam na perda total do valor da reserva, sem reembolso.                                   |
| RN4        | O sistema deve notificar o anfitrião imediatamente após a confirmação do cancelamento da reserva pelo hóspede.                                               |
| RN5        | O hóspede deve estar autenticado para cancelar uma reserva.                                                                                                   |
| RN6        | O sistema deve exibir a política de cancelamento aplicável ao hóspede antes de confirmar o cancelamento.                                                     |
| RN7        | O hóspede deve receber um e-mail de confirmação detalhando o cancelamento e quaisquer penalidades aplicáveis.                                                |
| RN8        | O sistema deve permitir que o hóspede visualize suas reservas ativas antes de iniciar o processo de cancelamento.                                           |
| RN9        | O cancelamento de uma reserva deve atualizar automaticamente a disponibilidade da propriedade no sistema do anfitrião.                                       |
| RN10       | Se o hóspede tentar cancelar uma reserva não encontrada, o sistema deve informar que a reserva não existe e não deve permitir o cancelamento.                |


</details>

***

## Vitor Tibães Santos: Reservar acomodação

<details>
<summary>Caso de Uso – Reservar acomodação</summary> 

| **Campo**            | **Descrição**                                                                                                                                                 |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**     | UC002                                                                                                                                                      |
| **Nome**             | Reservar acomodação                                                                                                                                       |
| **Atores**           | Hóspede.                                                                                                                                                  |
| **Sumário**          | Neste caso de uso, o hóspede coloca as informações sobre os dias que ficará hospedado e realiza a sua reserva.                                            |
| **Complexidade**     | Média, pois é onde o hóspede vai selecionar as datas, acomodação, quantidade de pessoas, faz o pagamento e recebe a confirmação.                          |
| **Regras de Negócio**| Conexão com internet, quantidade de hóspedes, Código postal do usuário, data de check-in, data de check-out.                                               |
| **Pré-condições**    | Estar afiliado, estar logado, acesso à internet, imóveis disponíveis e aceite de termos e condições                                                                                                         |
| **Pós-condição**     | Efetuar pagamento, usuário efetuou a reserva, atualização de status de imóvel “reservado”, envio de confirmação para proprietário e hóspede, registo de reserva no sistema                                                                                                            |
| **Pontos de Inclusão**| Sem ponto de inclusão.                                                                                                                                   |
| **Pontos de Extensão**| Sem ponto de extensão.                                                                                                                                   |
  
</details>

<details>
<summary>Fluxo Principal:</summary>

| **Fluxo Principal**  |                                                                                                                                                        |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Ações do Ator**    | **Ações do Sistema**                                                                                                                                  |
| 1. O hóspede faz uma busca por acomodações disponíveis. | 2. O sistema exibe uma lista de acomodações que correspondem aos critérios de busca, verificando a disponibilidade das datas no banco de dados. |
| 3. O hóspede escolhe uma acomodação. | 4. O sistema exibe a tela de detalhes da acomodação, incluindo: preço, capacidade máxima, políticas do imóvel, datas disponíveis, fotos e avaliações. |
| 5. O hóspede escolhe datas de check-in e de check-out. | 6. O sistema verifica se as datas selecionadas estão disponíveis no calendário da acomodação. Caso não estejam, o sistema exibe uma mensagem de erro ou sugere outras datas. |
| 7. O hóspede adiciona a quantidade de pessoas que ficarão na acomodação. | 8. O sistema verifica se o número de pessoas é compatível com o limite permitido para aquela acomodação. Se exceder o limite, o sistema exibe uma mensagem de erro solicitando ajustes. |
| 9. O hóspede clica em reservar. | 10. O sistema direciona o hóspede para uma página de revisão de informações, incluindo: datas de check-in e check-out, quantidade de hóspedes, valor total da reserva (incluindo taxas e impostos), e dados do hóspede. |
| 11. O hóspede confirma suas informações e escolhe o meio de pagamento. | 12. O sistema processa o pagamento, verificando a validade do cartão ou método escolhido. Se aprovado, o sistema prossegue; caso contrário, exibe uma mensagem de erro. |
| 13. O sistema solicita a confirmação do anfitrião. | 14. O anfitrião recebe um aviso com as informações da reserva (datas, quantidade de hóspedes, etc.) e pode confirmar ou recusar a solicitação. Se confirmado, o sistema bloqueia as datas no calendário. Caso seja recusado, o sistema informa ao hóspede. |
| 15. O sistema envia a confirmação ao hóspede. | 16. O sistema envia um e-mail/aviso ao hóspede com a confirmação da reserva, detalhes da estadia, e informações de contato do anfitrião. As datas são bloqueadas no calendário e o status da reserva é atualizado para "confirmada". |



</details>

<details>
<summary>Fluxos alternativos:</summary>
<details>
<summary>Fluxo Alternativo – Passo 3 – Data não disponível para reserva.</summary>

| **Ações do Ator**                                                   | **Ações do Sistema**                                                                            |
|---------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| 1. No Passo 3, a acomodação não está disponível para a data selecionada. | 2. O sistema informa que a data não está disponível, solicitando outra data para o hóspede e impossibilitando a reserva. |

</details>

<details>
<summary>Fluxo Alternativo – Passo 5 – Quantidade de pessoas não disponível para reserva.</summary>

| **Ações do Ator**                                                               | **Ações do Sistema**                                                                            |
|-------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| 1. A quantidade de pessoas não é permitida pela hospedagem.                      | 2. O sistema informa que a quantidade de pessoas não é permitida, impossibilitando a reserva. |

</details>

</details>


<details>
<summary>Fluxos de exceção:</summary>
<details>
<summary>Fluxo de Exceção: Passo 9 - Dados inválidos</summary>

| **Ações do Ator**                                       | **Ações do Sistema**                                                                    |
|---------------------------------------------------------|----------------------------------------------------------------------------------------|
| 1. Dados de cadastro inválidos                          | 2. O sistema solicita a correção dos dados inválidos antes de prosseguir com o processo de reserva. |
| 3. Problema de Conectividade ou Falha no Sistema       | 4. O sistema exibe uma mensagem de erro informando para tentar novamente mais tarde.  |
| 5. Acomodação indisponível                               | 6. O sistema avisa o hóspede que a acomodação não está mais disponível.              |

</details>
</details>


<details>
<summary>Regras de Negócio Casos de Uso:</summary>

| **Número** | **Regra de Negócio**                                                                                   |
|------------|-------------------------------------------------------------------------------------------------------|
| RN1        | É necessário que o hóspede tenha acesso à internet para conseguir fazer a reserva.                  |
| RN2        | O hóspede não pode se hospedar com uma quantidade de pessoas maior que a que é pré-definida pelo anfitrião. |
| RN3        | Código postal do usuário.                                                                             |
| RN4        | O hóspede deve se hospedar em datas que a hospedagem está disponível.                                |

</details>


***

## Vinícius Oliveira Piccazzio: Aprovar reservas

<details>
<summary>Caso de Uso: Aprovar reservas</summary> 

| **Identificador**  | UC04                                                                                                          |
|--------------------|--------------------------------------------------------------------------------------------------------------|
| **Nome**           | Aprovar Reservas                                                                                             |
| **Atores**         | Anfitrião, Hóspede e Sistema de Pagamento                                                                    |
| **Sumário**        | O anfitrião avalia e aprova ou rejeita uma solicitação de reserva enviada pelo hóspede. O sistema verifica as informações da reserva, atualiza o status e notifica o hóspede. Em caso de aprovação, o sistema de pagamento pode ser acionado para processar a transação, se aplicável. |
| **Complexidade**   | Média                                                                                                        |
| **Descrição**      | Este caso de uso envolve a interação de três atores principais: o anfitrião, o hóspede e o sistema de pagamento. Ele também inclui validações importantes, como a verificação da disponibilidade do imóvel e o cumprimento de regras de negócio, além de lidar com possíveis fluxos de exceção, como reservas expiradas ou imóveis indisponíveis. |
| **Regras de Negócio** | 1. Exclusividade de Aprovação: Apenas o anfitrião tem permissão para aprovar ou rejeitar reservas. <br> 2. Verificação de Disponibilidade: A reserva só pode ser aprovada se o imóvel estiver disponível para o período solicitado. <br> 3. Limite de Tempo para Aprovação: A solicitação de reserva deve ser respondida em até 24 ou 48 horas. Caso contrário, a reserva é automaticamente rejeitada. <br> 4. Sistema de Notificação: O sistema deve notificar automaticamente o hóspede sobre o status da reserva (aprovada ou rejeitada) via e-mail ou notificação no aplicativo. <br> 5. Pagamento Antecipado: Em certos casos, a reserva só é confirmada após a aprovação do pagamento (quando aplicável). <br> 6. Políticas de Cancelamento: Após a aprovação, as políticas de cancelamento aplicáveis devem ser destacadas para ambas as partes. |
| **Pré-condições**  | 1. O hóspede já enviou uma solicitação de reserva com todos os dados necessários (datas, número de hóspedes, informações de pagamento, etc.). <br> 2. O imóvel deve estar disponível para as datas solicitadas. <br> 3. O anfitrião deve estar autenticado e ter permissão de gestão sobre o imóvel. <br> 4. O sistema de notificação e pagamento deve estar operacional. |
| **Pós-condições**  | 1. A solicitação de reserva tem seu status atualizado (aprovada ou rejeitada). <br> 2. O hóspede é notificado sobre a decisão do anfitrião. <br> 3. Se a reserva for aprovada, o sistema de pagamento pode processar a transação de acordo com as políticas da plataforma. <br> 4. O calendário do imóvel é atualizado para refletir as datas reservadas. <br> 5. A reserva é vinculada às políticas de cancelamento e ao contrato do imóvel. |
| **Pontos de Inclusão** | -                                                                                                         |
| **Pontos de Extensão** | -                                                                                                         |

  
</details>

<details>
<summary>Fluxo Principal:</summary>

| **Ações do Ator** | **Ações do Sistema** |
|------------------|----------------------|
| 1. O Anfitrião acessa o sistema e faz login com suas credenciais. | 2. O sistema valida as credenciais e exibe o painel do anfitrião. |
| 3. O Anfitrião navega até a seção de "Solicitações de Reserva Pendentes". | 4. O sistema exibe a lista de todas as solicitações de reserva pendentes. |
| 5. O Anfitrião seleciona a solicitação de reserva que deseja revisar. | 6. O sistema exibe os detalhes da solicitação, incluindo datas, número de hóspedes, e dados do hóspede. |
| 7. O Anfitrião revisa as informações da reserva e clica em "Aprovar". | 8. O sistema verifica a disponibilidade do imóvel nas datas solicitadas. |
| 9. O Anfitrião confirma a aprovação da reserva. | 10. O sistema atualiza o status da reserva para "Aprovada". |
| 11. O Anfitrião opta por comunicar-se com o hóspede, se necessário. | 12. O sistema envia uma notificação ao hóspede informando que a reserva foi aprovada. |
| 13. O Anfitrião verifica se o pagamento foi processado (se aplicável). | 14. O sistema de pagamento é acionado para processar a transação (se aplicável). |
| 15. O Anfitrião finaliza o processo e retorna ao painel. | 16. O sistema atualiza o calendário do imóvel com as datas da reserva aprovada. |

</details>

<details>
<summary>Fluxos alternativos:</summary>
<details>
<summary>Fluxo Alternativo 1 – Imóvel Indisponível</summary>

| **Ações do Ator** | **Ações do Sistema** |
|------------------|----------------------|
| 4. No Passo 4, o Anfitrião seleciona a solicitação de reserva. | 5. O sistema verifica que o imóvel já está reservado para o período solicitado. |
| 6. O Anfitrião recebe uma notificação de que o imóvel está indisponível nas datas desejadas. | 7. O sistema sugere ao anfitrião comunicar-se com o hóspede para ajustar as datas ou rejeitar a solicitação. |

</details>

<details>
<summary>Fluxo Alternativo 2 – Solicitação Expirada</summary>

| **Ações do Ator** | **Ações do Sistema** |
|------------------|----------------------|
| 4. No Passo 4, o Anfitrião não interage com a solicitação de reserva dentro do prazo limite (ex: 24 ou 48 horas). | 5. O sistema identifica que o prazo para aprovação expirou. |
| 6. O Anfitrião tenta acessar a solicitação após o prazo limite. | 7. O sistema rejeita automaticamente a solicitação e notifica o hóspede que a reserva foi expirada. |


</details>

</details>


<details>
<summary>Fluxos de exceção:</summary>
<details>
<summary>Fluxo de Exceção 1: Falha no Sistema de Pagamento</summary>

| **Ações do Ator** | **Ações do Sistema** |
|------------------|----------------------|
| 2. O Anfitrião aprova a reserva e o sistema tenta processar o pagamento. | 3. O sistema detecta uma falha ao processar o pagamento, como cartão de crédito inválido ou erro de rede. |
| 4. O Anfitrião é notificado do erro e precisa tentar aprovar novamente ou solicitar ao hóspede um novo método de pagamento. | 5. O sistema exibe a opção de reprocessar o pagamento ou rejeitar a reserva. |


</details>

<details>
<summary>Fluxo de Exceção 2: Falha na Conexão com o Servidor</summary>

| **Ações do Ator** | **Ações do Sistema** |
|------------------|----------------------|
| 2. O Anfitrião tenta aprovar a reserva, mas sua conexão com o sistema é interrompida. | 3. O sistema não consegue registrar a ação de aprovação e a reserva não é atualizada. |
| 4. O Anfitrião recebe uma mensagem de erro indicando a falha de comunicação. | 5. O sistema mantém o status da reserva como "pendente" e solicita que o anfitrião tente novamente após a conexão ser restabelecida. |


</details>

</details>


<details>
<summary>Regras de Negócio Casos de Uso:</summary>

| **Número** | **Regra de Negócio** |
|------------|----------------------|
| **RN1** | Aprovação Exclusiva de Anfitriões: Somente anfitriões autenticados podem aprovar ou rejeitar reservas para seus imóveis. |
| **RN2** | Verificação de Disponibilidade: O sistema deve verificar automaticamente se o imóvel está disponível nas datas solicitadas antes de permitir a aprovação da reserva. |
| **RN3** | Prazo para Resposta: O anfitrião deve aprovar ou rejeitar uma solicitação dentro de um prazo predefinido (24 ou 48 horas). Após esse período, a reserva é automaticamente rejeitada. |
| **RN4** | Notificação ao Hóspede: O sistema deve notificar automaticamente o hóspede sobre a aprovação ou rejeição da reserva. |
| **RN5** | Condições de Pagamento: A aprovação da reserva pode estar condicionada ao processamento bem-sucedido do pagamento, se aplicável. |
| **RN6** | Limitações de Capacidade e Multirreserva: O número de hóspedes deve respeitar a capacidade do imóvel, e o sistema deve impedir a aprovação de reservas conflitantes para o mesmo período. |
| **RN7** | Política de Cancelamento e Alterações: Após a aprovação, as políticas de cancelamento devem ser claramente comunicadas e quaisquer alterações à reserva devem ser acordadas entre anfitrião e hóspede. |


</details>


***

## Carlos Eduardo Hayashi: Publicar Propriedade

<details>
<summary>Caso de Uso: Publicar propriedade </summary> 


| **Campo**            | **Descrição**                                                                                                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**     | UC01                                                                                                                                                                                                          |
| **Nome**             | Publicar propriedade.                                                                                                                                                                                          |
| **Atores**           | Anfitrião.                                                                                                                                                                   |
| **Sumário**          | O anfitrião navega até a seção de gerenciamento de propriedades e inicia o processo de publicação de uma nova propriedade. Durante este processo, ele insere informações necessárias, como descrição, fotos, preços e regras da casa. Após a conclusão da publicação, a propriedade cadastrada se torna disponível para hóspedes em potencial na plataforma.                                   |
| **Complexidade**     | Média, Por envolver diversas etapas na hora da publicação da propriedade, como a inserção de detalhes, upload de fotos, definição de preços e definição das regras da casa.        |
| **Regras de Negócio**| • O anfitrião deve ter uma conta verificada. <br> • As informações fornecidas com relação a propriedade a ser pulicada devem ser verdadeiras e precisas. <br> • O anfitrião deve possuir os direitos legais da residência ou ter uma permissão por escrito e registrada do proprietário. <br> • A propriedade deve apresentar boas condições para uma hospedagem. |
| **Pré-condições**    | • O usuário deve estar logado e afiliado como anfitrião. <br> • O anfitrião deve estar de acordo com as normas em relação a publicação de uma propriedade. <br> • O anfitrião deve ter acesso à internet.                                                                                                                                |
| **Pós-condição**     | • O status da publicação é retornado para o usuário, se foi cadastrado com sucesso ou não. <br> • A propriedade se torna visível em buscas realizadas por hospedes. <br> • A propriedade é exibida na lista de propriedades cadastrada pelo usuário. |
| **Pontos de Inclusão** | Não possui.                                                                                                                                                                                                   |
| **Pontos de Extensão** | Não possui.                                                                                                                                                                                                   |
  
</details>

<details>
<summary>Fluxo Principal:</summary>

| **Ações do Ator**                                                                                                               | **Ações do Sistema**                                                                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. O anfitrião realiza login na plataforma. | 2. O sistema realiza a validação do login e senha fornecidos pelo anfitrião.                                                  |
| 3. O anfitrião acessa o menu do gerenciamento de propriedades.                                                                                           | 4. O sistema retorna uma lista contendo as propriedades.                                    |
| 5. O anfitrião clica em “Adicionar”. | 6. O sistema retorna o formulário contendo as informações necessárias para a publicação.                                                                                     |
| 7. O anfitrião insere as informações obrigatórias (descrição, fotos, preços e regras) e, se desejar, informações adicionais.                                                                    | 8. O sistema realiza a validação das informações informadas, como o tamanho das fotos inseridas. |
| 9. Com as validações das informações realizadas, o anfitrião clica em “Publicar”.                                                                                                                                                                                      | 10. O sistema exibe para o anfitrião, as informações inseridas e pede sua confirmação. |
| 11. O anfitrião clica em “Confirmar”.                                                                                                                                                                                      | 12. O sistema publica a propriedade e notifica o usuário que a publicação foi realiza com sucesso. |
| 13. O anfitrião é redirecionado para a lista de suas propriedades publicadas.  
</details>

<details>
<summary>Fluxos alternativos:</summary>
<details>
<summary>Fluxo Alternativo – Passo 1 - Erro ao realizar Login</summary>

| **Ações do Ator**                                                                                                           | **Ações do Sistema**                                                                                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. No passo 1, o anfitrião informa credenciais incorretas.                               | 2. O sistema exibe uma mensagem de erro, informando que as credencias estão incorretas e solicita uma nova tentativa de login |
| 3. O anfitrião informa novamente suas credenciais tenta novamente.                                | 4. O sistema realiza uma contagem de 3 tentativas de login. Após as 3 tentativas, o acesso é bloqueado temporariamente e o anfitrião é solicitado a recuperar a senha. |
| 5. O anfitrião redefine sua senha e informa suas credencias com a senha nova.                                                    | 6. Caso as credenciais informadas sejam corretas na nova tentativa, retorna para o fluxo principal, caso as credencias continuarem incorretas, o sistema exibe novamente a mensagem de erro. |

</details>

<details>
<summary>Fluxo Alternativo – Passo 7 – Erro nas informações inseridas</summary>

| **Ações do Ator**                                                                                                           | **Ações do Sistema**                                                                                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 7. No passo 7, o anfitrião tenta publicar a propriedade.                                | 8. O sistema realiza a validação das informações, identifica erro nos campos, como informações obrigatórias não preenchidas, e retorna para o anfitrião, o erro em questão.  |
| 9. O anfitrião corrige os campos que apresentam erros e tenta publicar novamente.                                                     | 10. Caso os campos estejam todos corretos, é retornado para o fluxo principal, caso contrário é exibido os campos que permanecem incorretos.  |

</details>

<details>
<summary>Fluxo Alternativo – Passo 11 – Cancelamento do Processo </summary>

| **Ações do Ator**                                                                                                           | **Ações do Sistema**                                                                                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 11. No passo 11, caso o anfitrião clique em “Cancelar”.                                 | 12. O sistema retorna ao menu de gerenciamento de propriedades sem realizar a publicação da propriedade.   |

</details>

</details>


<details>
<summary>Fluxos de exceção:</summary>
<details>
<summary>Fluxo de Exceção: Passo 3 – Sem conexão com a internet</summary>

| **Ações do Ator**                                                                                           | **Ações do Sistema**                                                                                                                         |
|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 3. No passo 3, quando o anfitrião acessa o gerenciamento de propriedades.               | 4. O sistema detecta que não há conexão com a internet.  |
| | 5. Como não há conexão com a internet, a lista de propriedades é retornada como vazia e o sistema pede para o anfitrião tentar novamente.                                           |                                                                                                                                             |
</details>

<details>
<summary>Fluxo de Exceção – Passo 11 – Falha no Sistema</summary>

| **Ações do Ator**                                                                                                           | **Ações do Sistema**                                                                                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 11. No passo 11, quando o anfitrião clica em “Confirmar” para adicionar uma propriedade. | 12. O sistema não consegue realizar o cadastro, pois encontra uma falha interna no próprio sistema, esse erro, então, é exibido ao usuário.   |
| 13. O usuário clica novamente em “Confirmar” ou tenta novamente mais tarde.                                                      | 14. Caso o usuário clique em “Confirmar” novamente, caso o sistema esteja estável, a publicação é realizada com sucesso e informada ao usuário, caso contrário, o erro do sistema é exibido novamente.   |

</details>

</details>


<details>
<summary>Regras de Negócio Casos de Uso:</summary>

| **Número** | **Regra de Negócio**                                                                                                                         |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| RN1        | Conta verificada: Garante que apenas usuários verificados e afiliados como anfitriões possam publicar propriedades, aumentando a segurança da plataforma.                                        |
| RN2        | Informações verídicas: Impede fraudes e garante a transparência das informações apresentadas aos hóspedes.                                      |
| RN3        | Proprietário legal: O anfitrião deve possuir os direitos legais da residência ou ter uma permissão por escrito e registrada do proprietário, com isso, é criado uma proteção para os direitos de propriedade e são evitados problemas legais.  |
| RN4        | Propriedades em boas condições: Todas as propriedades ativas na plataforma, devem apresentar boas condições para hospedagens, assegurando uma experiência agradável e segura aos hóspedes.                                |
| RN5        | Aceitar os termos e condições: O anfitrião deve aceitar os termos e condições da plataforma antes de publicar uma propriedade, etapa crucial para a operação legal da plataforma.                                                             |
| RN6        | Imagens obrigatórias: Cada propriedade cadastrada deve apresentar um carrossel com no mínimo 5 imagens, sendo 1 externa e 4 internas, por se tratar de um contexto fundamental para a apresentação da propriedade e atração de hóspedes.  |
| RN7        | Preços da hospedagem: O preço atribuído em uma propriedade deve estar de acordo com o intervalo aceito pela plataforma.   |
</details>
