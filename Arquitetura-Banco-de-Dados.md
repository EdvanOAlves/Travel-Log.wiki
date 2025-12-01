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
- Usuário segue usuário

<img width="1400" height="560" alt="TraveLog Modelo Conceitual" src="https://github.com/user-attachments/assets/10e4a2e0-232d-4b7b-826b-7586d2597b05" />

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
- foto_perfil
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
- thumbnail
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
- [FK] usuario_id
- [FK] seguidor_id

<img width="2000" height="1120" alt="TraveLog Modelo Logico" src="https://github.com/user-attachments/assets/a28338bb-5853-4cf4-8645-655b83653d54" />

