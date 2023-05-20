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
 

## 5.Descrição de Casos de Uso

Nesse tópico é detalhado os casos de uso:

