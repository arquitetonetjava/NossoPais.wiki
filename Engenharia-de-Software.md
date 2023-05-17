## UX

Micro Front-End (Angular, React, Vue)

## Casos de Uso

Caso de Uso - 1

Identificador do Caso de Uso: Identificador numérico, para facilitar a referência a um caso de uso.

Nome: um nome que identifica a atividade realizada pelo caso de uso; deve ser da forma verbo (ou substantivo que mostra uma ação) e o objeto. Exemplo: pagar conta ou pagamento da conta. O nome deve ser o mesmo do Diagrama de Casos de Uso.

Descrição: uma breve descrição do caso de uso, identificando seu objetivo. Pode-se usar a descrição sucinta elaborada na seção 4.

Evento Iniciador: nome do evento que inicia a execução do caso de uso, identificado na seção 4. Exemplo: solicitação de pagamento da conta.

Atores: agentes externos participantes do caso de uso, identificados na seção 4, com uma breve descrição, se for necessária. Pode-se usar a descrição sucinta elaborada na seção 3. Exemplo: funcionário do banco.

Pré-condições: condições que permitem iniciar a execução do caso de uso. Exemplo: funcionário do banco autenticado no sistema; se não estiver autenticado, ele não tem permissão de usar o sistema.

Sequência de Eventos: descrição dos passos da sequência do fluxo principal do caso de uso, explicitando o que o sistema faz. 
•	Os passos devem ser numerados.
•	Cada passo deve explicitar o sujeito da ação, se ator ou sistema.

Pós-condições: condições que devem ser verdadeiras após a execução do caso de uso. Exemplo: nova conta corrente criada.

Extensões: sequências de passos dos fluxos alternativos do caso de uso:
•	Operação alternativa. Exemplo: o fluxo principal descreve depósito em conta corrente; os fluxos alternativos descrevem, o saque e a consulta ao saldo.
•	Exceções ocorridas em um fluxo normal de eventos. Exemplo: no caso de uso cadastro de cliente, emitir mensagem de erro para o cliente já cadastrado.

Inclusões: lista de casos de uso usados pelo caso de uso corrente. Exemplo: busca de cliente na operação de busca, alteração e remoção.

Para o preenchimento do padrão de descrição de caso de uso, os seguintes passos devem ser realizados. Observe-se que esses passos não seguem necessariamente a sequência descrita (Por que?).

•	Identificar os limites do caso de uso proposto, baseado nos dados obtidos dos requisitos e os resultados das seções 3, 4 e 5;
•	Descrever o objetivo do caso de uso (Nome e Descrição);
•	Identificar quando o caso de uso se inicia (Evento Iniciador)
•	Identificar os agentes externos (Atores) (primários e secundários) que interagem diretamente com o sistema e verificar se podem ser representados pelos atores já definidos; se não, incluir os atores faltantes;
•	Determinar o estado inicial do sistema que permita a execução do caso de uso (Pré-condições);
•	Determinar o estado final do sistema após a execução do caso de uso (Pós-condições);
•	Identificar a sequência de interações, entre os atores e o sistema, que ocorre no fluxo principal do caso de uso considerado (Sequência de Eventos); numerar os passos;
•	Definir os fluxos alternativos do fluxo principal (Extensões);
•	Anotar o passo no fluxo principal em que ocorre cada extensão e as condições que levam para o fluxo alternativo;
•	Descrever os fluxos dos caminhos alternativos, se um detalhamento for necessário;
•	Identificar os passos do caso de uso que possa partes comuns em outros casos de uso e transformá-los em casos de uso para inclusão (Inclusões).



Implementar massa de dados País, Estados e Municípios.

Cadastro de Impostos - (Federal, estadual e municipal)

Calculo de reajuste de salário

Cadastrar Cidadão

Calculo de Imposto de Renda

## Diagrama de Classe

## Implementação

## Testes

