**Date of meeting**: 26.11.2024

**Participants**: Adam Forgáč, Lukáš Mihál, Lucia Benovicsová, Michal Vančo

# Agenda
- Skontrolovanie a potvrdenie nakreslených UML diagramov
- Vytvorenie návrhu GUI
- vytvorenie diagramu databázy
- Spísanie software design document


# Spísanie software design document
Rozdelenie práce:
- časť A - Adam
- B - Michal (pridať popis logov v doorlocku, pridať do databázy bills, courses, prints)
- C - Lukáš
- D, E - Lucia


# Planned agenda
- finish and review software design document


IGNORE
// Use DBML to define your database structure
// Docs: https://dbml.dbdiagram.io/docs

Table access_cards {
  id integer [primary key]
  card_id varchar(255)
  expiry_date bigint [null]
  member_id varchar [null]
}

Table logs {
  id integer [primary key]
  event_type varchar(256) [null]
  details text [null]
  timestamp bigint [null]
}

Table members {
  id varchar [primary key]
  first_name varchar(32)
  last_name varchar(32)
  email varchar(64)
}

Table policies {
  id varchar [primary key]
  policy varchar(64)
  name varchar(64)
  resource_id integer [null]
}

Table resources {
  id integer [primary key]
  name varchar(64)
  description text [null]
  created_at bigint [default: 0]
  heartbeat boolean [default: false]
  heartbeat_interval integer [default: 0, null]
  heartbeat_timeout integer [default: 0, null]
  heartbeat_last bigint [null]
}

Table api_keys {
  id integer [primary key]
  key varchar [note: 'Generated UUID']
  created_at bigint
  expires_at bigint [null]
}

Table admin_users {
  id integer [primary key]
  username varchar(64)
  email varchar(64)
  password text
  created_at bigint
}

// Relationships
Ref: access_cards.id > members.id
//Ref: policies.resource_id > resources.id
Ref: members.id > access_cards.member_id
Ref: policies.id < members.id
Ref: resources.id < policies.resource_id


