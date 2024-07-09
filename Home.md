Welcome to the BalancedWorkspace wiki!

MVP's Feature List

Balanced Workspace

1. Ticket

CREATE: Logged-in user can create an outgoing ticket. 
READ: Logged-in user can edit an incoming ticket.
UPDATE: Logged-in user can mark an incoming ticket as complete, and can amment an out going ticket.
DELETE: Logged-in user can delete an outgoing ticket. 

2. Customer

CREATE: Logged-in user can create a customer.
READ: Logged-in user can see all of their customers. 	
UPDATE: Logged-in user can edit their customers' information.
DELETE: Logged-in user can delete their customers. 

3. Macros

CREATE: Logged-in user can create a bank of canned responses tailored to meet frequent requests (such as requests for new office supplies).
READ: Logged-in user can view a list of their canned responses.
UPDATE: Logged-in user can edit their canned responses as their services, resources, or processes change.
DELETE: Logged-in user can delete canned responses when they are no longer needed.

4. Message Triggers

CREATE: Logged-in user can create a message trigger.
READ: Logged-in user can view their existing message triggers, and messages that have been sent by message triggers.
UPDATE: Logged-in user can update their message triggers.  
DELETE: Logged-in user can delete their message triggers.

![image](https://github.com/TomArbaugh/BalancedWorkspace/blob/main/CapStone/docs/image.png)
Backend Routes
Table users { //employee
  id integer [primary key]
  username varchar [not null, unique]
  hashedPassword varchar [not null]
  email varchar [not null, unique]
}

Table customers {
  id integer [primary key, not null, ref: < tickets.id]
  user_id integer [not null, ref: > users.id]
  name varchar [not null]
  email varchar [not null]
}

Table tickets {
  id integer [primary key]
  user_id integer [not null, ref: > users.id]
  title varchar [not null]
  requester varchar [not null]
  Assignee varchar [not null]
  type select [not null]
  priority select [not null]
  type select [not null]
  apply_macro select [not null, ref: < macros.id] 
}

Table macros {
   id integer [primary key, ref: > users.id]
   name varchar [not null]
   description varchar [not null]
   available_for select [not null]
   actions select [not null]
}

Table message_triggers { //shown in sent-box when ticket closed or customer deleted
  id integer [primary key, ref: > users.id]
  title varchar [not null]
  description varchar [not null]
  active select [not null]
  run_condition select [not null]
  number_condtions varchar [not null]
  action select [not null]
}



![image](https://github.com/TomArbaugh/BalancedWorkspace/blob/main/CapStone/docs/47C49F39-C211-4D14-BA15-714FF9E865E3_4_5005_c.jpeg)