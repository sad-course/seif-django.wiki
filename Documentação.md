# SEIF - Diagrama Entidade Relacionamento
![image](images/MODELO_CONCEITUAL_versao2.png)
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