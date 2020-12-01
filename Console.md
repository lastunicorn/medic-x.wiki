# Medic

`medic`
- show a list with all medics
- display guid, name, specializations

`medic <guid>`
`medic --id=<guid>`
- show full details for the medic with spoecified guid

`medic search --text=<text>`
- find all the medics containing the searched text
- display guid, name, specializations

`medic add`
- ask the user for all medic's details and save it into the db

`medic add --name=<name> --specialization=<specialization> --comments=<comments>`
- ask the user for all medic's details and save it into the db
- name is interpreted: "first middle middle [...] last"
- specialization: list separated by ";"
- comments: single line comments.

`medic update --id=<guid> --set=<property>:<value> [...]`
- updates a specific property of the medic.
- properties:
  - name
  - specialization
  - comments