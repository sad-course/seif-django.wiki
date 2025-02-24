# SEIF - Diagrama Entidade Relacionamento
![image](images/MODELO_CONCEITUAL_versao2.png)
<span>Modelo conceitual implementado com a ferramenta brModelo</span>




# Modelo Lógico
```mermaid

classDiagram
direction BT

class accounts_academicintern {
   varchar registration_number
   varchar association_type
   bigint participant_ptr_id
}
class accounts_participant {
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
   bigint id
}
class accounts_participant_groups {
   bigint participant_id
   integer group_id
   bigint id
}
class accounts_participant_user_permissions {
   bigint participant_id
   integer permission_id
   bigint id
}
class auth_group {
   varchar(150) name
   integer id
}
class auth_group_permissions {
   integer group_id
   integer permission_id
   bigint id
}
class auth_permission {
   varchar(255) name
   integer content_type_id
   varchar(100) codename
   integer id
}
class core_eventsubscription {
   bigint activity_id
   bigint event_id
   bigint participant_id
   uuid attendance_indentifier
   varchar(100) check_in_qr_code
   boolean is_checked_in
   boolean is_subcription_canceled
   bigint id
}
class django_admin_log {
   timestamp with time zone action_time
   text object_id
   varchar(200) object_repr
   smallint action_flag
   text change_message
   integer content_type_id
   bigint user_id
   integer id
}
class django_content_type {
   varchar(100) app_label
   varchar(100) model
   integer id
}
class django_migrations {
   varchar(255) app
   varchar(255) name
   timestamp with time zone applied
   bigint id
}
class django_session {
   text session_data
   timestamp with time zone expire_date
   varchar(40) session_key
}
class management_activity {
   varchar(150) title
   text description
   timestamp with time zone init_date
   timestamp with time zone end_date
   varchar(150) instructor
   interval estimated_duration
   bigint event_id
   boolean is_active
   integer capacity
   bigint activity_type_id
   bigint id
}
class management_activitytype {
   varchar(50) name
   text description
   bigint id
}
class management_certificate {
   timestamp with time zone created_at
   bigint activity_id
   bigint participant_id
   varchar(100) image
   bigint id
}
class management_event {
   varchar(150) title
   text description
   timestamp with time zone init_date
   timestamp with time zone end_date
   varchar(50) status
   bigint created_by_id
   varchar(100) banner
   varchar(50) campus
   text observation
   bigint id
}
class management_event_organizers {
   bigint event_id
   bigint participant_id
   bigint id
}
class management_event_tags {
   bigint event_id
   uuid tag_id
   bigint id
}
class management_tag {
   varchar(50) name
   uuid tag_id
}
class social_auth_association {
   varchar(255) server_url
   varchar(255) handle
   varchar(255) secret
   integer issued
   integer lifetime
   varchar(64) assoc_type
   bigint id
}
class social_auth_code {
   varchar(254) email
   varchar(32) code
   boolean verified
   timestamp with time zone timestamp
   bigint id
}
class social_auth_nonce {
   varchar(255) server_url
   integer timestamp
   varchar(65) salt
   bigint id
}
class social_auth_partial {
   varchar(32) token
   smallint next_step
   varchar(32) backend
   timestamp with time zone timestamp
   jsonb data
   bigint id
}
class social_auth_usersocialauth {
   varchar(32) provider
   varchar(255) uid
   bigint user_id
   timestamp with time zone created
   timestamp with time zone modified
   jsonb extra_data
   bigint id
}

accounts_academicintern  -->  accounts_participant
accounts_participant_groups  -->  accounts_participant
accounts_participant_groups  -->  auth_group
accounts_participant_user_permissions  -->  accounts_participant
accounts_participant_user_permissions  -->  auth_permission
auth_group_permissions  -->  auth_group
auth_group_permissions  -->  auth_permission
auth_permission  -->  django_content_type
core_eventsubscription  -->  accounts_participant
core_eventsubscription  -->  management_activity
core_eventsubscription  -->  management_event
django_admin_log  -->  accounts_participant
django_admin_log  -->  django_content_type
management_activity  -->  management_activitytype
management_activity  -->  management_event
management_certificate  -->  accounts_participant
management_certificate  -->  management_activity
management_event  -->  accounts_participant
management_event_organizers  -->  accounts_participant
management_event_organizers  -->  management_event
management_event_tags  -->  management_event
management_event_tags  -->  management_tag
social_auth_usersocialauth  -->  accounts_participant




```