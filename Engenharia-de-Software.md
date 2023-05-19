1.	Introdução

Ao iniciar um projeto de software, uma parte crucial das primeiras etapas é a elicitação dos requisitos, ou seja, o levantamento das necessidades dos clientes (usuários e stakeholders*), em sua atividade de negócio, para desenvolver um software com recursos mais satisfatórios/ convenientes para suportar as atividades (baseadas nessas necessidades) dos seus futuros usuários, assim como indivíduos que serão afetados por esse. Posteriomente, ver como funciona essas atividades dá uma melhor visão de como os recursos do software se comportarão, uma vez que estes têm que suportá-las. Nessa fase, utilizando – se dos Casos de Uso para descrever as funções do sistema, ajuda no entendimento das ações que o sistema executará, as quais remetem às necessidades e atividades dos clientes.

1.1	Objetivo

Esse documento tem por objetivo complementar a atividade proposta pelo curso, que consiste no Projeto Integrado – o Sistema Virtual de Leilões. O documento é feito com base no conteúdo sobre Modelo de Caso de Uso apresentado em sala de aula. Os seguintes documentos dão a suporte esse documento, os quais são referentes à Elicitação de requisitos: Levantamento de requisitos e Documento da Visão (vide o tópico Referência).

2.	Descrição do Sistema

O Sistema Virtual de Leilões consiste em proporcinar aos clientes (compradores/ vendedores) participar de leilões virtuais para comprarem produtos/ lotes de produtos, assim como venderem seus produtos através dos leilões virtuais. Os mesmos, respectivamente, indicando a preferência por uma das modalidades de leilão dispostas no sistema, poderão dispor os produtos/ lotes à venda nos leilões bem como arrematar produtos/ lotes em leilões abertos no sistema. Ao término do tempo do leilão aberto, de acordo com o seu tipo, o sistema detectará o vencedor de acordo com os lances dados pelo participantes e a modalidade do leilão. O comprador que for o vencedor do leilão, tendo depositado o valor suficiente para arrematar o produto/ lote, informará ao sistema sobre o recebimento e a satisfação pelo que foi arrematado. Após informado, o sistema libera o pagamento do valor ao vendedor, sendo retido 2 % desse valor para pagamento dos serviços utilizados do sistema.
 
3.	Diagramas de Caso de Uso

De acordo com a descrição do Sistema de Leilões Virtual, os atores envolvidos nesse contexto são:

•	Comprador
•	Vendedor
•	Leiloeiro
•	Administrador
•	Banco
•	Relógio
O sistema deve apresentar as seguintes características que atendem às necessidades dos atores, maiores detalhes entre relação entre features e casos de uso na tabela 2 está detalhado.
1 	Autenticar no sistema	
2 	Cadastrar cliente (comprador ou vendedor)	
3	Aprovar cadastro do cliente
4	Consultar histórico de cliente
5	Cadastrar leilão
6	Cadastrar lote
7	Abrir leilão
8	Consultar tipo de leilão
9	Registrar lance
10	Listar lances
11	Cancelar lance
12	Encerrar leilão
13	Registrar satisfação da compra			
14	Depositar na conta do cliente	
15	Confirmar depósito na conta do cliente
16	Retirar da conta do cliente
17	Registrar devolução da compra	
18	Registrar recebimento da devolução	
19	Gerar relatório
20	Integração com bancos
21	Casos de uso do administrador
22	Requisitos de segurança
23	Requisito de usabilidade
24	Equipamento para acesso
25	Enviar notificação durante o leilão
26	Requisito de tolerância a falhas

 
A Figura 1 apresenta o Diagrama de caso de uso do Sistema Virtual de Leilões.
 
Figura 1 - Diagrama de caso de uso do Sistema Virtual de Leilões.
 
4.	Descrição dos Atores

Conforme consta no Documento da Visão, os atores que atuam sobre o sistema estão descritos na tabela . No sistema o ator, denominado genericamente Cliente, ou seja, o indivíduo que é o usuário do sistema, pode assumir 2 perfis: Comprador e Vendedor. Na Tabela 1 baseada no Documento da Visão, estão descritos os atores e a descrição sobre os mesmos. 

Atores	Descrição	Características

Vendedor	Usuário que usará o sistema para vender produtos em um leilão	•	Efeuta cadastro
•	Se autentica
•	Efetua depósito
•	Consulta leilões
Comprador	Usuário que usará o sistema para adquirir produtos em um leilão	•	Efeuta cadastro
•	Se autentica
•	Cadastra lote
•	Confirma devolução

Leiloeiro	Usuário que usará o sistema para intervir entre a compra e a venda
•	Cadastra leilões
•	Inicia leilões
Administrador	Usuário que utilizará o sistema para administrar e controlar o sistema e suas informações
•	Administra informações, usuários e funcionalidades

Banco	O banco confirma ao sistema depósitos e retiradas	•	Confirma depósito
Relógio	Controla o tempo para enviar notificações	•	Envia notificações
Tabela 1 - Descrição dos atores
Faltou a seção 4 da Descrição Sucinta de Casos de Uso (ver Instruções para Elaboração do Modelo de Casos de Uso.
 
5.	Descrição de Casos de Uso

Nesse tópico é detalhado os casos de uso:

5.1	Cadastrar Cliente

Descrição: Sua finalidade é descrever o registro de cliente no sistema de acordo com o perfil (Comprador, Vendedor). Atendendo às pré-condições, o cadastro do cliente é validado e confirmado.
Evento inicializador: Solicitar de cadastro de cliente.
Atores: Cliente (Comprador, Vendedor).
Sequência de eventos:

1.	Cliente solicita cadastro no sistema.
2.	Sistema envia formulário de cadastro.
3.	Cliente preenche a formulário com os dados pessoais, informa um login e uma senha para se autenticar no sistema e seleciona o tipo de perfil (comprador/ vendedor) e confirma finalização.
4.	Sistema valida cadastro.
5.	Sistema informa ao cliente que o cadastro foi efetuado, e que é necessário depositar um valor mínimo na conta bancária do sistema para a aprovação do cadastro.


Extensão:

1.	Cliente não forneceu todas as informações requeridas (passo 4). Vai para o passo 3 da Sequência de Eventos.
Pós-condição: Cliente cadastrado.
 
5.2	Aprovar Cadastro Cliente
Descrição: Sua finalidade é aprovar o cadastro do cliente mediante a confirmação pelo banco de que o valor foi depositado pelo cliente.
Evento inicializador: Solicitar notificação de transferência. 
Atores: Banco.
Pré-condição: Cliente transferido a quantia necessária para aprovação.
Sequência de eventos:

1.	Sistema solicita notificação do banco.

2.	Banco envia notificação ao sistema que foi efetuado depósito de valor à conta bancária.
3.	Sistema atualiza valor transferido pelo cliente.
4.	Sistema aprova cadastro de cliente.
5.	Sistema notifica o cliente que o cadastro foi aprovado.



Extensão:

1.	Sistema verifica que valor transferido está abaixo do valor mínimo informado para aprovação no sistema (passo 4). Sistema informa valor restante para que seja realizada a liberação e aguarda nova transferência do cliente (passo 2).

Pós-condição: Cadastro aprovado.

5.3	Cadastrar Leilão
Descrição: Finalidade é cadastrar leilão no sistema.
Evento inicializador: Cadastrar novo leilão.
Atores: Vendedor.
Pré-condição: Usuário autenticado no sistema.

Sequência de eventos:

1.	Vendedor solicita ao sistema cadastro de novo leilão.
2.	Sistema envia formulário para cadastro de leilão.
3.	Vendedor preenche formulário e atualiza no sistema.
4.	Sistema valida informações.
5.	Sistema cadastra leilão no catálogo de leilões em andamento.
6.	Sistema notifica que cadastro do leilão foi realizado com sucesso.

Extensão:

1.	Leiloeiro não forneceu todas as informações requeridas (passo 4). Vai para o passo 3 da sequência de eventos.

Pós-condição: Leilão Cadastrado.

   		
5.4	Cadastrar Lote
Descrição: Responsável por cadastrar lote no sistema.
Evento inicializador: Cadastrar lote.
Atores: Cliente (Vendedor).
Pré-condição: Usuário autenticado no sistema.

Sequência de eventos:

1.	Cliente solicita ao sistema cadastro de novo lote.
2.	Sistema envia formulário para cadastro de lote.
3.	Cliente fornece os dados do lote, descrição do lote, valor do lote.
4.	Sistema registra informações.
5.	Sistema notifica que cadastro do lote foi realizado com sucesso.

Extensão:

1.	Cliente não forneceu todas as informações requeridas (passo 4). Vai para o passo 3 da Sequência de Eventos.
2.	Cliente solicita alterar lote (passo 1). Sistema libera caso esteja antes da abertura do leilão.
3.	Cliente solicita excluir lote (passo 1). Sistema libera caso esteja antes da abertura do leilão.

   		Pós-condição: lote Cadastrado no sistema.

















 
5.5	Abrir Leilão
Descrição: Responsável por iniciar leilão no sitema.
Evento inicializador: Relógio notifica. 
Atores: Relógio.
Pré-condição: Estar autenticado no sistema, Cadastro de leilão.

Sequência de eventos:

1.	Relógio notifica sistema que alcançou dia e hora do leilão.
2.	Sistema libera lances no lote.
3.	Sistema notifica que leilão está ativo.

   		Pós-condição: Leilão Ativo.
 
5.6	 Registrar Lance

Descrição: Sua finalidade é registrar lance de clientes (compradores).
Evento inicializador: Solicitar lance.
Atores: cliente (Comprador).
Pré-condição: Usuário autenticado no sistema, conter saldo acima do valor inicial do leilão, estar participando do leilão.
Sequência de eventos:

1.	Cliente solicita lance.
2.	Sistema envia popup de valor para lance.
3.	Cliente informa valor e informa que finalizou.
4.	Sistema valida valor informado.
5.	Sistema identifica modalidade de leilão
6.	Se modalidade for Leilão holanês, sistema notifica ao cliente participante que o lance foi registrado com sucesso.
7.	Sistema informa que o lance foi registrado com sucesso, e notifica todos os participantes do leilão e atualiza lance mínimo e máximo para todos participantes.

Extensão:

1.	Cliente não forneceu todas as informações requeridas (passo 4). Vai para o passo 3 da Sequência de Eventos.
2.	Sistema valida saldo do cliente (passo 4). Caso saldo seja insuficiente, informa que é necessário novo depósito e retira cliente do leilão.
3.	Sistema valida validade do lance (passo 4). Caso seja invalido notifica que será bloqueado para investigação e bloqueia cliente no sistema.

Pós-condição: Lance cadastrado.
 
5.7	 Encerrar Leilão

Descrição: Sua finalidade é fazer o encerramento de um leilão.
Evento inicializador: notificação do relógio.
Atores: Relógio.
Pré-condição: Leilão Ativo
Sequência de eventos:

1.	Sistema verifica a modalidade do leilão em andamento.
2.	Sistema identifica leilão.
3.	Sistema solicita para relógio dia e hora.
4.	Sistema encerra leilão.
5.	Sistema notifica a todos participantes tempo restante para lance.
6.	Sistema encerra leilão, notifica fim do leilão a todos participantes, notifica e envia formulário de pagamento para cliente (comprador), bloqueia conta do cliente (comprador), calcula comissão sobre valor de venda e inclui item na nota e emite nota fiscal, notifica cliente (vendedor) pela venda.

Extensão:
			
1.	Não ter lance em lotes passo 3, informando que lote não teve lance e mostrar opção participar de novo leilão.
2.	Leilão é do tipo Holandês com lance efetuado, sistema avança para passo 4.

Pós-condição: Leilão encerrado.
 
5.8	 Registrar Entrega

Descrição: Sua finalidade é registrar entrega de lotes.
Evento inicializador: Sistema solicita recebimento.
Atores: cliente (Comprador).
Pré-condição: Vendedor anuncia envio do lote.
Sequência de eventos:

1.	Sistema solicita sinalização de recebimento do lote.
2.	Cliente informa que recebeu lote.
3.	Sistema registra entrega.
4.	Sistema desbloqueia valor da conta de cliente (comprador).
5.	Sistema transfere comissão para loja e valor do restante ao cliente (Vendedor).

Extensão:

1.	Cliente (comprador) não recebeu (passo 2). Encerra caso de uso.

Pós-condição: Entrega registrada, desbloqueio da conta para novas participações em lances.
 
5.9	Depositar na Conta do Cliente 

Descrição: Sua finalidade é registrar o valor transferido pelo cliente, no banco, para sua conta no sistema.
Evento inicializador: banco envia notificação de transferência.
Atores: Banco
Pré-condição: Usuário autenticado no sistema.
Sequência de eventos:

1.	Banco notifica o sistema que foi efetuado depósito de valor em sua conta bancária.
2.	Sistema identifica o depósito do cliente de acordo com as informações do depositante.
3.	Sistema verifica valor depositado.
4.	Sistema notifica ao cliente que solicitação de transferência foi realizada com sucesso.

Extensão:

1.	Cliente não identificado (passo 2). Volta para o passo 3 da Sequência de Eventos.
2.	Sistema verifica que valor transferido está abaixo do valor mínimo informado para uso no sistema Sistema informa valor restante para que seja realizada a liberação e aguarda nova transferência do cliente (passo 2).
 
5.10	Confirmar depósito na conta do cliente(vendedor)

Descrição: Confirma depósito na conta do cliente(vendedor).
Evento inicializador: confirmação do depósito em conta
Atores:Banco.
Pré-condição: Cliente (comprador) vencedor leilão.
Sequência de eventos:

1.	Sistema identifica vencedor do leilão.

2.	Sistema subtrai valor da conta (leilão) do comprador.

3.	Sistema soma valor na conta (leilão) do vendedor. 

4.	Sistema registra depósito, notifica e atualiza saldo do vendedor.

Extensão:
			
Pós-condição: Saldo vendedor atualizado.

 
5.11	Retirar da conta do cliente (comprador)

Descrição: Retirar valor da conta do cliente comprador.
Evento inicializador: Identificar vencedor.
Atores: Cliente.
Pré-condição: Cliente (comprador) vencedor leilão.
Sequência de eventos:

1.	Sistema identifica vencedor de leilão
2.	Sistema subtrai valor da conta do comprador.
3.	Sistema atualiza e notifica cliente.
Pós-condição: valor subtraído da conta do cliente(comprador).
 
5.12	Registrar devolução da compra

Descrição: registrar devolução da compra.
Evento inicializador: Comprador anuncia devolução
Atores: Cliente(comprador/vendedor), Banco.
Pré-condição: Entrega registrada (5.8).
Sequência de eventos:

1.	Comprador anuncia devolução. 

2.	Sistema registra intenção de devolução e notifica o vendedor.


3.	Sistema registra devolução.

Extensão:
			
1.	Comprador não anuncia a devolução, encerra caso de uso.
Pós-condição: Devolução registrada.














5.13	Registrar recebimento da devolução

Descrição: Este caso te uso tem como finalidade registrar recebimento de devolução.
Evento inicializador: Sistema solicita confirmação de devolução.
Atores: Cliente(vendedor).
Pré-condição: Devolução registrada.
Sequência de eventos:

1.	Sistema solicita confirmação de devolução.
2.	Cliente(vendedor) solicita registro do recebimento da devolução.
3.	Sistema registra recebimento.
4.	Sistema notifica recebimento com sucesso de produto e desbloqueia conta do cliente(comprador), notifica o cliente(comprador) que a conta está desbloqueada.

Extensão:
			
1.	Não ser o produto ou estar com problemas, sistema mantém conta do cliente(comprador) bloqueada.
Pós-condição: Recebimento registrado.














5.14	Registrar depósito na conta leilão

Descrição: Este caso de uso tem como finalidade registrar depósitos na conta do leilão.
Evento inicializador: Cliente efetua depósito
Atores: Cliente, Banco
Pré-condição: Cliente Cadastrado
Sequência de eventos:

1.	Cliente efetua deposito na conta bancária do leilão.
2.	Banco notifica sistema que valor foi depositado.
3.	Sistema registra valor depositado
4.	Sistema verifica valor depositado.
5.	Sistema atualiza a conta(leilão) do cliente com o valor depositado.

Extensão:

1.	Banco não notifica sistema passo 2, caso de uso encerrado.
			
Pós-condição: Saldo cliente atualizado.

5.15	Casos de uso do Administrador

O administrador tem acesso a todos Casos de uso do sistema. 
E tem caso de uso específico:
Excluir leilões
Descrição: Este caso de uso tem como finalidade excluir leilões.
Evento inicializador: Administrador solicita leilões ativos.
Atores: Administrador.
Pré-condição:
Sequência de eventos:

6.	Administrador solicita leilões ativos.
7.	Sistema apresenta tela com leilões ativos.
3. Administrador solicita ao sistema exclusão de um leilão.
4. Sistema executa exclusão do leilão e notifica administrador, vendedor.

Extensão:
			
Pós-condição: Exclusão de leilão.



5.16	Enviar notificação de lance

Descrição: Enviar notificação durante o Leilão a todos participantes.
Evento inicializador: Cliente efetuar lance.
Atores: Cliente(comprador).
Pré-condição: Estar autenticado no sistema.
Sequência de eventos:


1.	Cliente efetuar lance.
2.	Sistema recebe lance do cliente.
3.	Sistema verifica a mensagem a ser enviada.
4.	Sistema consulta todos participantes do leilão.
5.	Sistema envia a notificação a todos participantes.
6.	Sistema registra as notificações enviada a todos participantes.

Pós-condição: Notificação enviada.


 
6.	Relação entre Funções do Software e Casos de Uso

Os requisitos do software (contidos no Documento da Visão e Sistema de Leilão virtual – Requisitos do sistema) dão base aos Casos de Uso para que se desenvolva os recursos necessários no sistema. Na tabela mostra a relação entre os requisitos e os casos de uso.

No feature	Features	No caso uso	Casos de Uso
1	Autenticar no sistema	1.1	Autenticar no sistema
		1.2	Recuperar senha
2	Cadastrar cliente (comprador ou vendedor)	2.1	Cadastrar cliente
		2.2	Consultar cliente
		2.3	Alterar cliente
		2.4	Excluir cliente
		2.5	Listar clientes
3	Aprovar cadastro do cliente		Aprovar cadastro
4	Consultar histórico de cliente		
5	Cadastrar leilão	5.1	Cadastrar leilão
		5.2	Consultar leilão
		5.3	Alterar leilão
		5.4	Excluir leilão
		5.5	Listar leilão
6	Cadastrar lote	6.1	Cadastrar lote
		6.2	Consultar lote
		6.3	Alterar lote
		6.4	Excluir lote
		6.5	Listar lotes
7	Abrir leilão		Abrir leilão (permitir lances)
8	Consultar tipo de leilão		
9	Registrar lance		Registrar Lance
10	Listar lances		
11	Cancelar lance		
12	Encerrar leilão		Encerrar leilão
13	Registrar satisfação da compra		
14	Depositar na conta do cliente	14.1	Depositar na conta do cliente
		14.2	Cancelar depósito na loja da conta
15	Confirmar depósito na conta do cliente		Registra depósito na conta
16	Retirar da conta do cliente		
17	Registrar devolução da compra	17.1	Registrar devolução da compra
		17.2	Cancelar devolução da compra
18	Registrar recebimento da devolução	18.1	Registrar recebimento da devolução
		18.2	Cancelar recebimento da devolução
19	Gerar relatório		
20	Integração com bancos		Faltaram os casos de uso
21	Casos de uso do administrador		Excluir leilões
22	Requisitos de segurança		
23	Requisito de usabilidade		
24	Equipamento para acesso		
25	Enviar notificação durante o leilão		Enviar notificação de lance
26	Requisito de tolerância a falhas		
Tabela 2 – Relação entre features e casos de uso.
 
7.	Referências

		Na elaboração desse documento, foi usado os seguintes documentos, que serviram como base:
•	Sistema de Leilão virtual – Requisitos do sistema.
•	Documento da Visão.
Neles contêm a elicitação dos requisitos que serviram para determinar os recursos do software, assim como a definição dos atores que farão uso do sistema.
Além disso, o conteúdo da disciplina apresenta nas aulas e os modelos de documento apresentados pelo docente em sala de aula foi a base tanto para a elaboração desse documento, como para os outros documentos aqui citados.




























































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

