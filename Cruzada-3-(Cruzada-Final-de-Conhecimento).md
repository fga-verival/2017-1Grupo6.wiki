# 1. Objetivo: 
Testar uma funcionalidade de um software escolhido pelo grupo, descrevendo:
* O requisito da funcionalidade a ser testada
* Quais os focos de qualidade que são importantes de serem testados na funcionalidade
* A estratégia de testes adotada pelo grupo com os níveis, objetivos, técnicas e ambientes de testes a serem usados, além de como será feito o acompanhamento dos testes a serem executados.
* O roteiro dos testes a serem feitos contendo a lista dos casos de testes identificados

# 2. Descrição do software escolhido

Esta seção busca contextualizar o software
para melhorar o entendimento do plano de testes elaborado. Tratam-se de citações sobre:


## 2.1 Área de negócios tratada pelo software
## 2.3 Conteúdo funcional do software 
## 2.4 Funcionalidade escolhida 
## 2.4.1 Especificação do Caso de Uso da funcionalidade escolhida 

### 1.	**Caso de Uso:** UC01 - Manter Tarefa

### 1.1    Breve Descrição

Este caso de uso tem como objetivo descrever as funcionalidades relacionadas a criação de tarefas do Todoist: criação, edição, exclusão, associação de prazo, criação de sub atividades, arquivar, associar a outros projetos, adicionar prioridade, alterar ordem na lista, agendar datas, marcar como concluída e duplicar tarefa.


### 2.    Atores

 Usuário Comum;
 Usuário Premium;

### 3.    Pré-Condições

### 3.1    Acesso ao Sistema

O ator deve estar logado no sistema.

### 3.2	Perfil de Acesso Adequado

O ator deve estar autenticado com suas respectivas permissões de entrada, sendo recuperadas as funcionalidades do sistema de acordo com seu perfil de acesso(Comum ou Premium).

### 4.    Fluxo de Eventos

**4.1    Fluxo Básico – Manter Tarefa**

(P1)     Este caso de uso é iniciado quando o ator clica em algum projeto;

(P2)     O sistema exibe as tarefas criadas para o projeto; [RN1] [RN2]

(P3)     O administrador seleciona a opção desejada [A1][A2][A3][A4][A6][A7][A8][A9][A10][A11]

(P4)     O caso de uso é encerrado.


### 4.2	Fluxos Alternativos

**(A1)   Criar Tarefa**

A partir do passo (P3):

(A1.1)    O sistema exibe os campos: Descrição e Data de conclusão [RN01];

(A1.2)   O ator preenche os campos.   
 
(A1.3)    O ator seleciona a opção “Salvar”(E1);

(A1.4)  O sistema salva as informações preenchidas e retorna ao passo (P3) do fluxo básico;

 
**(A2)   Alterar Tarefa**

A partir do passo (P3):

(A2.1)    O ator clica em um registro da lista de tarefas e aciona a opção “Alterar”;

(A2.2)    O sistema exibe a tela de alteração com os campos habilitados para alterar;

(A2.3)    O ator altera a(s) informação (ões) do registro selecionado;

(A2.4)    O ator seleciona a opção “Salvar”;

(A2.5)    O sistema valida os campos alterados; (E1)

(A2.6)    O sistema salva as informações alteradas;

(A2.7)    O caso de uso retorna ao passo (P3) do fluxo básico.

 
**(A3)   Excluir Tarefa**

A partir do passo (P3):

(A3.1)    O ator seleciona um registro da lista de tarefas e aciona a opção do menu da tarefa de “Excluir Tarefa”;

(A3.2)    O sistema exibe a mensagem [M01]; (A5)

(A3.3)    O ator confirma a mensagem;

(A3.4)    O sistema exclui o registro selecionado;

(A3.5)    O caso de uso retorna ao passo (P3) do fluxo básico.
 
**(A4)   Concluir Tarefa**

A partir do passo (P3):

(A4.1) O ator seleciona um registro da lista de tarefas e clica na combo ao lado esquerdo da descrição da tarefa;

(A4.2) O sistema altera o status da tarefa para concluída e retira a tarefa da lista do projeto e a adiciona a lista de tarefas arquivadas; 

(A4.3)    O caso de uso retorna ao passo (P3) do fluxo básico.
 
**(A5)   Cancelar exclusão**

A partir do passo (A3.2) :

(A5.1)    O ator recusa a mensagem;

(A5.2)    O caso de uso retorna ao passo (P3) do fluxo básico.
 
**(A6)   Agendar Tarefa**

A partir do passo (P3):

(A6.1)    O ator seleciona um registro da lista de tarefas e aciona a opção do menu da tarefa de “Agendar Tarefa”;

(A6.2)    O ator seleciona uma data;

(A6.3)    O sistema altera a data de conclusão da tarefa e calcula o tempo restante para a conclusão da mesma;

(A6.4)    O caso de uso retorna ao passo (P3) do fluxo básico.
 
**(A7)   Adicionar Prioridade**

A partir do passo (P3):

(A7.1) O ator seleciona um registro da lista de tarefas e aciona a opção do menu da tarefa de “Adicionar Prioridade”;

(A7.2)   O ator seleciona uma prioridade;

(A7.3) O sistema altera a prioridade da tarefa;

(A7.4)  O caso de uso retorna ao passo (P3) do fluxo básico.
 
 
**(A8)   Arquivar Tarefa**

A partir do passo (P3):

(A8.1) O ator seleciona um registro da lista de tarefas e aciona a opção do menu da tarefa de “Arquivar Tarefa”;

(A8.3) O sistema retira a tarefa da lista do projeto e a inclui na lista de tarefas arquivadas;

(A8.4)  O caso de uso retorna ao passo (P3) do fluxo básico.
 
 
**(A9)   Duplicar Tarefa**

A partir do passo (P3):

(A9.1) O ator seleciona um registro da lista de tarefas e aciona a opção do menu da tarefa de “Duplicar Tarefa”; (E2)

(A9.2)  O sistema cria uma nova tarefa com dados iguais a tarefa selecionada e a adiciona a lista do projeto;

(A9.3)  O caso de uso retorna ao passo (P3) do fluxo básico.
 
**(A10)   Mover tarefa para outro projeto**

A partir do passo (P3):

(A10.1)  O ator seleciona um registro da lista de tarefas e aciona a opção do menu da tarefa de “Mover Tarefa para outro Projeto”;

(A10.2)    O sistema exibe a lista de projetos cadastrados;

(A10.3)    O ator seleciona um projeto;

(A10.4) O sistema retira a tarefa do projeto atual e a adiciona a lista do projeto selecionado;

(A10.5)    O caso de uso retorna ao passo (P3) do fluxo básico.
 
**(A11)   Exibir lista de tarefas arquivadas**

A partir do passo (P3):

(A11.1)  O ator seleciona a opção de Mostrar Tarefas Arquivadas;

(A11.2)    O sistema exibe a lista de tarefas arquivadas do projeto;

(A11.3)    O caso de uso retorna ao passo (P3) do fluxo básico.
 
### 4.3    Fluxos de Exceção

**(E1)    Campo obrigatório**

No passo (A1.3) ou (A2.5):

(E1.1)	O sistema verifica que existem campos obrigatórios não preenchidos;

(E1.2)	O caso de uso retorna ao passo (A1.1) ou ( A2.2) do fluxo alternativo.
 
**(E2) Funcionalidade “Premium”**
 
No passo (A9.1):

(E1.1)	O sistema verifica que o usuário não possui perfil “Premium” e exibe a mensagem de erro (M2);

(E1.1)	O usuário confirma a mensagem;

(E1.2)	O caso de uso retorna ao passo P3 do fluxo principal.

### 5.    Regras de Negócio

**[RN1]   Informações utilizadas nas telas**

 
| Nome do Campo         | Tipo (Tamanho) | Descrição                                             | Regras do Campo                                                                                                                                                                                                                                                                                                           |
|-----------------------|----------------|-------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [RN1.1]Descrição N.A. | Alfanumérico   | Descrição da Tarefa que deve ser executada            | N.A.                                                                                                                                                                                                                                                                                                                      |
| [RN1.2]Agendamento    | Alfanumérico   | Data de conclusão agendada para a conclusão da tarefa | -Além de datas no formato Ex: 12/01/2018, também deverão ser aceitas as seguintes informações: Amanhã, Hoje, Na próxima semana, No próximo Mês , Nomes da semana e nomes de meses.,- Depois de inserida a data o sistema deverá,deverá calcular o tempo restante em dias para conclusão da tarefa e exibir junto a data.. |
| [RN1.3],Prioridade    | Radio Button   | Nível de prioridade da tarefa                         | Os níveis de prioridade e suas cores são: Nível 1 (Vermelho)Nível 2 (Laranja)Nível 3 (Amarelo)Nível 4 (Branco)O RadioButton de conclusão deverá ser da cor da prioridade selecionada para a tarefa                                                                                                                        |

**[RN2]   Dados da lista de tarefas**

| Nome do Campo         | Obrigatório | Somente Leitura | Observação   |
|-----------------------|-------------|-----------------|--------------|
| [RN2.1]Descrição N.A. | X           |                 | Ver: [RN1.1] |
| [RN2.2]Agendamento    |             |                 | Ver: [RN1.2] |
| [RN2.3]Prioridade    |             |                 | Ver: [RN1.3] |

### 6.   Mensagens
  
**(M01) Mensagem de Exclusão**
 
“Tem certeza que deseja excluir (Nome da Tarefa)”? 
 
 
**(M02) Premium**
 
“ Você descobriu o recurso duplicar tarefas! 
Otimize seu tempo ao criar cópias de suas tarefas. 
 Duplicar tarefas é um recurso premium!!”  


# 3. Estratégia de testes para a funcionalidade escolhida 
## 3.1 Níveis de testes
## 3.2 Tipos de testes
## 3.3 Técnicas usadas
## 3.4 Ferramentas usadas
## 3.5 Ambientes de testes a serem estabelecidos
## 3.6 Roteiro de testes 
(indiquem como foram construídos os casos de testes è comem
com as ideias de testes e discutam os casos de testes estabelecidos. Atentem para
o template discutido em sala de aula. Caso existam melhorias no template discutam 