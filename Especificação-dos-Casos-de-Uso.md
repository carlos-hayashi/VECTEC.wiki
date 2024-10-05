## Edson Luiz Cardoso Ohira: Buscar Propriedade

<details>
<summary>Caso de Uso: Buscar Propriedade</summary> 

| **Campo**          | **Descrição**                                                                                                                                                                                                                                                                              |
|--------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**   | UC001                                                                                                                                                                                                                                                                                       |
| **Nome**           | Buscar Propriedade                                                                                                                                                                                                                                                                         |
| **Atores**         | Hóspede                                                                                                                                                                                                                                                                                     |
| **Sumário**        | O UC "Buscar Propriedade" descreve o processo em que o locatário utiliza o sistema para localizar propriedades disponíveis para locação de curto prazo, aplicando filtros de busca e critérios específicos como localização, preço, datas de disponibilidade e tipo de imóvel.                     |
| **Complexidade**   | Média. O UC "Buscar Propriedade" envolve a aplicação de filtros e validações para localizar propriedades.                                                                                                                                                                                  |
| **Regras de Negócio** | • O sistema deve permitir que o usuário aplique múltiplos filtros simultaneamente (ex.: localização, data de entrada/saída, número de quartos, preço). <br> • As propriedades exibidas devem estar disponíveis para as datas selecionadas e atender aos critérios do locatário. <br> • O sistema deve validar as datas e a disponibilidade da propriedade antes de exibir os resultados. <br> • O Hóspede deve estar logado no sistema para realizar buscas personalizadas. <br> • O sistema deve permitir a ordenação dos resultados com base em critérios como preço, distância, avaliação de usuários, entre outros. |
| **Pré-condições**   | • O hóspede deve ter acesso à interface do sistema. <br> • O sistema deve estar online e conectado ao banco de dados de propriedades. <br> • O usuário deve aceitar os Termos de Uso e a Política de Privacidade antes de usar a funcionalidade de busca, se for a primeira vez que está acessando o sistema. |
| **Pós-condição**   | • Uma lista de propriedades disponíveis, conforme os critérios de busca aplicados, será exibida ao locatário. <br> • O hóspede poderá visualizar detalhes de cada propriedade e continuar para o processo de reserva. |
| **Pontos de Inclusão** | Não possui.                                                                                                                                                                                                                                                                                |
| **Pontos de Extensão** | Não possui.                                                                                                                                                                                                                                                                                |
</details>

<details>
<summary>Fluxo Principal:</summary>

| **Ações do Ator**                                                                       | **Ações do Sistema**                                                                                     |
|-----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| 1. O Hóspede acessa a funcionalidade de busca de propriedades.                         | 2. O sistema exibe a interface de busca, permitindo ao hóspede inserir critérios de pesquisa.          |
| 3. O Hóspede insere os filtros de busca (localização, preço, data, etc.).              | 4. O sistema valida os dados inseridos e executa a pesquisa no banco de dados de propriedades.         |
| 5. O Hóspede confirma a busca.                                                        | 6. O sistema exibe uma lista de propriedades que atendem aos critérios de busca, incluindo detalhes como preço, localização e datas disponíveis. |
| 7. O Hóspede visualiza as propriedades e seleciona uma para obter mais detalhes.        | 8. O sistema exibe os detalhes completos da propriedade selecionada, incluindo fotos, descrições e avaliações. |
| 9. O Hóspede pode voltar à lista de resultados ou prosseguir para reservar a propriedade selecionada. | 10. O sistema permite ao hóspede voltar aos resultados ou continuar para o fluxo de reserva.           |
</details>

<details>
<summary>Fluxos alternativos:</summary>
<details>
<summary>Fluxo Alternativo 1 – Passo 4 - Falha na Validação dos Dados Inseridos</summary>

| Ações do Ator                                                      | Ações do Sistema                                                                            |
|--------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| 4. Falha na Validação dos Dados Inseridos.                         | 5. O sistema identifica a falha na validação dos dados inseridos.                         |
| 6. O Hóspede é notificado sobre os erros nos filtros de busca.     | 7. O sistema exibe uma mensagem de erro detalhada, solicitando ao hóspede que corrija as informações antes de continuar. |

</details>

<details>
<summary>Fluxo Alternativo 2 – Passo 6 - Nenhuma Propriedade Encontrada</summary>

| Ações do Ator                                                      | Ações do Sistema                                                                           |
|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 6. O Hóspede insere filtros de busca que não resultam em nenhuma propriedade disponível. | 7. O sistema não encontra propriedades que correspondam aos critérios de busca.          |
| 8. O Hóspede é informado sobre a ausência de propriedades correspondentes. | 9. O sistema exibe uma mensagem sugerindo que o hóspede ajuste os filtros de pesquisa (ex.: ampliar o intervalo de datas ou a faixa de preço). |

</details>

<details>
<summary>Fluxo Alternativo 3 – Passo 9 - Hóspede Salva a Busca para Consultas Futuras</summary>

| Ações do Ator                                                      | Ações do Sistema                                                                           |
|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 9. O Hóspede decide salvar os critérios de busca para utilizar em futuras consultas. | 10. O sistema salva os filtros de busca nos dados de perfil do hóspede e confirma a ação. |
| 11. O Hóspede será notificado sobre novas propriedades que correspondam aos critérios salvos. | 12. O sistema envia notificações para o hóspede quando novas propriedades que atendem aos critérios forem adicionadas. |

</details>


</details>


<details>
<summary>Fluxos de exceção:</summary>
<details>
<summary>Fluxo de Exceção 1 - Passo 2: Sistema Fora do Ar</summary>

| Ações do Ator                                                      | Ações do Sistema                                                                           |
|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 2. O Hóspede tenta acessar a funcionalidade de busca de propriedades. | 3. O sistema está indisponível devido a uma falha técnica ou manutenção.                  |
| 4. O Hóspede não consegue acessar a funcionalidade.                | 5. O sistema exibe uma mensagem de erro informando a indisponibilidade e sugere tentar novamente mais tarde. |

</details>

<details>
<summary>Fluxo de Exceção 2 - Passo 4: Conexão de Rede Interrompida Durante a Busca</summary>

| Ações do Ator                                                      | Ações do Sistema                                                                           |
|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 4. O Hóspede confirma os filtros de busca, mas a conexão de rede é perdida antes de completar a pesquisa. | 5. O sistema não consegue realizar a busca devido à falha de conexão.                   |
| 6. O Hóspede percebe que a busca não foi realizada.               | 7. O sistema exibe uma mensagem informando que a busca não pôde ser concluída e recomenda verificar a conexão de rede. |

</details>

<details>
<summary>Fluxo de Exceção 3 - Passo 6: Erro na Integração com API Externa (Mapas ou Preços)</summary>

| Ações do Ator                                                      | Ações do Sistema                                                                           |
|--------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| 6. O Hóspede seleciona uma propriedade para visualizar detalhes completos (incluindo mapa ou informações adicionais de preços). | 7. O sistema tenta acessar dados de uma API externa, mas ocorre uma falha na integração. |
| 8. O Hóspede não consegue visualizar o mapa ou as informações adicionais. | 9. O sistema exibe uma mensagem informando que certas informações não estão disponíveis no momento, mas os dados principais da propriedade ainda são exibidos. |

</details>


</details>


<details>
<summary>Regras de Negócio Casos de Uso:</summary>

| Número | Regra de Negócio                                                                                                                             |
|--------|---------------------------------------------------------------------------------------------------------------------------------------------|
| RN1    | O sistema deve permitir que o hóspede aplique múltiplos filtros de busca simultaneamente (ex.: localização, data, número de quartos, faixa de preço, tipo de propriedade). |
| RN2    | O sistema deve exibir apenas propriedades que estejam disponíveis para as datas selecionadas e que atendam aos critérios de busca.         |
| RN3    | O sistema deve oferecer uma funcionalidade de ordenação dos resultados por critérios como preço, avaliação dos usuários e proximidade à localização especificada. |
| RN4    | O sistema deve limitar o número de resultados por página e fornecer navegação por paginação quando a lista exceder o limite configurado.  |
| RN5    | O sistema deve exibir uma mensagem informando ao hóspede quando nenhuma propriedade for encontrada com os filtros aplicados, sugerindo ajustes nos parâmetros de busca. |
| RN6    | O hóspede pode salvar os critérios de busca no sistema para reutilizá-los em consultas futuras e receber notificações automáticas de novas propriedades que correspondam aos filtros salvos. |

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
