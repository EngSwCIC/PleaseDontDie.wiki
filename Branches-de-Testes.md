| Feature        | Test Branch          | Responsible |
| ---            | ---                  | ---         |
| Pet & Home     | tests/pet            | Luisa       |
| Grupo: listar usuários e CRUD          | tests/group          | Juliana     |
| Need           | tests/need           | Felipe      |
| Login/Register | tests/login_register | Jonatas     |


***

### Testes de grupo
* BDD
`cucumber -t @group_crud`
`cucumber -t @addtogroup`

* TDD
`rspec spec/models/group_spec.rb`
`rspec spec/controllers/groups_controller_spec.rb`