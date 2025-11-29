# Travel Log

## Histórico de Versão

| Versão | Data | Encarregado | Observações |
|--|--|--|--|
| v0.1 | 19/11/2025 | [Edvan Alves](https://github.com/EdvanOAlves) | Criação de documento inicial |
| v0.2 | 20/11/2025 | [Edvan Alves](https://github.com/EdvanOAlves) | Inclusão de responsabilidades, papeis e planejamento financeiro |
| v1.0 | 28/11/2025 | [Edvan Alves](https://github.com/EdvanOAlves) | Inclusão de Milestones |

# 1 Resumo Executivo
1. Resumo Executivo
2. Definição do Projeto (Visão, Objetivo e Entregáveis)
3. Organização do Projeto (Equipe do Projeto)
4. Planejamento do Projeto (Abordagem, Cronograma, Financeiro)
5. Considerações do Projeto (Riscos, Suposições e Restrições)
6. Referências

# 2 Definição do Projeto
## 2.1 Objetivo
Desenvolver e lançar uma plataforma digital de diário de viagem, permitindo que usuários registrem suas experiências por meio de textos, fotos e localização, até o final do semestre letivo, garantindo ao menos três funcionalidades principais totalmente operacionais (criação de entradas, visualização do diário e compartilhamento), com taxa mínima de 80% de conclusão das tarefas previstas no cronograma.

## 2.2 Justificativa
Viajar é uma experiência enriquecedora, e muitos viajantes gostam de 
registrar suas memórias para relembrar, organizar ou compartilhar com amigos e 
outros entusiastas. Um aplicativo que funcione como um diário de viagens 
simplificado pode facilitar esse registro, incentivando a preservação das memórias e 
a troca de experiências entre usuários. 

## 2.3 Entregáveis

### Planejamento e Documentação
- Requisitos Funcionais e Não Funcionais
- Wiki (TAP)

### Design/Layout
- Design Thinking
- Criar o protótipo Figma

### Banco de Dados
- Modelo Conceitual
- Modelo Lógico
- Scripts SQL

### Back-End
- Funções Crud

## Front-End
- Estruturação do Site (HTML)
- Estilização do Site (CSS)
-Integração com BackEnd (JavaScript)

# 3 Organização do Projeto
## 3.1 Usuários 
O público-alvo será composto por pessoas interessadas em um diário de viagens digital.

## 3.2 Papeis
| Nome | Posição |
|--|--|
| [Edvan Alves](https://github.com/EdvanOAlves) | Desenvolvedor Full Stack |
| [Gabriel Lacerda](https://github.com/GabrielPKTN) | Desenvolvedor Full Stack |
| [João Victor](https://github.com/JoaoMoraes28) | Desenvolvedor Full Stack |

## 3.3 Responsabilidades
As responsabilidades de diferentes setores serão divididas entre os integrantes do grupo, estes que irão coordenar as demandas e orientar os outros quando forem auxiliar em demandas de outros responsáveis

### Gerenciamento do Projeto:
Responsável: [Edvan Alves](https://github.com/EdvanOAlves)
- Organização, construção e revisão da Documentação
- Levantamento de Requisitos

### Administração do Banco de Dados:
Responsável: [Edvan Alves](https://github.com/EdvanOAlves)
- Definir a arquitetura do banco de dados com base nas necessidades do projeto.
- Planejar a estrutura de tabelas, índices, relacionamentos e procedimentos armazenados.
- Criação de Scripts SQL

### Desenvolvimento Back-End
Responsável: [Gabriel Lacerda](https://github.com/GabrielPKTN)
- Desenvolvimento de APIs e Serviços.
- Desenvolvimento de Lógica de Negócio.

### Design
Responsável: [João Victor](https://github.com/JoaoMoraes28)
- Criação de Interfaces de Usuário
- Prototipagem

### Desenvolvimento Front-End
Responsável: [João Victor](https://github.com/JoaoMoraes28)
- Implementação de Interfaces de Usuário
- Integração com APIs e Back-End

### Patrocínio
Responsável: SENAI

## 4 Planejamento do Projeto
### 4.1 Abordagem

| Fase | Abordagem |
|:--|:--|
| Iniciação | Criação do repositório no GitHub, Design Thinking |
| Planejamento | Elaboração da TAP, Levantamento de Requisitos, definição das issues, milestones e prazos. |
| Concepção | Protótipo Alta Fidelidade em Figma, Modelo Conceitual e Lógico do Banco de dados |
| Desenvolvimento | Desenvolvimento do CRUD, Montagem das páginas, estilização e responsividade, construção do banco de dados (Tabelas, triggers e procedures). |
| Publicação | Realização do deploy e finalização da documentação |


### 4.2 Cronograma

Semana | Etapa / Atividade | Descrição | Entregável Principal
-- | -- | -- | --
1 | Iniciação e Planejamento | Criação do repositório no GitHub, Elaboração da TAP, Levantamento de Requisitos, definição das Issues, Milestones e prazos. | Repositório configurado, TAP concluída e designação de responsáveis.
2 | Concepção | Montagem do protótipo de alta fidelidade em Figma, construção dos modelos conceituais e lógicos do Banco de Dados. | Protótipos de layouts mobile e desktop do sistema, documentação revisada e aprovada por todos os colaboradores do projeto
3 | Desenvolvimento | Desenvolvimento das funções CRUD, Montagem das páginas, estilização e responsividade, construção do banco de dados (Tabelas, triggers e procedures). | Primeira versão funcional da página.
4 | Publicação e Aperfeiçoamento | Integração, deploy final, revisão e ajustes finais do projeto | Página publicada e revisada, versão final disponível publicamente e documentação finalizada.

### 4.3 Milestones

Milestone | Entregáveis | prazo
-- | -- | --
Preparo/Planejamento e Documentação inicial| TAP, Requisitos, Protótipo de baixa fidelidade | 21/11/2025 | 
Concepção/Arquitetura | Protótipo de alta fidelidade, Modelagem do Banco de dados, documentação Swagger inicial. | 28/11/2025 |
Desenvolvimento de Funcionalidades| Scripts SQL, Métodos Crud, Páginas front-end com estilização e responsividade | 03/12/2025 |
Final Deploy | Integração de back com Front-end, serviços devidamente hospedados, localmente ou em nuvem | 11/12/2025 |


### 4.4 Planejamento Financeiro
O custo do projeto será calculado levando em consideração 3 premissas:
- Tempo fixo de desenvolvimento de 4 semanas, sendo uma média de 21 horas de trabalho semanalmente para cada desenvolvedor;
- Escopo do software definido com base no tempo determinado de trabalho;
- Número de membros da equipe não irá aumentar e se diminuir o trabalho será redistribuído entre os outros membros assim como o valor ganho pelo membro que saiu.

Estimativas de horas
- 21 horas/semana × 4 semanas = 84 horas por desenvolvedor
- 84 horas × 3 desenvolvedores = 252 horas totais

Recurso / Item | Descrição | Quantidade / Tempo | Custo Unitário (R$) | Custo Total (R$)
-- | -- | -- | -- | --
Mão de obra – 3 Desenvolvedores Full Stack Júnior | Planejamento, desenvolvimento, testes e entrega | 252 horas | 25,00 | 6.300,00
Infraestrutura GitHub | Hospedagem via GitHub Pages e uso do GitHub Projects e Wiki** | 1 (serviço gratuito) | 0,00 | 0,00
Recursos de design e utilitários | Ícones, imagens e fontes livres de uso comercial | — | 0,00 | 0,00
Conectividade e energia | Custos indiretos de internet e energia elétrica durante o desenvolvimento | 252 horas | 2,00 | 504,00
Total Estimado |   |   |   | R$ 6.804,00


## 5 Considerações do Projeto
### 5.1 Riscos e Mitigações

|Risco | Descrição | Ação de Mitigação |
| -- | -- | -- |
|Diferença entre escala de tarefas entre as áreas | Alguns setores tem um acúmulo de responsabilidades maior, se ignorado irá sobrecarregar integrantes enquanto outros estarão parados | Flexibilidade na atuação dos desenvolvedores, permitindo desenvolvimento em conjunto para tarefas com demanda maior |
| Demandas além da experiência da equipe | Funcionalidades do sistema envolvem recursos que nossa equipe nunca abordou antes (acesso e cadastro de localidades) | Estudar APIs públicas para auxiliar na execução do sistema |
| Tempo de execução de tarefas | As estimativas de duração das tarefas podem estar imprecisas, o que pode levar algumas atividades a demandarem mais tempo do que o planejado, impactando o cronograma geral do projeto. | Manter um cronograma flexível e organizar as demandas para que os desenvolvedores possam trabalhar em tarefas paralelas sempre que possível.

### 5.2 Suposições
* Não há mudanças de equipe previstas

### 5.3 Restrições
- A quantidade de pessoas participantes no projeto não será aumentada até final dos desafios do projeto;
- Alinhar toda a produção com a documentação da TAP;

## 6 Referências
[Referencia TAP](https://github.com/UnBArqDsw/2020.1_G10_QRodizio/blob/a72ff515e22a434966f05af449aeb0118a2879dc/docs/termo_de_abertura.md)
[Documentação API]