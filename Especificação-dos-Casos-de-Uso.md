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

## Vinícius Oliveira Piccazzio: Aprovar / Recusar reservas

<details>
<summary>Caso de Uso: Aprovar / Recusar reservas</summary> 

| **Campo**               | **Descrição**                                                                                                                                                                                                          |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**       | UC003                                                                                                                                                                                                                 |
| **Nome**                | Aprovar / Recusar reservas                                                                                                                                                                                          |
| **Atores**              | Hóspede / Anfitrião / Sistema de pagamentos                                                                                                                                                                         |
| **Sumário**             | O caso de uso descreve o processo pelo qual um anfitrião recebe e analisa solicitações de reserva feitas pelo hóspede, decidindo se aprova ou recusa a solicitação com base na disponibilidade, histórico do hóspede e as políticas da casa. |
| **Complexidade**        | Média, pois como envolve interações entre o hóspede, o anfitrião e o sistema, múltiplos fatores são considerados para a decisão.                                                                                   |
| **Regras de Negócio**   | • O anfitrião tem um prazo estipulado de 24h para responder à solicitação de reserva. <br> • O sistema deve garantir que as reservas não se sobreponham. <br> • Tanto as políticas de cancelamento quanto as regras da casa devem ser respeitadas. <br> • As avaliações dos hóspedes devem ser bem analisadas. |
| **Pré-condições**        | • O hóspede deve ter um perfil criado. <br> • O imóvel do anfitrião deve estar listado e disponível para reserva nas datas solicitadas. <br> • O anfitrião deve estar ativo na plataforma e ter acesso à sua conta.  |
| **Pós-condição**        | Dependendo dos critérios, a reserva é confirmada ou cancelada, e ambos os atores, hóspede e anfitrião, são notificados da decisão. Atualizando, dessa forma, o status da reserva.                                   |
| **Pontos de Inclusão**  | • O anfitrião deve verificar a disponibilidade do seu imóvel. <br> • Analisar o histórico do hóspede, verificando suas antigas avaliações e informações pessoais. <br> • Analisar sobre os detalhes da reserva, como duração da estadia, quantidade de hóspedes e requisitos especiais. |
| **Pontos de Extensão**  | • Comunicação entre as duas partes, para sanar possíveis dúvidas. <br> • Contatar o suporte da plataforma, caso haja alguma divergência na reserva, podendo ser informações ambíguas ou dúvidas.                      |
  
</details>

<details>
<summary>Fluxo Principal:</summary>

| **Ações do Ator**                                                                                               | **Ações do Sistema**                                                                                                   |
|------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| 1. O anfitrião recebe uma notificação de nova solicitação de reserva.                                           | 2. O sistema envia uma notificação por e-mail e/ou aplicativo ao anfitrião informando sobre a nova solicitação, incluindo detalhes como datas e número de hóspedes. |
| 3. O anfitrião acessa a plataforma para revisar a solicitação.                                                  | 4. O sistema exibe a lista de solicitações pendentes, permitindo ao anfitrião selecionar a solicitação específica que deseja analisar. |
| 5. O anfitrião revisa os detalhes da reserva, incluindo datas, número de hóspedes e mensagens adicionais do hóspede. | 6. O sistema apresenta todos os detalhes da solicitação, incluindo uma visão geral do perfil do hóspede e qualquer mensagem enviada junto à solicitação. |
| 7. O anfitrião analisa o perfil do hóspede e verifica seu histórico de avaliações.                                | 8. O sistema exibe as avaliações anteriores do hóspede, mostrando comentários de outros anfitriões e uma média de classificações. |
| 9. O anfitrião verifica a disponibilidade do imóvel para as datas solicitadas.                                   | 10. O sistema confirma a disponibilidade do imóvel, cruzando informações de outras reservas já feitas.                 |
| 11. O anfitrião revisa as regras da casa que se aplicam à sua propriedade.                                        | 12. O sistema apresenta as regras da casa definidas pelo anfitrião, permitindo que ele avalie se o hóspede está em conformidade. |
| 13. O anfitrião decide se aprova ou recusa a reserva com base nas informações revisadas.                         | 14. O sistema processa a decisão do anfitrião e registra a escolha (aprovação ou recusa).                             |
| 15. Se o anfitrião optar por aprovar, ele pode enviar uma mensagem ao hóspede para confirmar ou discutir detalhes adicionais. | 16. O sistema notifica o hóspede sobre a decisão do anfitrião, incluindo quaisquer mensagens adicionais que o anfitrião tenha enviado. |
| 17. Se a reserva for aprovada, o sistema inicia o processo de pagamento, retendo o valor até o check-in.       | 18. O sistema processa o pagamento, atualizando o status da reserva para "A pagar".                                    |
| 19. O hóspede e o anfitrião recebem notificações finais sobre o status da reserva, detalhando as próximas etapas. | 20. O sistema atualiza o status da reserva na plataforma, tornando-a visível para ambas as partes, e registra todos os detalhes relevantes. |

</details>

<details>
<summary>Fluxos alternativos:</summary>
<details>
<summary>Fluxo Alternativo 1 – Passo 6 - Avaliações do Hóspede Não Disponíveis</summary>

| **Ações do Ator**                                                                                             | **Ações do Sistema**                                                                                         |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 6. O anfitrião acessa a solicitação, mas não encontra avaliações disponíveis para o hóspede.                  | 7. O sistema informa que não há avaliações anteriores do hóspede e sugere que o anfitrião considere outros fatores para a decisão. |
| 8. O anfitrião decide se quer prosseguir com a análise ou recusar a reserva imediatamente.                    | 9. Se o anfitrião optar por prosseguir, o sistema continua exibindo os detalhes da reserva.                  |

</details>

<details>
<summary>Fluxo Alternativo 2 – Passo 10: Imóvel Indisponível</summary>

| **Ações do Ator**                                                                                             | **Ações do Sistema**                                                                                         |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 10. O anfitrião verifica a disponibilidade e descobre que o imóvel não está disponível nas datas solicitadas. | 11. O sistema informa ao anfitrião que o imóvel está reservado para outras datas e sugere opções de reprogramação. |
| 12. O anfitrião decide recusar a reserva.                                                                      | 13. O sistema registra a recusa e notifica o hóspede sobre a indisponibilidade do imóvel.                   |

</details>

</details>


<details>
<summary>Fluxos de exceção:</summary>
<details>
<summary>Fluxo de Exceção 1: Passo 2 – Problemas de Acesso à Plataforma</summary>

| **Ações do Ator**                                                                                             | **Ações do Sistema**                                                                                         |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 2. O anfitrião tenta acessar a plataforma, mas não consegue fazer login (ex.: senha incorreta).              | 3. O sistema exibe uma mensagem de erro, informando que as credenciais estão incorretas e sugere que o anfitrião redefina a senha ou tente novamente. |
| 4. O anfitrião opta por redefinir a senha.                                                                    | 5. O sistema inicia o processo de redefinição de senha, enviando um link para o e-mail registrado.           |
| 6. O anfitrião recebe o e-mail e segue as instruções para criar uma nova senha.                             | 7. O sistema atualiza as credenciais do anfitrião e permite o acesso à plataforma após a redefinição.       |
| 8. O anfitrião tenta acessar a solicitação de reserva novamente.                                             | 9. O sistema exibe a lista de solicitações pendentes, permitindo ao anfitrião prosseguir com a análise.      |

</details>

<details>
<summary>Fluxo de Exceção 2: Passo 4 - Condição em que o anfitrião não consegue acessar a solicitação</summary>

| **Ações do Ator**                                                                                             | **Ações do Sistema**                                                                                         |
|----------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| 4. O anfitrião tenta acessar a solicitação, mas encontra dificuldades técnicas (ex.: erro de login, falha de conexão). | 5. O sistema exibe uma mensagem de erro, informando que o acesso à solicitação não foi possível e sugere que o anfitrião tente novamente mais tarde. |
| 6. O anfitrião pode optar por: <br> - Tentar novamente <br> - Entrar em contato com o suporte do sistema.   | 7. Se o anfitrião escolher tentar novamente, o sistema permite uma nova tentativa de acesso. <br> Se optar por suporte, o sistema fornece informações de contato ou um link para a página de ajuda. |

</details>

</details>


<details>
<summary>Regras de Negócio Casos de Uso:</summary>

| **Número** | **Regra de Negócio**                                                                                                   |
|------------|-------------------------------------------------------------------------------------------------------------------------|
| RN1        | O anfitrião deve responder a solicitações de reserva em até 24 horas após recebê-las.                                 |
| RN2        | O anfitrião pode recusar uma reserva com base em seu histórico de avaliações e conformidade com as regras da casa.    |
| RN3        | Após a aprovação da reserva, o sistema deve atualizar o status para "A pagar" e reter o pagamento até o check-in.    |
| RN4        | O hóspede deve receber uma notificação imediata sobre a decisão do anfitrião (aprovação ou recusa).                    |
| RN5        | As regras da casa devem ser claramente definidas e visíveis para os hóspedes antes de eles solicitarem uma reserva.    |


</details>


***

## Carlos Eduardo Hayashi: Realizar Pagamento

<details>
<summary>Caso de Uso: Realizar pagamento</summary> 


| **Campo**            | **Descrição**                                                                                                                                                                                                 |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Identificador**     | UC004                                                                                                                                                                                                          |
| **Nome**             | Realizar pagamento.                                                                                                                                                                                          |
| **Atores**           | Hóspede, Anfitrião e Sistema de Pagamento.                                                                                                                                                                   |
| **Sumário**          | Esse UC é responsável por receber, processar e retornar o status do pagamento (aprovado ou recusado), todas as vezes que um hóspede chegar na conclusão de uma reserva.                                   |
| **Complexidade**     | Média, por envolver todos os atores do diagrama e por ser um processo que manipula dados pessoais e financeiros. Em casos de erros nesse processo, pode ser gerado desconforto em múltiplas partes.        |
| **Regras de Negócio**| • O hóspede deve cadastrar pelo menos uma forma de pagamento. <br> • O sistema deve gerar uma verificação de segurança antes de partir para o processo de pagamento. <br> • O sistema deve gerar e gerenciar um histórico de tentativas de pagamento na reserva em questão. |
| **Pré-condições**    | O hóspede deve criar uma reserva e apresentar uma forma de pagamento válida.                                                                                                                                |
| **Pós-condição**     | O status do processamento do pagamento é retornado para o hóspede e anfitrião. Em casos de status = sucesso, a reserva já está criada e paga; em casos de status = erro, é retornada uma nova tentativa para o hóspede. |
| **Pontos de Inclusão** | Não possui.                                                                                                                                                                                                   |
| **Pontos de Extensão** | Não possui.                                                                                                                                                                                                   |
  
</details>

<details>
<summary>Fluxo Principal:</summary>

| **Ações do Ator**                                                                                                               | **Ações do Sistema**                                                                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1. O hóspede acessa sua lista de reservas e seleciona a com o status “A pagar”. Caso esteja de acordo, clica em “Pagar”. | 2. O sistema retorna as informações sobre a estadia, como nome e endereço da locação, datas de entrada e saída, e o valor total.                                                  |
| 3. O hóspede clica em “Continuar”.                                                                                           | 4. O sistema exibe uma lista com os valores cobrados, incluindo hospedagem, taxas e impostos, além de todas as formas de pagamento disponíveis.                                    |
| 5. O hóspede escolhe um método de pagamento: pode optar por um já cadastrado ou cadastrar um novo método, inserindo os dados bancários, se necessário. Clica em "Realizar Pagamento". | 6. Por protocolo de segurança, o sistema gera uma etapa de verificação (Face ID ou senha).                                                                                     |
| 7. Realiza o protocolo de segurança e clica em “Finalizar”.                                                                    | 8. Em caso de sucesso na validação, o sistema envia a solicitação ao Sistema de Pagamento, que valida o histórico financeiro do hóspede enquanto uma tela de “loading” é exibida. |
|  | 9. Com o status do pagamento retornado, em caso de sucesso, ambas as partes são notificadas (hóspede e anfitrião), e a reserva é atualizada para "Pago".                                                                                                                                                                                    |

</details>

<details>
<summary>Fluxos alternativos:</summary>
<details>
<summary>Fluxo Alternativo – Passo 5 – Erro ao adicionar um novo método de pagamento</summary>

| **Ações do Ator**                                                                                                           | **Ações do Sistema**                                                                                                                                                    |
|-----------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 5A. Caso o usuário deseja adicionar um novo cartão como método de pagamento, o mesmo insere os respectivos dados.         | 5B. O sistema valida os dados inseridos; caso haja erros, exibe uma mensagem informando: “Os dados estão inválidos, verifique os mesmos e tente novamente.”          |
| 5C. O hóspede insere novamente os dados e clica em “Cadastrar”.                                                             | 5D. Caso os dados estejam corretos, o sistema adiciona o novo método em questão e prossegue para a autenticação de segurança.                                          |

</details>

<details>
<summary>Fluxo Alternativo – Passo 6 – Erro na autenticação de segurança</summary>

| **Ações do Ator**                                                                                           | **Ações do Sistema**                                                                                                                         |
|-------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| 6A. O usuário realiza a autenticação de segurança, sendo o Face ID ou a inserção da senha.               | 6B. Em casos de falhas na autenticação, o sistema exibe a mensagem de erro e gera a possibilidade de o usuário tentar novamente ou escolher outra forma de autenticação. |
| 6C. O hóspede escolhe a opção que deseja ou fecha o aplicativo.                                          |                                                                                                                                             |

</details>

</details>


<details>
<summary>Fluxos de exceção:</summary>
<details>
<summary>Fluxo de Exceção: Passo 8 – Falha no processamento de pagamento</summary>

| **Ações do Ator**                                                                                             | **Ações do Sistema**                                                                                                                |
|----------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| 8A. O sistema aguarda o processamento do pagamento, na tela contendo “loading”.                               | 8B. O sistema recebe do Sistema de pagamento que ocorreu falha no processamento e informa ao usuário que o “Pagamento não pode ser processado”. |
| 8C. O usuário escolhe entre tentar novamente ou cancelar.                                                    | 8D. Caso escolha tentar novamente, o usuário volta ao passo 6, onde escolhe o método de pagamento, podendo optar pelo que retornou erro ou escolher outro método. |

</details>
</details>


<details>
<summary>Regras de Negócio Casos de Uso:</summary>

| **Número** | **Regra de Negócio**                                                                                                                         |
|------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| RN1        | Método de pagamento válido: O usuário deve apresentar, ao menos, uma forma de pagamento cadastrada.                                        |
| RN2        | Gerenciar histórico: O sistema deve registrar todo o histórico de tentativas e conclusões de pagamentos.                                     |
| RN3        | Segurança: O sistema deve solicitar uma validação antes de realizar o pagamento e entre transições financeiras realizadas, ambos os sistemas, o aplicativo e o sistema de pagamento, devem manter os dados do usuário criptografados. |
| RN4        | Reembolso: Em casos de cancelamento, o reembolso deve ser realizado de forma correta com base nas políticas.                               |
| RN5        | Notificações: Em transições de sucessos, ambas as partes devem ser notificadas.                                                            |
| RN6        | Atualização do Status: Em transições de sucessos, o status da reserva deve ser alterado para “Paga”, em casos de erros, o status deve permanecer o mesmo. |

</details>
