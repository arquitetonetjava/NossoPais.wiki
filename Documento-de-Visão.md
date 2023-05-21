## 1. Introdução

Ao iniciar um projeto de software, uma parte crucial das primeiras etapas é a elicitação dos requisitos, ou seja, o levantamento das necessidades dos clientes (usuários e stakeholders*), em sua atividade de negócio, para desenvolver um software com recursos mais satisfatórios/ convenientes para suportar as atividades (baseadas nessas necessidades) dos seus futuros usuários, assim como indivíduos que serão afetados por esse. Posteriomente, ver como funciona essas atividades dá uma melhor visão de como os recursos do software se comportarão, uma vez que estes têm que suportá-las. Nessa fase, utilizando – se dos Casos de Uso para descrever as funções do sistema, ajuda no entendimento das ações que o sistema executará, as quais remetem às necessidades e atividades dos clientes.

### 1.1	Objetivo

Esse documento tem por objetivo trazer um exemplo de trabalho com arquitetura distribuída - O Sistema do Governo. O documento é feito com base no conteúdo de um livro de Administração Pública.

![](https://github.com/arquitetonetjava/NossoPais/blob/main/Images/Use%20Case.drawio.png)
fig 1. Casos de Uso Geral do Sistema


## 2. Descrição do Sistema

O Sistema do Governo consiste em demonstrar uma parte do curso de **MBA de Engenharia em Software da Universidade de São Paulo - PECE/POLI** e **MBA em Arquitetura de Soluções - FIAP**, para demonstrar como encurtar o "Canyon" que existe entre a área de Negócios e a área de Tecnologia da Informação para realizar o Levantamento das Informações até a Implantação do Software.

O Sistema Cadastra novos Cidadões, que acabaram de nascer ou então estam vindo de outro paíse para se residir no país ou passar algum tempo à passeio.

O Cidadão Cadastrado pode se tornar empreendedor, constituindo uma empresa. Por sua vez sua empresa contrata outros cidadões para então se tornarem funcionários da empresa. A partir do momento que se tornam funcionários, cada um tem seu cargo e departamento, seus hard e soft skills, pertinentes a cada cargo. E temos nossas recompensas e entre elas uma é o salário. Mas essa recompensa não é um mar de rosas! todo cidadão tem seus impostos para contribuição da gestão do Estado. Para que ele nos **GOVERNE**, para que ele tome as melhores decisões para nos levar adiante ao progresso. Somos taxados de diversas formas... Temos impostos em diversos âmbitos, mas neste software focaremos no Imposto de Renda sob a folha de pagamento do funcionário.

## 3. Diagramas de Caso de Uso

De acordo com a descrição do Sistema do Governo, os atores envolvidos nesse contexto são:

•	Funcionário Público

•	Empreeendedor

•	Funcionário

•	Administrador

O sistema deve apresentar as seguintes características que atendem às necessidades dos atores, maiores detalhes entre relação entre features e casos de uso na tabela 2 está detalhado.

1. Autenticar no sistema

2. Cadastrar Cidadão(Cidadão, Funcionário Público, Empreendedor, Funcionário)

3. Cadastrar Empresa

4. Empregar Cidadão

5. Cadastrar Cargos

6. Lançar Folha de Pagamento


## 4. Descrição dos Atores

Conforme consta no Documento da Visão, os atores que atuam sobre o sistema estão descritos na tabela . No sistema o ator, denominado genericamente Cidadão, ou seja, o indivíduo que é usuário do sistema, pode assumir 3 perfis: Funcionário Publico, Funcionário e Empreendedor. Na Tabela 1 baseada no Documento da Visão, estão descritos os atores e a descrição sobre os mesmos. 

| Atores	  | Descrição | Características |
| ------------- | ------------- | ------------- |
| Funcionário Público | Usuário que usará o sistema para cadastrar cidadões e empresas | * Se autentica * Cadastra Cidadãos * Cadastra Empresas |
| Funcionário | O funcionário do departamento de RH ou de Gestão de Pessoas podem cadastrar Funcionários e Lançar folhas | * Se autentica * Cadastra Funcionário * Lança Folhas de Pagamento |
| Empresário | Usuário que usará o sistema para Cadastrar Funcionários | * Se autentica * Cadastra Funcionários |
|Administrador | Acompanha o ciclo dos processos e estado do sistema | * Acesso full ao sistema |

Tabela 1 - Descrição dos atores

Descrição sussinta dos casos de uso:
1. Autenticar no sistema -> Responsável para verificar que tipo de Cidadão está autenticando e verificar sua autenticidade.

2. Cadastrar Cidadão(Cidadão, Funcionário Público, Empreendedor, Funcionário) -> Responsável por fazer todas as tarefas relacionadas ao cidadão (Buscar Cidadãos, Editar, Atulizar e Excluir).

3. Cadastrar Empresa -> Responsável por fazer todas as tarefas relacionadas ao cidadão (Buscar Cidadãos, Editar, Atulizar e Excluir).

4. Empregar Cidadão -> Responsável por tornar o cidadão um funcionário.

5. Cadastrar Cargos -> Responsável por fazer todas as tarefas relacionadas aos cargos (Buscar Cidadãos, Editar, Atulizar e Excluir).

6. Lançar Folha de Pagamento -> Responsável por fazer todas as tarefas relacionadas à folha de pagamento do funcionário.
 

## 5. Descrição de Casos de Uso

Nesse tópico é detalhado os casos de uso:

### Cadastrar Cidadão

Identificador do Caso de Uso: 2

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

Identificador do Caso de Uso: 2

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

