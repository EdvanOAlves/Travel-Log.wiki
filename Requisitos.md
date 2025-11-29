# Requisitos de Usuário
Demandas e expectativas expressas pelo cliente, que devem ser atendidas pelo sistema.

### RU001 Registro de viagens
O usuário terá por meio do sistema a possibilidade de registrar novas viagens, podendo nesses registros:
- Designar um título, descrição e data à viagem
- Informar locais visitados
- Adicionar fotos/vídeos dessa viagem
- Poder designar um tipo à viagem (ex.: aventura, cultural, gastronômica, lazer, trabalho, etc.).

### RU002 Visualizar e Gerenciar o diário de viagens
O usuário  poderá por meio do sistema visualizar e gerenciar seu diário de viagens, podendo:
- Acessar todas as viagens registradas em forma de lista ou linha do tempo
- Filtrar as viagens por data, localização ou tipo de viagem
- Editar ou excluir registros de viagens
- Visualizar detalhes completos de cada viagem

### RU003 Interação com outros usuários
O sistema permitirá ao usuário interagir com os diários de outros viajantes, podendo:
- Visualizar diários públicos de outros viajantes(Usuários)
- Seguir usuários para acompanhar novas postagens

### RU004 Opcionais:
Funcionalidades adicionais solicitadas pelo cliente, podendo ser implementadas ou não conforme o tempo de execução e disponibilidade da equipe
- Um sistema de autenticação de usuários
- O usuário poderá curtir postagens públicas de outros usuários
- O usuário poderá deixar comentários em postagens públicas
- O usuário poderá guardar viagens de outros usuários como “favoritos” para acessar em outro momento
- O usuário terá acesso a um painel de estatísticas pessoais(Nº de viagens registradas, países/cidades visitadas, etc)
- Oferecer visualização em mapas interativos com os locais visitados pelo usuário

# Requisitos Funcionais
Funcionalidades e comportamentos do sistema definidos pela equipe, com base nos requisitos de usuário e no processo de Design Thinking.

### RF001: Acesso de Usuário
O sistema irá fornecer acesso ao usuário em uma página de login
- O usuário poderá realizar seu acesso usando de seu email(ou nome de usuário) e senha cadastrados
- Ao realizar o login o usuário será redirecionado para a HomePage(RF002)

Também terá a opção de realizar um novo cadastro apertando o botão "Cadastre-se" que irá abrir um formulário em modal na mesma página, nesse formulário será solicitado:
- Nome
- Email
- Telefone
- Nickname/Nome de usuário (que deverá ser único, o sistema irá verificar se já existe um usuário com aquele nickname)
- Senha

### RF002: Página inicial/Homepage
O usuário poderá visualizar as postagens das pessoas que segue (RF012) por uma linha do tempo
- Os posts terão uma thumbnail, exibirão o nome do usuário que postou, a data e o local
- Ao clicar no post será aberto um modal com a visualização detalhada do post (RF010)

Junto da linha do tempo existirão elementos de acesso para facilitar a navegação do usuário
- Menu de Navegação (RF003)
- Uma seção para exibir e acessar os perfis seguidos pelo Usuário.
- Botão ao rodapé "Novo Log" para registrar um novo post (RF009)

### RF003: Menu de Navegação
Uma aba de navegação aside que ficará disponível em todas as páginas após o login, contendo botões de acesso rápido:
- Home: Retorno a homepage
- Curtidos: Acesso aos posts curtidos (RF012)
- Favoritos: Acesso aos posts favoritados pelo usuário (RF01)
- Filtro: Menu expansível que permitirá exibir apenas os posts que atendam a um intervalo de tempo, localização e/ou tipo de viagem inserido pelo usuário
- Container de configurações: campo clicável para acessar a aba de configurações do usuário()
Ícone de usuário: para ir ao perfil do próprio usuário (RF004)
- Ícone de Engrenagem: Para acessar as configurações do usuário(RF014)

### RF004: Página de Perfil
O sistema terá uma página para o perfil de usuário, onde ele poderá visualizar as viagens e logs(posts), nessa página irá conter
- Um header exibindo nome de usuário, foto, número de logs(posts) registrados, uma descrição e caso seja o perfil do usuário: um ícone de engrenagem, permitindo acesso à configurações avançadas do perfil (RF014)
- Uma barra de navegação com três abas (Logs, Viagens e Estatísticas) que irão controlar o conteúdo exibido no corpo da página
- O corpo da página, que irá exibir os dados de acordo com a aba selecionada na barra de navegação (RF005, RF006 e RF007)

### RF005: Lista de Logs(Posts)
Conteúdo exibido no corpo na página de perfil quando selecionada a aba "Logs" na barra de navegação, contendo:
- Uma exibição dos posts registrados, ordenando do mais recente ao mais antigo, estes obedecendo aos filtros aplicados no item "Filtro"(RF003)
- Será possível acessar detalhes completos de cada log ao clicar nele (RF010)
- Quando no perfil do usuário, irá ser inserido um molde de post no topo da lista, com o texto "Novo Log", para o usuário poder iniciar o registro de um post (RF009)

### RF006 Lista de Viagens(Coleções)
Conteúdo exibido no corpo na página de perfil quando selecionada a aba "Viagens" na barra de navegação, contendo:
- Uma exibição das viagens(Coleções) registradas naquele perfil, obedecendo aos filtros aplicados no item "Filtro"(RF003)
- Quando no perfil do usuário, irá ser inserido um molde de viagem, com o texto "Registrar viagem", para o usuário poder iniciar o registro de uma nova viagem (RF008)
- Ao clicar em uma viagem irá acessar uma lista dos logs associados a aquela viagem, exibindo o título dessa viagem, data de inicio e "fim" ao topo (A data de fim pode ser obtida pelo registro de log mais recente)
- Será possível editar essa viagem nessa navegação detalhada (Alterar título, data de início e foto de thumbnail)
- Se for uma viagem do usuário irá aparecer um molde de log com o texto "Novo Log", permitindo a criação de um molde já associado com aquela viagem selecionada

### RF007 Estatísticas
Conteúdo exibido no corpo na página de perfil quando selecionada a aba "Estatísticas" na barra de navegação, contendo:
- Número de viagens registradas.
- Número de países visitados
- Número de Cidades visitadas
- Número de Logs registrados

### RF008 Registro de Viagens(Coleções)
O usuário deverá ser capaz de registrar suas viagens, que servirão como grupos de logs(posts)
- O Registro de viagem deverá conter um título e data fornecidos pelo usuário(De inicio)
- O usuário deverá ser capaz de caracterizar a viagem por tipo(Ex: Aventura, cultural, gastronômica, lazer, trabalho, etc)
- O usuário poderá escolher entre deixar o registro de viagem como público ou privado

### RF009: Registro de Logs/Posts(Localidades visitadas)
O usuário deverá ser capaz de criar posts registrando suas experiências de viagem em formato de diário digital, podendo incluir no log:
- Arquivos de mídia (Fotos ou vídeos)
- Data
- Descrição (Texto de até 1500 caracteres)
- localidade visitada
- Viagem: Associação com um registro de viagem, sendo disponibilizado um optionpane com as viagens já registradas(RF008) e a opção de cadastrar uma nova viagem ao fim
- Visibilidade: Opção entre log público ou privado (Não será possível registrar um log como público se ele estiver associado a uma viagem marcada como privada)

### RF010: Visualização de Post detalhado
Ao clicar em um post na lista de viagens, no perfil do usuário ou na aba inicial serão disponibilizados detalhes daquele post, incluindo
- Título da viagem
- Localidade visitada
- Fotos e vídeos, disponibilizadas em formato de carrossel (Semelhante ao Instagram)
- Descrição
- Caso ele seja o autor do post, será possível editar ao clicar no ícone de um lápis(RF011)
- Será possível curtir o post, a curtida ficará visível para outros usuários(RF012)
- Será possível escrever e ler comentários em um post (RF012), os comentários irão incluir o nome de usuário e a foto de perfil do(a) autor(a), além de incluir data e hora de publicação (Ao clicar no nome de usuário ou foto de perfil o usuário será redirecionado para o perfil o autor)

### RF011: Edição de Posts

Ao acessar a edição de um post o usuário poderá:
- Alterar A viagem a qual aquele post está associado
- Adicionar ou excluir imagens, vídeos, fotos
- Editar descrição
- Excluir post

### RF012: Conexão entre usuários
O sistema deverá possibilitar conexão entre usuários, permitindo interatividade, incluindo:
- Visualizar diários públicos de outros viajantes
- Seguir usuários para receber no feed inicial as novas postagens
- Opção de curtir as postagens públicas de outros usuários e incluir uma contagem de likes nos posts
- Permitir comentários em diários públicos, estes poderão ser visualizados ao abrir detalhes de posts(RF010)
- Opção de favoritar postagens de outros usuários e acessar como uma lista (RF013)

### RF013: Lista de Favoritos
Visualização de logs anteriormente favoritados pelo usuário, exibindo estes em formato de galeria aproveitando o layout da lista de Logs

### RF014: Configurações de Perfil
Painel para configurações avançadas da conta, permitindo ao usuário
- Alterar foto de perfil
- Editar descrição (Com limite de 250 caracteres)
- Alterar o Nickname (Alteração chave, será redirecionado (RF015))
- Alterar a senha (Alteração chave, será redirecionado (RF015))
- Excluir a conta (Alteração chave, será redirecionado (RF015))

### RF015: Alterações chave
Alterar o nickname, senha e excluir a conta são funções que exigem uma verificação a mais, isso será abordado aqui:
- A opção de excluir a conta irá exibir um painel perguntando se o usuário tem certeza, lembrar que excluir a conta irá apagar tudo associado a ela
- Todas alterações chave irão exigir a senha atual do usuário
- Ao ser excluída a conta esta ficará inativa, inacessível para qualquer usuário, mas ainda será guardada no sistema (Os posts e comentários vão ficar invisíveis para outros usuários)


# Requisitos Não Funcionais

### RNF001 – Desempenho e Tempo de Resposta
- O sistema deve carregar a HomePage em até **3 segundos** em condições normais de uso.  
- A abertura de modais deve ocorrer em no máximo **1 segundo**.  
- Requisições de listagem de posts e viagens devem retornar resultados em até **2 segundos**.

### RNF002 – Usabilidade e Experiência do Usuário
- A interface deve ser simples, intuitiva e com navegação consistente entre páginas.  
- Ações como curtir, favoritar, seguir e criar posts devem ser identificáveis por ícones claros.  
- Deve haver padronização de cores, fontes e espaçamentos.

### RNF003 – Acessibilidade
- Todos os botões devem ter texto ou ícones com significados claros.  
- O sistema deve garantir contraste adequado entre texto e fundo.

### **RNF004 – Segurança de Acesso**
- Entradas do usuário devem ser validadas para evitar SQL Injection e XSS.  
- Apenas usuários autenticados podem acessar páginas internas.  

### RNF005 – Privacidade e Controle de Dados
- Posts e viagens definidos como privados devem ser inacessíveis para outros usuários.  
- Conteúdo associado a contas excluídas deve ficar invisível ao público.  
- Dados sensíveis (senha e email) nunca devem ser exibidos.

### RNF006 – Manutenabilidade 
- O código deve ser organizado em camadas e padrões como componentes reutilizáveis, pastas organizadas e comentários em pontos críticos.  
- O repositório deve conter documentação detalhando o funcionamento (README, pasta /docs, etc).  

### RNF007 – Confiabilidade
- O sistema deve exibir mensagens de erro amigáveis ao usuário quando falhas ocorrerem.  
- Operações sensíveis devem exigir confirmação.  
- Upload de mídia deve permitir reenvio em caso de falha.

### RNF008 – Disponibilidade
- A aplicação deve estar disponível durante os testes e apresentação final.  
- Deve ser hospedada em ambiente estável (Railway, Vercel, Render ou local).

### RNF009 – Portabilidade
- Deve funcionar nos navegadores modernos (Chrome, Firefox, Edge).  
- O layout deve ser responsivo, funcionando em desktop e mobile básico (mínimo 375px de largura).

### RNF010 – Escalabilidade
- Não precisa suportar alta demanda, mas deve permitir adição futura de usuários sem reescrita completa.  
- Tabelas devem ter índices básicos (id, email, nickname).

### RNF011 – Qualidade do Código
- Commits devem ser claros e organizados.  
- Convenções de nomes devem ser consistentes.