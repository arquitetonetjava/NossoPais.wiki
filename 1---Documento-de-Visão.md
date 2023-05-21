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

### Autenticar no Sistema

Identificador do Caso de Uso: 1

Nome: Autenticar no Sistema

Descrição: Serviço para autenticar cidadãos.

Evento Iniciador: Solicitar autenticação de cidadão.

Atores: Funcionário Público, Funcionário, Empreendedor.

Pré-condições: Cidadão estar deslogado.

Sequência de Eventos:

1.	Cidadão solicita cadastro no sistema.

2.	Sistema envia formulário de login.

3.	Cidadão preenche a formulário com os dados pessoais, informa um login e uma senha para se autenticar no sistema.

4.	Sistema valida dados.

5.	Sistema redireciona para tela principal do Sistema.

Pós-condições: Cidadão logado.

Extensões: .

### Cadastrar Cidadão

Identificador do Caso de Uso: 2

Nome: Cadastrar Cidadão

Descrição: Serviço para cadastro de cidadãos.

Evento Iniciador: Solicitar cadastro de cidadão.

Ter nascido no país ou ter vindo de outra nacionalidade.

Atores: Funcionário Público.

Pré-condições: Funcionário Público estar logado no sistema e ter permissão para cadastrar cidadões.

Sequência de Eventos:

6.	Funcionário Público solicita cadastro no sistema.

7.	Sistema envia formulário de cadastro.

8.	Funcionário Público preenche a formulário com os dados pessoais, informa um login e uma senha para se autenticar no sistema e seleciona o tipo de perfil (Cidadão / Funcionário Público / Funcionário / Empreendedor) e confirma finalização.

9.	Sistema valida cadastro.

10.	Sistema informa ao cliente que o cadastro foi efetuado.

Pós-condições: Cidadão cadastrado.

Extensões: .

### Cadastrar Empresas

Identificador do Caso de Uso: 3

Nome: Cadastrar Empresas

Descrição: Serviço para cadastro de empresas.

Evento Iniciador: Solicitar cadastro de empresa.

Atores: Funcionário público.

Pré-condições: Funcionário público estar logado no sistema e ter permissão para cadastrar empresas.

Sequência de Eventos: descrição dos passos da sequência do fluxo principal do caso de uso, explicitando o que o sistema faz.
1.	Serviço recebe salário do funcionário.

2.	Serviço retira valor que não é cobrado Imposto de renda .

3.	Serviço verifica montante restante se é maior que 1000 reais e taxa 10 por cento sobre o valor.

4.	Serviço verifica montante restante e taxa 20 por centro sobre o valor restante.

5.	Serviço soma os impostos dos passos 3 e 4 e retorna o valor do imposto.

Pós-condições: calculado imposto de renda sobre o salário.


### Cadastrar Cargos


Identificador do Caso de Uso: 4

Nome: Cadastrar Cargos

Descrição: Serviço para cadastro de cargos.

Evento Iniciador: Solicitar cadastro de cargo.

Atores: Funcionário

Pré-condições: Funcionário estar logado no sistema e ter permissão para cadastrar cargos.

Sequência de Eventos:

1.	Funcionário solicita cadastro no sistema.

2.	Sistema envia formulário de cadastro.

3.	Funcionário preenche a formulário com os dados do cargo, informa um login e uma senha para se autenticar no sistema e confirma finalização.
4.	Sistema valida cadastro.

5.	Sistema informa ao funcionário que o cadastro foi efetuado.

Pós-condições: Cidadão cadastrado.

Extensões: .

### Lançar Folha de Pagamento

Identificador do Caso de Uso: 5

Nome: Lançar Folha de Pagamento

Descrição: Serviço para Lançamento de Folha de Pagamento.

Evento Iniciador: Solicitar Lançamento de Folha de pagamento.

Atores: Funcionário

Pré-condições: Funcionário estar logado no sistema e ter permissão para Lançar Folhas de Pagamento.

Sequência de Eventos:

1.	Funcionário solicita lançar folha de pagamento.

2.	Sistema envia formulário de Lançamento de Folha de Pagamento.

3.	Funcionário preenche a formulário para Lançar Folha de Pagamento, informa um login e uma senha para se autenticar no sistema e confirma finalização.

4.	Sistema valida cadastro.

5.	Sistema informa ao funcionário que o lançamento foi efetuado.

Pós-condições: Lançado Folha de Pagamento.

Extensões: Executar o Caso de Uso 6 para calculo do imposto de renda.

### Calcular Imposto de Renda

Identificador do Caso de Uso: 6

Nome: Calcular de Imposto de Renda

Descrição: Serviço para cálculo de imposto de renda.

Evento Iniciador: Folha de Pagamento.

Atores: Funcionário(a) Recursos Humanos ou Gestão de Pessoas.

Pré-condições: Funcionário estar logado no sistema e ter permissão para lançar a folha de pagamento dos funcionários.

Sequência de Eventos: descrição dos passos da sequência do fluxo principal do caso de uso, explicitando o que o sistema faz.

1.	Serviço recebe salário do funcionário.

2.	Serviço retira valor que não é cobrado Imposto de renda .

3.	Serviço verifica montante restante se é maior que 1000 reais e taxa 10 por cento sobre o valor.

4.	Serviço verifica montante restante e taxa 20 por centro sobre o valor restante.

5.	Serviço soma os impostos dos passos 3 e 4 e retorna o valor do imposto.

Pós-condições: calculado imposto de renda sobre o salário.

Extensões: sequências de passos dos fluxos alternativos do caso de uso: • Operação alternativa. Exemplo: o fluxo principal descreve depósito em conta corrente; os fluxos alternativos descrevem, o saque e a consulta ao saldo. • Exceções ocorridas em um fluxo normal de eventos. Exemplo: no caso de uso cadastro de cliente, emitir mensagem de erro para o cliente já cadastrado.
Inclusões: lista de casos de uso usados pelo caso de uso corrente. Exemplo: busca de cliente na operação de busca, alteração e remoção.

## 6. Relação entre Funções do Software e Casos de Uso

Os requisitos do software (contidos no Documento da Visão e Sistema de Leilão virtual – Requisitos do sistema) dão base aos Casos de Uso para que se desenvolva os recursos necessários no sistema. Na tabela mostra a relação entre os requisitos e os casos de uso.

| No feature | Features | No caso uso | Casos de Uso |
| ------------- | ------------- | ------------- | ------------- |
| 1 | Autenticar no Sistema | 1.1 | Autenticar no Sistema |
|  |  | 1.2 | Recuperar Senha |
| 2 | Cadastrar Cidadão | 2.1 | Cadastrar Cidadão |
|  |  | 2.2 | Consultar Cidadão |
|  |  | 2.3 | Alterar Cidadão |
|  |  | 2.4 | Excluir Cidadão |
| 3 | Cadastrar Empresas | 3.1 | Cadastrar Empresa |
|  |  | 3.2 | Consultar Empresa |
|  |  | 3.3 | Alterar Empresa |
|  |  | 3.4 | Excluir Empresa |
| 4 | Cadastrar Cargo  | 4.1 | Cadastrar Cargo |
|  |  | 4.2 | Consultar Cargo |
|  |  | 4.3 | Alterar Cargo |
|  |  | 4.4 | Excluir Cargo |
| 5 | Lançar Folha de Pagamento | 5.1 | Lançar Folha de Pagamento |
| 6 | Calcular de Imposto de Renda | 6.1 | Calcular de Imposto de Renda |

7.	Referências

Documento de Visão do Curso de MBA em Engenharia de Software - PECE/POLI