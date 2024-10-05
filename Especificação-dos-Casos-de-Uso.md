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
