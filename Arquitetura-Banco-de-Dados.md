# Modelo Conceitual

## Entidades Principais:

- Usuário
- Viagem
- Tipo_Viagem
- Log
- Comentário
- Local

## Relacionamentos
- Usuário cria Viagem
- Log pertence a Viagem
- Log possui localidade
- Usuário cria comentario em Log

<img width="1119" height="407" alt="TraveLog Modelo Conceitual" src="https://github.com/user-attachments/assets/c86c1ce5-db87-4945-9883-8d63e3488e97" />

# Modelo Lógico

### tbl_usuario
- [PK] id
- nome
- apelido
- email
- apelido
- telefone
- senha
- data_cadastro
- link_foto_perfil
- descricao
- status

### tbl_local
- [PK] id 
- nome
- estado
- cidade
- [FK] pais_id

### tbl_pais
- [PK] id
- nome

### tbl_viagem
- [PK] id
- titulo
- data_inicio
- data_fim
- link_thumbnail
- [FK] usuario_id
- [FK] tipo_viagem_id

### tbl_tipo_viagem
- [PK] id
- nome

### tbl_log
- [PK] id
- descricao
- data_publicacao
- contagem_curtidas
- viagem_id
- local_id

### tbl_log_midia
- [PK] id
- link
- index
- [FK] log_id

### tbl_comentario
- [PK] id
- conteudo
- data_publicacao
- visivel
- [FK] usuario_id
- [FK] log_id


### tbl_favorito
- [PK] id
- [FK] usuario_id
- [FK] log_id

### tbl_curtida
- [PK] id
- [FK] usuario_id
- [FK] log_id

### tbl_seguidor
- [PK] id
- data_hora_inicio
- [FK] seguido_id
- [FK] seguidor_id

<img width="1903" height="798" alt="TraveLog Modelo Logico" src="https://github.com/user-attachments/assets/79d06dc9-5444-492d-83cb-596f0a3a533a" />


