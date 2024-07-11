![image](https://github.com/TomArbaugh/BalancedWorkspace/blob/main/docs/images/Most_UP_TO_DATE_schema.jpeg)

Table users { //employee
  id integer [primary key]
  username varchar [not null, unique]
  hashedPassword varchar [not null]
  email varchar [not null, unique]
}

Table customers {
  id integer [primary key, not null]
  user_id integer [not null, ref: > users.id]
  name varchar [not null]
  email varchar [not null]
}

Table tickets {
  id integer [primary key]
  user_id integer [not null, ref: > users.id]
  customer_id integer [not null, ref: > customers.id]
  title varchar [not null]
  requester varchar [not null]
  Assignee varchar [not null]
  type select [not null]
  priority select [not null]
  topic select [not null]
  photo_url varchar
  apply_macro select [not null, ref: > macros.id] 
}

Table macros {
   id integer [primary key]
   use_id integer [ref: > users.id]
   name varchar [not null]
   description varchar [not null]
   available_for select [not null]
   actions select [not null]
}

Table message_triggers { //shown in sent-box when ticket closed or customer deleted
  id integer [primary key]
  use_id integer [ref: > users.id]
  title varchar [not null]
  description varchar [not null]
  active select [not null]
  run_condition select [not null]
  number_condtions varchar [not null]
  action select [not null]
}