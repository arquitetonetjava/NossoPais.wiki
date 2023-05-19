




## UX

Micro Front-End (Angular, React, Vue)


Pagina principal em Angular. Componentes em React e Vue.


## Casos de Uso


### Cadastrar Cidadão


Identificador do Caso de Uso: 1

Nome: Cadastrar Cidadão

Descrição: Serviço para cadastro de cidadãos.

Evento Iniciador: Ter nascido no país ou ter vindo de outra nacionalidade.

Atores: Funcionário(a) Recursos Humanos ou Gestão de Pessoas.

Pré-condições: Funcionário estar logado no sistema e ter permissão para cadastrar cidadões.

Sequência de Eventos: descrição dos passos da sequência do fluxo principal do caso de uso, explicitando o que o sistema faz. 

1. Serviço recebe salário do funcionário.
2. Serviço retira valor que não é cobrado Imposto de renda .
3. Serviço verifica montante restante se é maior que 1000 reais e taxa 10 por cento sobre o valor.
4. Serviço verifica montante restante e taxa 20 por centro sobre o valor restante.
5. Serviço soma os impostos dos passos 3 e 4 e retorna o valor do imposto.


Pós-condições: calculado imposto de renda sobre o salário.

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



### Cadastrar Empresas

### Cadastrar Cargos

### Lançar Folha de Pagamento

### Calcular Imposto de Renda

Identificador do Caso de Uso: 2

Nome: Calculo de Imposto de Renda

Descrição: Serviço para cálculo de imposto de renda.

Evento Iniciador: Folha de Pagamento.

Atores: Funcionário(a) Recursos Humanos ou Gestão de Pessoas.

Pré-condições: Funcionário estar logado no sistema e ter permissão para lançar a folha de pagamento dos funcionários.

Sequência de Eventos: descrição dos passos da sequência do fluxo principal do caso de uso, explicitando o que o sistema faz. 

1. Serviço recebe salário do funcionário.
2. Serviço retira valor que não é cobrado Imposto de renda .
3. Serviço verifica montante restante se é maior que 1000 reais e taxa 10 por cento sobre o valor.
4. Serviço verifica montante restante e taxa 20 por centro sobre o valor restante.
5. Serviço soma os impostos dos passos 3 e 4 e retorna o valor do imposto.


Pós-condições: calculado imposto de renda sobre o salário.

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


### Caso de Uso Calculo de Imposto de Renda

Identificador do Caso de Uso: 3

Nome: Calculo de Imposto de Renda

Descrição: Serviço para cálculo de imposto de renda.

Evento Iniciador: Folha de Pagamento.

Atores: Funcionário(a) Recursos Humanos ou Gestão de Pessoas.

Pré-condições: Funcionário estar logado no sistema e ter permissão para lançar a folha de pagamento dos funcionários.

Sequência de Eventos: descrição dos passos da sequência do fluxo principal do caso de uso, explicitando o que o sistema faz. 

1. Serviço recebe salário do funcionário.
2. Serviço retira valor que não é cobrado Imposto de renda .
3. Serviço verifica montante restante se é maior que 1000 reais e taxa 10 por cento sobre o valor.
4. Serviço verifica montante restante e taxa 20 por centro sobre o valor restante.
5. Serviço soma os impostos dos passos 3 e 4 e retorna o valor do imposto.


Pós-condições: calculado imposto de renda sobre o salário.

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



## Diagrama de Classe

## Implementação

## Testes

