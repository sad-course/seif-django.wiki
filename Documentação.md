# SEIF - Diagrama Entidade Relacionamento
![image](images/ERD_SEIF.jpeg)
<span>Modelo conceitual implementado com a ferramenta brModelo</span>



# Modelo Lógico
```mermaid


classDiagram
direction BT

class accounts_academicintern {
   PK bigint participant_ptr_id
   varchar registration_number
   varchar association_type
}
class accounts_participant {
   PK bigint id
   varchar(128) password
   timestamp with time zone last_login
   boolean is_superuser
   varchar(150) first_name
   varchar(150) last_name
   boolean is_staff
   boolean is_active
   timestamp with time zone date_joined
   varchar(150) username
   varchar(170) email
   varchar(11) cpf
   varchar(16) phone
   varchar(100) avatar
}
class accounts_participant_groups {
   PK bigint id
   FK bigint participant_id
   FK integer group_id
}
class accounts_participant_user_permissions {
   PK bigint id
   FK bigint participant_id
   FK integer permission_id
}
class auth_group {
   PK integer id
   varchar(150) name
}
class auth_group_permissions {
   PK bigint id
   FK integer group_id
   FK integer permission_id
}
class auth_permission {
   PK integer id
   varchar(255) name
   FK integer content_type_id
   varchar(100) codename
}
class core_eventsubscription {
   PK bigint id
   FK bigint activity_id
   FK bigint event_id
   FK bigint participant_id
   uuid attendance_indentifier
}

%% Relationships (FKs)
accounts_academicintern  -->  accounts_participant : participant_ptr_id
accounts_participant_groups  -->  accounts_participant : participant_id
accounts_participant_groups  -->  auth_group : group_id
accounts_participant_user_permissions  -->  accounts_participant : participant_id
accounts_participant_user_permissions  -->  auth_permission : permission_id
auth_group_permissions  -->  auth_group : group_id
auth_group_permissions  -->  auth_permission : permission_id
auth_permission  -->  django_content_type : content_type_id
core_eventsubscription  -->  accounts_participant : participant_id
core_eventsubscription  -->  management_activity : activity_id
core_eventsubscription  -->  management_event : event_id
django_admin_log  -->  accounts_participant : user_id
django_admin_log  -->  django_content_type : content_type_id
management_activity  -->  management_activitytype : activity_type_id
management_activity  -->  management_event : event_id
management_certificate  -->  accounts_participant : participant_id
management_certificate  -->  management_activity : activity_id
management_event  -->  accounts_participant : created_by_id
management_event_organizers  -->  accounts_participant : participant_id
management_event_organizers  -->  management_event : event_id
management_event_tags  -->  management_event : event_id
management_event_tags  -->  management_tag : tag_id
social_auth_usersocialauth  -->  accounts_participant : user_id

```
<span>Modelo lógico implementado com Mermaid Live Editor, com diagrama gerado a partir do DataGrip</span>

---

# Diagrama de Classe

![SEIF](https://github.com/user-attachments/assets/dd39aee3-b048-4f42-8aa8-0d1098b90d22)

--- 
# Casos de Uso

### CASO DE USO - BAIXAR CERTIFICADOS
**NOME**  
BAIXAR CERTIFICADOS

**DESCRIÇÃO SUCINTA**  
Usuário faz o download de um ou mais certificados.

**ATORES**  
Participante

**PRÉ-CONDIÇÕES**  
- Tenha cadastro ativo no sistema;  
- Tenha participado de alguma atividade no evento.

**FLUXO BÁSICO**  
1. [IN] O participante realiza login  
2. [OUT] O sistema redireciona para a página inicial  
3. [IN] O participante acessa a opção “Meus Certificados”  
4. [OUT] O sistema lista os certificados disponíveis de eventos em que participou  
5. [IN] O participante seleciona um ou todos os certificados para baixar  
6. [OUT] O sistema solicita acesso ao sistema de arquivos  
7. [IN] O participante permite que o sistema tenha acesso  
8. [OUT] O sistema realiza a transferência do(s) certificado(s) para o sistema de arquivos do participante

**EXCEÇÕES**  
**Exceção 1a: Participante não logado**  
1a.1. [IN] O participante informa credenciais para logar no sistema  
Retorna ao passo 2.

**Exceção 1b: Participante não possui cadastro ativo**  
1b.1. [IN] O participante informa dados para cadastro  
Avança para o passo 2.

**Exceção 7a: O participante não permite o acesso ao sistema de arquivos**  
7a.1 [OUT] O sistema informa que não é possível descarregar os arquivos, porque não possui permissão do participante (navegador)  
7a.2 [IN] O participante acessa as permissões do navegador e concede a permissão ao sistema.  
Avança para o passo 8.

**REQUISITOS ASSOCIADOS**  
AUTENTICAR


---

### CASO DE USO - Analisar dados Estatísticos dos Eventos
**NOME**  
Analisar dados Estatísticos dos Eventos

**DESCRIÇÃO SUCINTA**  
O Organizador visualiza dados estatísticos sobre os eventos criados por ele.

**ATORES**  
Organizador

**PRÉ-CONDIÇÕES**  
- Tenha cadastro ativo no sistema;  
- Tenha pelo menos um evento publicado.

**FLUXO BÁSICO**  
1. [IN] O organizador realiza login  
2. [OUT] O sistema redireciona para a página inicial  
3. [IN] O organizador acessa o espaço de “Gerenciamento de Eventos”  
4. [OUT] O sistema redireciona para a interface administrativa  
5. [IN] O organizador seleciona a opção de listar o panorama analítico  
6. [OUT] O sistema exibe um gráfico principal e uma listagem de eventos realizados

**REQUISITOS ASSOCIADOS**  
AUTENTICAR  
CRIAR EVENTO


---

### CASO DE USO - AVALIAR SOLICITAÇÕES
**NOME**  
GERENCIAR SOLICITAÇÕES

**DESCRIÇÃO SUCINTA**  
O administrador visualiza e analisa as solicitações de publicações de eventos para ser deferidos ou não.

**ATORES**  
Administrador

**PRÉ-CONDIÇÕES**  
- Tenha cadastro ativo no sistema;

**FLUXO BÁSICO**  
1. [IN] O administrador realiza login  
2. [OUT] O sistema redireciona para a página inicial  
3. [IN] O administrador acessa o espaço de “Solicitações”  
4. [OUT] O sistema redireciona para a listagem de solicitações  
5. [IN] O administrador seleciona o evento e analisa a solicitação  
6. [IN] O administrador escreve observações e defere ou não a solicitação  
7. [OUT] O sistema exibe mensagem de estado sobre a ação

**EXCEÇÕES**  
**Exceção 1a: Participante não logado**  
1a.1. [IN] O participante informa credenciais para logar no sistema  
Retorna ao passo 2.

**Exceção 6a: O administrador não informa observação para a solicitação de publicação do evento**  
6a.1 [OUT] O sistema informa que não é possível concluir a operação sem que ele informe a observação  
6a.2 [IN] O administrador preenche o campo de observação  
Avança para o passo 7.


---

### CASO DE USO - GERENCIAR INSCRIÇÕES EM EVENTOS
**NOME**  
GERENCIAR INSCRIÇÕES EM EVENTOS

**DESCRIÇÃO SUCINTA**  
Usuário pode se inscrever ou cancelar inscrição em eventos

**ATORES**  
Participantes

**PRÉ-CONDIÇÕES**  
- Tenha cadastro ativo na plataforma  
- O evento esteja ativo e permitindo inscrições

**FLUXO BÁSICO**  
1. [IN] Participante seleciona o evento  
2. [OUT] O sistema informa as informações do evento e atividades disponíveis  
3. [IN] O participante seleciona as atividades que deseja participar.  
4. [OUT] O sistema redireciona o participante para a página ‘meus eventos’, mostrando o atual evento inscrito.  
5. [IN] O participante visualiza os detalhes de sua inscrição, podendo editar ou cancelar sua inscrição.

**EXCEÇÕES**  
**Exceção 1a: Participante não cadastrado**  
1a.1. [IN] O participante deve informar nome, email, senha, cpf e telefone.  
Retorna ao passo 1.

**REQUISITOS ASSOCIADOS**  
AUTENTICAR  
SELECIONAR EVENTO


---

### CASO DE USO - Pesquisar Evento
**NOME**  
Pesquisar Evento

**DESCRIÇÃO SUCINTA**  
O usuário pode fazer pesquisas sobre eventos no sistema, além de poder aplicar filtros para reduzir a categorias envolvendo o campus, tipo de evento e status do evento.

**ATORES**  
Participantes  
Organizadores  
Administradores

**PRÉ-CONDIÇÕES**  
Existam eventos cadastrados no sistema

**FLUXO BÁSICO**  
1. [IN] O usuário acessa o campo de “Pesquisar Eventos” no sistema.  
2. [OUT] O sistema exibe o campo de busca e os filtros disponíveis.  
3. [IN] O usuário insere o termo no campo de pesquisa e clica em buscar, ou apertar a tecla enter.  
4. [OUT] O sistema processa as informações e apresenta uma lista com eventos que possuam os termos.  
5. [IN] O cliente seleciona um ou mais filtros e aplica na pesquisa.  
6. [OUT] O sistema exibe uma lista de eventos que possuam esses dados como critérios.  
7. [IN] O usuário pode clicar em um evento da lista que foi exibida após a pesquisa.  
8. [OUT] O sistema carrega os detalhes do evento.

**EXCEÇÕES**  
**Exceção 5a: O usuário não seleciona nenhum filtro**  
5a.1. [OUT] O sistema retorna todos os eventos correspondentes ao termo informado ou, na ausência de termo, exibe todos os eventos cadastrados.  
Avança para o passo 7.

**Exceção 6a: Não é encontrado nenhum resultado**  
6a.1. [OUT] O sistema envia uma mensagem de: “Evento não encontrado”.  
6a.2 [IN] O usuário insere outro dado no campo de pesquisa.  
Retorna ao passo 6.

**REQUISITOS ASSOCIADOS**  
SELECIONAR EVENTO


---

### CASO DE USO - Criar Evento
**NOME**  
Criar Evento

**DESCRIÇÃO SUCINTA**  
Permite que organizadores e administradores criem eventos, editem informações de eventos existentes e gerenciem detalhes como: nome, data, atividades, local e status.

**ATORES**  
Organizadores  
Administradores

**PRÉ-CONDIÇÕES**  
- O usuário deve estar cadastrado no sistema  
- Deve ter as devidas permissões para gerenciar e criar eventos, ser organizador ou administrador

**FLUXO BÁSICO**  
1. [IN] O organizador cria um evento preenchendo um formulário com: nome, descrição, data, local, status e atividades.  
2. [OUT] O sistema cria o evento e os devidos dados são inseridos no banco de dados.  
3. [IN] O organizador acessa os eventos que ele criou em seu painel administrativo.  
4. [OUT] O sistema exibe os eventos em uma tabela.  
5. [IN] O organizador altera as informações desejadas no evento.  
6. [OUT] O sistema atualiza as alterações no banco de dados.  
7. [IN] O organizador exclui ou cancela o evento.  
8. [OUT] O sistema dispõe essas opções.  
9. [IN] O organizador acessa a lista de eventos e altera o status do evento desejado.  
10. [OUT] O sistema modifica o status do evento.

**EXCEÇÕES**  
**Exceção 1a: O organizador não preenche corretamente o formulário ou ele deixa campos vazios.**  
1a.1 [OUT] O sistema exibe mensagens de alerta e destaca os campos em branco ou incorretos.  
Retorna ao passo 1.

**Exceção 9a: O organizador esquece de atualizar o status do evento ao final do evento**  
9a.1. [OUT] O sistema modifica automaticamente o status para finalizado ao final do evento.  
Avança para o passo 10.

**REQUISITOS ASSOCIADOS**  
AUTENTICAR  
SELECIONAR EVENTO  
GERENCIAR USUÁRIOS  
GERENCIAR ORGANIZADORES  
GERENCIAR SOLICITAÇÕES


---

### CASO DE USO - GERENCIAR PARTICIPANTES
**NOME**  
GERENCIAR PARTICIPANTES

**DESCRIÇÃO SUCINTA**  
Usuário pode visualizar participantes

**ATORES**  
Organizadores, Administradores

**PRÉ-CONDIÇÕES**  
- Tenha cadastro ativo na plataforma  
- Tenha permissões de organizador ou administrador

**FLUXO BÁSICO**  
1. [IN] Usuário visualiza listagem dos participantes de cada evento  
2. [OUT] O sistema exibe dados sobre os participantes  
3. [IN] O usuário pode filtrar ou editar essas informações

**EXCEÇÕES**  
**Exceção 1a: Nenhum participante encontrado**  
1a.1 [OUT] O sistema exibe a mensagem “Nenhum participante encontrado”

**REQUISITOS ASSOCIADOS**  
AUTENTICAR  
GERENCIAR USUÁRIOS  

### CASO DE USO - GERENCIAR SOLICITAÇÕES DE CRIAÇÃO DE EVENTOS
**NOME**  
Gerenciar Solicitações de Criação de Eventos

**DESCRIÇÃO SUCINTA**  
Permite o gerenciamento de solicitações para a criação de eventos, onde os administradores irão analisar as solicitações, aprová-las e conceder acesso de organizador ao solicitante.

**ATORES**  
Participantes  
Administradores

**PRÉ-CONDIÇÕES**  
- O usuário deve estar cadastrado no sistema  
- Deve ter as devidas permissões para gerenciar as solicitações, sendo um administrador

**FLUXO BÁSICO**  
1. [IN] Um participante solicita a criação do evento enviando um formulário de solicitação contendo os dados de nome, descrição, data, local, status, organizadores e atividades.  
2. [OUT] Um administrador irá analisar a solicitação e averiguar se ela é válida e dar permissão de organizador para o usuário.  
3. [IN] O participante pode monitorar o status das suas solicitações.  
4. [OUT] O sistema exibe os detalhes das solicitações em uma aba específica.  
5. [IN] O participante pode cancelar solicitações.  
6. [OUT] O sistema irá excluir a solicitação em questão do banco de dados.  
7. [IN] O administrador pode visualizar as solicitações em andamento e aceitá-las ou recusá-las.  
8. [OUT] O sistema exibe uma tabela com as solicitações pendentes.  
9. [IN] O administrador pode clicar na solicitação para visualizar os detalhes.  
10. [OUT] O sistema exibe os detalhes que foram colocados no formulário de solicitação que o participante fez.

**EXCEÇÕES**  
**Exceção 1a: O participante não preenche corretamente o formulário ou ele deixa campos vazios.**  
1a.1 [OUT] O sistema exibe mensagens de alerta e destaca os campos em branco ou incorretos.  
Retorna ao passo 1.

**Exceção 1b: O participante envia diversos formulários seguidos.**  
1b.1 [OUT] O sistema analisa se os formulários são iguais, se sim, serão dados como rejeitados.  
1b.2 [OUT] O sistema analisa se os formulários são iguais, se não, serão enviados para análise.  
Avança para o passo 2.

**REQUISITOS ASSOCIADOS**  
AUTENTICAR  
SELECIONAR EVENTO  
GERENCIAR USUÁRIOS  
GERENCIAR ORGANIZADORES  
GERENCIAR SOLICITAÇÕES


---

### CASO DE USO - GERENCIAR PERFIL
**NOME**  
Gerenciar Perfil

**DESCRIÇÃO SUCINTA**  
Qualquer usuário pode acessar seu perfil e verificar ou alterar suas informações.

**ATORES**  
Qualquer usuário

**PRÉ-CONDIÇÕES**  
- Tenha cadastro ativo na plataforma

**FLUXO BÁSICO**  
1. [IN] Usuário seleciona perfil  
2. [OUT] O sistema informa as informações sobre seu perfil, com foto, nome e até eventos publicados (se houver).  
3. [IN] O usuário seleciona mudar senha.  
4. [OUT] O sistema abre um modal com formulário para alteração da senha.  
5. [IN] O participante pode sair da conta  
6. [OUT] O sistema redireciona o usuário para a tela principal com a conta desligada.

**EXCEÇÕES**  
**Exceção 1a: Participante não cadastrado**  
1a.1 [IN] O participante deve informar nome, email, senha, CPF e telefone.  
Retorna ao passo 1.

**REQUISITOS ASSOCIADOS**  
AUTENTICAR  
SELECIONAR PERFIL


---

# Diagrama de Sequência

### Login
![login](images/sequence_diagram/diagrama_de_sequencia_login.PNG)


### Criar Evento
![criar_evento](images/sequence_diagram/diagrama_de_sequencia_criar_evento.PNG)


### Baixar Certificado
![baixar_certificado](images/sequence_diagram/diagrama_de_sequencia_baixar_certificados.PNG)

### Gerenciar Inscrições
![gerenciar_inscricoes](images/sequence_diagram/diagrama_de_sequencia_gerenciar_inscrições.PNG)

### Gerenciar Solicitações
![gerenciar_solicitacoes](images/sequence_diagram/diagrama_de_sequencia_gerenciar_solicitações.PNG)

### Gerenciar Participantes
![gerenciar_participantes](images/sequence_diagram/diagrama_de_sequencia_gerenciar_participantes.PNG)

### Gerenciar Perfil
![gerenciar_perfil](images/sequence_diagram/diagrama_de_sequencia_gerenciar_perfil.PNG)

### Pesquisar Evento
![pesquisar_evento](images/sequence_diagram/diagrama_de_sequencia_pesquisar_evento.PNG)

### Análise de Dados Estatísticos
![analise_dados](images/sequence_diagram/diagrama_de_sequencia_analise_dados_estatisticos.PNG)