**Add space between items in your view:**

Before: https://docs.google.com/file/d/0B9QQVjpIBnoANHFHaW13dEs1amM/edit?usp=drivesdk
1. Edit view
2. Add field
3. Add field "Global: Custom text"
4. Apply
5. Uncheck “create label”
6. Add <br /> into the text area
7. Apply
8. Save 
After: https://www.socalgrantmakers.org/affinity-and-funder-group-events 

**View: Contacts without Connections (allows you to see if contact's are in drupal without proper connections to accounts (orgs)**
$view = new view();
$view->name = 'contacts_wout_connections';
$view->description = '';
$view->tag = 'default';
$view->base_table = 'redhen_contact';
$view->human_name = 'Contacts w/out Connections';
$view->core = 7;
$view->api_version = '3.0';
$view->disabled = FALSE; /* Edit this to true to make a default view disabled initially */

/* Display: Master */
$handler = $view->new_display('default', 'Master', 'default');
$handler->display->display_options['title'] = 'Contacts without Connections';
$handler->display->display_options['use_more_always'] = FALSE;
$handler->display->display_options['access']['type'] = 'none';
$handler->display->display_options['cache']['type'] = 'none';
$handler->display->display_options['query']['type'] = 'views_query';
$handler->display->display_options['exposed_form']['type'] = 'basic';
$handler->display->display_options['pager']['type'] = 'full';
$handler->display->display_options['pager']['options']['items_per_page'] = '25';
$handler->display->display_options['style_plugin'] = 'table';
$handler->display->display_options['style_options']['columns'] = array(
  'first_name' => 'first_name',
  'last_name' => 'last_name',
  'redhen_contact_email' => 'redhen_contact_email',
  'field_account' => 'field_account',
  'contact_id_2' => 'contact_id_2',
  'uid' => 'uid',
  'uid_1' => 'uid_1',
  'status' => 'status',
  'login' => 'login',
  'field_membership_status' => 'field_membership_status',
);
$handler->display->display_options['style_options']['default'] = 'login';
$handler->display->display_options['style_options']['info'] = array(
  'first_name' => array(
    'sortable' => 1,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'last_name' => array(
    'sortable' => 1,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'redhen_contact_email' => array(
    'sortable' => 1,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'field_account' => array(
    'sortable' => 1,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'contact_id_2' => array(
    'sortable' => 0,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'uid' => array(
    'sortable' => 0,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'uid_1' => array(
    'sortable' => 0,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'status' => array(
    'sortable' => 0,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'login' => array(
    'sortable' => 1,
    'default_sort_order' => 'desc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
  'field_membership_status' => array(
    'sortable' => 1,
    'default_sort_order' => 'asc',
    'align' => '',
    'separator' => '',
    'empty_column' => 0,
  ),
);
/* Relationship: Contact: Organization */
$handler->display->display_options['relationships']['redhen_org']['id'] = 'redhen_org';
$handler->display->display_options['relationships']['redhen_org']['table'] = 'redhen_contact';
$handler->display->display_options['relationships']['redhen_org']['field'] = 'redhen_org';
/* Relationship: User: Contact User */
$handler->display->display_options['relationships']['uid']['id'] = 'uid';
$handler->display->display_options['relationships']['uid']['table'] = 'redhen_contact_user';
$handler->display->display_options['relationships']['uid']['field'] = 'uid';
/* Relationship: Contact: Relation: Organizational affiliation (redhen_contact → relation) */
$handler->display->display_options['relationships']['relation_base_left_redhen_affiliation']['id'] = 'relation_base_left_redhen_affiliation';
$handler->display->display_options['relationships']['relation_base_left_redhen_affiliation']['table'] = 'redhen_contact';
$handler->display->display_options['relationships']['relation_base_left_redhen_affiliation']['field'] = 'relation_base_left_redhen_affiliation';
$handler->display->display_options['relationships']['relation_base_left_redhen_affiliation']['r_index'] = '-1';
$handler->display->display_options['relationships']['relation_base_left_redhen_affiliation']['entity_deduplication_left'] = 0;
/* Field: Contact: First name */
$handler->display->display_options['fields']['first_name']['id'] = 'first_name';
$handler->display->display_options['fields']['first_name']['table'] = 'redhen_contact';
$handler->display->display_options['fields']['first_name']['field'] = 'first_name';
/* Field: Contact: Last name */
$handler->display->display_options['fields']['last_name']['id'] = 'last_name';
$handler->display->display_options['fields']['last_name']['table'] = 'redhen_contact';
$handler->display->display_options['fields']['last_name']['field'] = 'last_name';
/* Field: Contact: Email */
$handler->display->display_options['fields']['redhen_contact_email']['id'] = 'redhen_contact_email';
$handler->display->display_options['fields']['redhen_contact_email']['table'] = 'field_data_redhen_contact_email';
$handler->display->display_options['fields']['redhen_contact_email']['field'] = 'redhen_contact_email';
$handler->display->display_options['fields']['redhen_contact_email']['element_default_classes'] = FALSE;
$handler->display->display_options['fields']['redhen_contact_email']['type'] = 'redhen_email_primary';
/* Field: Contact: Organization */
$handler->display->display_options['fields']['field_account']['id'] = 'field_account';
$handler->display->display_options['fields']['field_account']['table'] = 'field_data_field_account';
$handler->display->display_options['fields']['field_account']['field'] = 'field_account';
$handler->display->display_options['fields']['field_account']['settings'] = array(
  'link' => 0,
);
/* Field: Contact: Contact ID */
$handler->display->display_options['fields']['contact_id_2']['id'] = 'contact_id_2';
$handler->display->display_options['fields']['contact_id_2']['table'] = 'redhen_contact';
$handler->display->display_options['fields']['contact_id_2']['field'] = 'contact_id';
$handler->display->display_options['fields']['contact_id_2']['label'] = 'Edit RedHen Contact';
$handler->display->display_options['fields']['contact_id_2']['alter']['alter_text'] = TRUE;
$handler->display->display_options['fields']['contact_id_2']['alter']['text'] = 'Edit RedHen Contact';
$handler->display->display_options['fields']['contact_id_2']['alter']['make_link'] = TRUE;
$handler->display->display_options['fields']['contact_id_2']['alter']['path'] = 'redhen/contact/[contact_id_2]';
$handler->display->display_options['fields']['contact_id_2']['separator'] = '';
/* Field: User: Contact User UID */
$handler->display->display_options['fields']['uid']['id'] = 'uid';
$handler->display->display_options['fields']['uid']['table'] = 'redhen_contact_user';
$handler->display->display_options['fields']['uid']['field'] = 'uid';
$handler->display->display_options['fields']['uid']['exclude'] = TRUE;
$handler->display->display_options['fields']['uid']['separator'] = '';
/* Field: User: Contact User UID */
$handler->display->display_options['fields']['uid_1']['id'] = 'uid_1';
$handler->display->display_options['fields']['uid_1']['table'] = 'redhen_contact_user';
$handler->display->display_options['fields']['uid_1']['field'] = 'uid';
$handler->display->display_options['fields']['uid_1']['label'] = 'Edit Drual User';
$handler->display->display_options['fields']['uid_1']['alter']['alter_text'] = TRUE;
$handler->display->display_options['fields']['uid_1']['alter']['text'] = 'Edit Drupal Account';
$handler->display->display_options['fields']['uid_1']['alter']['make_link'] = TRUE;
$handler->display->display_options['fields']['uid_1']['alter']['path'] = 'user/[uid]';
/* Field: User: Active */
$handler->display->display_options['fields']['status']['id'] = 'status';
$handler->display->display_options['fields']['status']['table'] = 'users';
$handler->display->display_options['fields']['status']['field'] = 'status';
$handler->display->display_options['fields']['status']['relationship'] = 'uid';
/* Field: User: Last login */
$handler->display->display_options['fields']['login']['id'] = 'login';
$handler->display->display_options['fields']['login']['table'] = 'users';
$handler->display->display_options['fields']['login']['field'] = 'login';
$handler->display->display_options['fields']['login']['relationship'] = 'uid';
$handler->display->display_options['fields']['login']['date_format'] = 'short';
/* Field: Field: Membership Status */
$handler->display->display_options['fields']['field_membership_status']['id'] = 'field_membership_status';
$handler->display->display_options['fields']['field_membership_status']['table'] = 'field_data_field_membership_status';
$handler->display->display_options['fields']['field_membership_status']['field'] = 'field_membership_status';
/* Filter criterion: Contact: First name */
$handler->display->display_options['filters']['first_name']['id'] = 'first_name';
$handler->display->display_options['filters']['first_name']['table'] = 'redhen_contact';
$handler->display->display_options['filters']['first_name']['field'] = 'first_name';
$handler->display->display_options['filters']['first_name']['operator'] = 'contains';
$handler->display->display_options['filters']['first_name']['exposed'] = TRUE;
$handler->display->display_options['filters']['first_name']['expose']['operator_id'] = 'first_name_op';
$handler->display->display_options['filters']['first_name']['expose']['label'] = 'First name';
$handler->display->display_options['filters']['first_name']['expose']['operator'] = 'first_name_op';
$handler->display->display_options['filters']['first_name']['expose']['identifier'] = 'first_name';
$handler->display->display_options['filters']['first_name']['expose']['remember_roles'] = array(
  2 => '2',
  1 => 0,
  3 => 0,
  5 => 0,
  6 => 0,
  4 => 0,
);
/* Filter criterion: Contact: Last name */
$handler->display->display_options['filters']['last_name']['id'] = 'last_name';
$handler->display->display_options['filters']['last_name']['table'] = 'redhen_contact';
$handler->display->display_options['filters']['last_name']['field'] = 'last_name';
$handler->display->display_options['filters']['last_name']['operator'] = 'contains';
$handler->display->display_options['filters']['last_name']['exposed'] = TRUE;
$handler->display->display_options['filters']['last_name']['expose']['operator_id'] = 'last_name_op';
$handler->display->display_options['filters']['last_name']['expose']['label'] = 'Last name';
$handler->display->display_options['filters']['last_name']['expose']['operator'] = 'last_name_op';
$handler->display->display_options['filters']['last_name']['expose']['identifier'] = 'last_name';
$handler->display->display_options['filters']['last_name']['expose']['remember_roles'] = array(
  2 => '2',
  1 => 0,
  3 => 0,
  5 => 0,
  6 => 0,
  4 => 0,
);
/* Filter criterion: Contact: Email (redhen_contact_email) */
$handler->display->display_options['filters']['redhen_contact_email_value']['id'] = 'redhen_contact_email_value';
$handler->display->display_options['filters']['redhen_contact_email_value']['table'] = 'field_data_redhen_contact_email';
$handler->display->display_options['filters']['redhen_contact_email_value']['field'] = 'redhen_contact_email_value';
$handler->display->display_options['filters']['redhen_contact_email_value']['operator'] = 'contains';
$handler->display->display_options['filters']['redhen_contact_email_value']['exposed'] = TRUE;
$handler->display->display_options['filters']['redhen_contact_email_value']['expose']['operator_id'] = 'redhen_contact_email_value_op';
$handler->display->display_options['filters']['redhen_contact_email_value']['expose']['label'] = 'Email';
$handler->display->display_options['filters']['redhen_contact_email_value']['expose']['operator'] = 'redhen_contact_email_value_op';
$handler->display->display_options['filters']['redhen_contact_email_value']['expose']['identifier'] = 'redhen_contact_email_value';
$handler->display->display_options['filters']['redhen_contact_email_value']['expose']['remember_roles'] = array(
  2 => '2',
  1 => 0,
  3 => 0,
  5 => 0,
  6 => 0,
  4 => 0,
);
/* Filter criterion: Relation: Connection Status (redhen_relation_status) */
$handler->display->display_options['filters']['redhen_relation_status_value']['id'] = 'redhen_relation_status_value';
$handler->display->display_options['filters']['redhen_relation_status_value']['table'] = 'field_data_redhen_relation_status';
$handler->display->display_options['filters']['redhen_relation_status_value']['field'] = 'redhen_relation_status_value';
$handler->display->display_options['filters']['redhen_relation_status_value']['relationship'] = 'relation_base_left_redhen_affiliation';
$handler->display->display_options['filters']['redhen_relation_status_value']['operator'] = 'empty';
/* Filter criterion: User: Active */
$handler->display->display_options['filters']['status']['id'] = 'status';
$handler->display->display_options['filters']['status']['table'] = 'users';
$handler->display->display_options['filters']['status']['field'] = 'status';
$handler->display->display_options['filters']['status']['relationship'] = 'uid';
$handler->display->display_options['filters']['status']['value'] = '1';

/* Display: Page */
$handler = $view->new_display('page', 'Page', 'page');
$handler->display->display_options['path'] = 'redhen/contact/contacts-without-orgs';
$handler->display->display_options['menu']['type'] = 'normal';
$handler->display->display_options['menu']['title'] = 'Contacts without Connections';
$handler->display->display_options['menu']['weight'] = '0';
$handler->display->display_options['menu']['context'] = 0;


**View: Jobs board (as a view instead of bean)**
$view = new view();
$view->name = 'jobs_board';
$view->description = '';
$view->tag = 'default';
$view->base_table = 'node';
$view->human_name = 'Jobs Board';
$view->core = 7;
$view->api_version = '3.0';
$view->disabled = FALSE; /* Edit this to true to make a default view disabled initially */

/* Display: Master */
$handler = $view->new_display('default', 'Master', 'default');
$handler->display->display_options['title'] = 'Job Board';
$handler->display->display_options['use_more_always'] = FALSE;
$handler->display->display_options['access']['type'] = 'perm';
$handler->display->display_options['cache']['type'] = 'none';
$handler->display->display_options['query']['type'] = 'views_query';
$handler->display->display_options['exposed_form']['type'] = 'basic';
$handler->display->display_options['pager']['type'] = 'full';
$handler->display->display_options['pager']['options']['items_per_page'] = '10';
$handler->display->display_options['style_plugin'] = 'list';
$handler->display->display_options['row_plugin'] = 'fields';
$handler->display->display_options['row_options']['inline'] = array(
  'title' => 'title',
  'created' => 'created',
);
/* Field: Content: Title */
$handler->display->display_options['fields']['title']['id'] = 'title';
$handler->display->display_options['fields']['title']['table'] = 'node';
$handler->display->display_options['fields']['title']['field'] = 'title';
$handler->display->display_options['fields']['title']['label'] = '';
$handler->display->display_options['fields']['title']['alter']['word_boundary'] = FALSE;
$handler->display->display_options['fields']['title']['alter']['ellipsis'] = FALSE;
$handler->display->display_options['fields']['title']['element_type'] = 'h2';
$handler->display->display_options['fields']['title']['element_label_colon'] = FALSE;
/* Field: Content: Related Organizations */
$handler->display->display_options['fields']['field_organization']['id'] = 'field_organization';
$handler->display->display_options['fields']['field_organization']['table'] = 'field_data_field_organization';
$handler->display->display_options['fields']['field_organization']['field'] = 'field_organization';
$handler->display->display_options['fields']['field_organization']['element_type'] = 'strong';
$handler->display->display_options['fields']['field_organization']['hide_empty'] = TRUE;
$handler->display->display_options['fields']['field_organization']['settings'] = array(
  'link' => 1,
);
$handler->display->display_options['fields']['field_organization']['delta_offset'] = '0';
/* Field: Content: Post date */
$handler->display->display_options['fields']['created']['id'] = 'created';
$handler->display->display_options['fields']['created']['table'] = 'node';
$handler->display->display_options['fields']['created']['field'] = 'created';
$handler->display->display_options['fields']['created']['element_type'] = 'em';
$handler->display->display_options['fields']['created']['element_wrapper_type'] = 'div';
$handler->display->display_options['fields']['created']['date_format'] = 'event_date';
/* Field: Content: Body */
$handler->display->display_options['fields']['body']['id'] = 'body';
$handler->display->display_options['fields']['body']['table'] = 'field_data_body';
$handler->display->display_options['fields']['body']['field'] = 'body';
$handler->display->display_options['fields']['body']['label'] = '';
$handler->display->display_options['fields']['body']['element_label_colon'] = FALSE;
$handler->display->display_options['fields']['body']['type'] = 'text_summary_or_trimmed';
$handler->display->display_options['fields']['body']['settings'] = array(
  'trim_length' => '600',
);
/* Sort criterion: Content: Post date */
$handler->display->display_options['sorts']['created']['id'] = 'created';
$handler->display->display_options['sorts']['created']['table'] = 'node';
$handler->display->display_options['sorts']['created']['field'] = 'created';
$handler->display->display_options['sorts']['created']['order'] = 'DESC';
/* Filter criterion: Content: Published */
$handler->display->display_options['filters']['status']['id'] = 'status';
$handler->display->display_options['filters']['status']['table'] = 'node';
$handler->display->display_options['filters']['status']['field'] = 'status';
$handler->display->display_options['filters']['status']['value'] = 1;
$handler->display->display_options['filters']['status']['group'] = 1;
$handler->display->display_options['filters']['status']['expose']['operator'] = FALSE;
/* Filter criterion: Content: Type */
$handler->display->display_options['filters']['type']['id'] = 'type';
$handler->display->display_options['filters']['type']['table'] = 'node';
$handler->display->display_options['filters']['type']['field'] = 'type';
$handler->display->display_options['filters']['type']['value'] = array(
  'resource' => 'resource',
);
/* Filter criterion: Content: Resource Type (field_resource_type) */
$handler->display->display_options['filters']['field_resource_type_tid']['id'] = 'field_resource_type_tid';
$handler->display->display_options['filters']['field_resource_type_tid']['table'] = 'field_data_field_resource_type';
$handler->display->display_options['filters']['field_resource_type_tid']['field'] = 'field_resource_type_tid';
$handler->display->display_options['filters']['field_resource_type_tid']['value'] = array(
  0 => '82',
);
$handler->display->display_options['filters']['field_resource_type_tid']['vocabulary'] = 'resource_type';

/* Display: Page */
$handler = $view->new_display('page', 'Page', 'page');
$handler->display->display_options['path'] = 'jobs';
