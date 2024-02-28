Este documento tem como objetivo apresentar o contexto e a relevância do problema abordado neste projeto, bem como detalhar a motivação para a sua resolução.

## Descrição do Problema

No mundo atual, onde existem varias formas de entretenimento a competir pela atenção das pessoas, o habito pela leitura foi esmorecendo. Um artigo recente publicado pelo jornal Expresso destaca uma realidade preocupante em Portugal: de acordo com um inquérito conduzido pela Fundação Gulbenkian e pelo Instituto de Ciências Sociais da Universidade de Lisboa, surpreendentes 61% dos portugueses não leram um único livro no último ano.

Esta estatística é preocupante, para abordar esta lacuna e promover a comunidade de leitura, surge o projeto PageTurner. O PageTurner é uma plataforma online que dedicada a reunir e incentivar leitores de todas as partes, oferecendo um refugio virtual onde podem criar perfis, registar os seus livros, partilhar resumos. Além disso, a plataforma oferece recursos adicionais, como download de livros de domínio publico, recomendações personalizadas e a oportunidade de trocar livros entre os membros da comunidade.

Link para o artigo:
https://amp.expresso.pt/cultura/2022-02-16-61-dos-portugueses-nao-leram-um-so-livro-no-ultimo-ano

## Relevância do Problema

A leitura desempenha um papel fundamental no desenvolvimento pessoal, educacional e cultural de indivíduos e comunidades. No entanto, apesar dos varios benefícios que a leitura oferece, está a competir com uma adicta concorrencia digital. A plataforma PageTurner pretende aproveitar o espaço digital para (re)inserir o habito de leitura.

## Motivação para a Resolução do Problema

A motivação para resolver o problema do declínio do hábito de leitura diante da concorrência digital é impulsionada pelo reconhecimento do poder transformador da leitura e a preocupação com as gerações futuras, pois a falta de interesse pela leitura pode comprometer o desenvolvimento intelectual e emocional das próximas gerações, acreditamos que irá por em causa o seu pensamento critico.

## Atores do Sistema e necessidades

Os principais atores do sistema são:
- Leitores: Necessitam de uma plataforma fácil de usar para registar os seus livros, partilhar opiniões, trocar livros, descobrir novas leituras.
- Administradores: Necessitam de ferramentas de gestão eficazes para monitorizar a atividade dos utilizadores, moderar conteúdos e garantir o bom funcionamento da plataforma.

## Stakeholders

- Equipa de Gestão
- Desenvolvedores e Designers
- Utilizadores Finais (Leitores e Comunidade de Leitura)
- Parceiros (Espaços de leitura que apoiem este projeto)

## Objetivos Gerais do Projeto

O PageTurner tem como principal objetivo promover a comunidade de leitura, criando assim, um espaço virtual, fácil e intuitivo, onde os utilizadores podem registar os seus livros e partilhar as suas opiniões sobre os livros que leram. Além disso, a plataforma oferece recursos adicionais, como recomendações personalizadas com base nas preferências de leitura de cada utilizador e a possibilidade de trocar livros entre os membros da comunidade.

* Promover a comunidade de leitura com foco na sociedade;
* Incentivar a participação ativa em temas literários;
* Transmitir uma experiência fácil e intuitiva.

## Principais Processos de Negócio (Não Triviais)

### Troca por correspondência a partir da Estante de Trocas:
Neste processo, um leitor insere um livro na sua estante de trocas e automaticamente é feita uma correspondência com um livro na estante de troca de outro leitor consoante aquilo que ele inseriu na sua estante de desejos.
O utilizador pode eventualmente depois enviar uma solicitação de troca a outro leitor (outro processo de negócio).

### Troca por correspondência a partir da Estante de Desejos:
Neste processo, um leitor insere um livro na sua estante de desejos, e se tiver livros na estante de troca, automaticamente é feita uma correspondência com um livro na estante de troca outro leitor.
O utilizador pode eventualmente depois enviar uma solicitação de troca a outro leitor (outro processo de negócio).

### Troca de Livros Direta:
Neste processo, após pesquisa por um leitor, identifica-se um livro diretamente na estante de trocas do perfil desse leitor e, se tiver livros disponíveis na minha estante de trocas, é possível enviar a solicitação de troca (outro processo de negócio).

### Processo de Identificação e Remoção de Conteúdo Ofensivo:
Este processo apesar de ser um delete de comentários (CRUD), envolve a deteção automática de conteúdo ofensivo, como comentários com linguagem inapropriada, pelo sistema, seguido da sua remoção. Os administradores têm acesso ao número de comentários eliminados por conteúdo ofensivo por cada leitor para possíveis medidas disciplinares. 
Após três comentários ofensivos eliminados automaticamente, o sistema irá banir o leitor.
Inclui interações entre o sistema e a base de dados para deteção e remoção de conteúdo, bem como entre o sistema e os administradores para análise e ação corretiva.

### Sugestão de livros:
Este processo implica uma leitura dos gostos do utilizador, analisando assim a categoria de livros que ele costuma ler, o idioma e os autores.
Inclui interações entre o utilizador e a base de dados.

### Análise de Dados Estatísticos:
Este processo implica a recolha e análise de dados estatísticos gerais e específicos dos leitores para fornecer insights sobre o desempenho da plataforma aos administradores e até mesmo dados estatísticos para punições.
Inclui interações entre o sistema e a base de dados, bem como a apresentação de dados estatísticos através de um dashboard.

## Glossário do Projeto

- Estante Pessoal - Uma lista de livros que o leitor cria para futuramente avaliar ou comentar.
- Estante de Troca - Uma lista de livros que o leitor tem e está a disponibilizar para a troca.
- Estante de Desejos - Uma lista de livros que o leitor pretende obter a partir da troca.
- Correspondência - Uma ligação ou "match" entre um livro numa estante de troca de um leitor com um livro numa estante de desejos de outro leitor.
- Perfil do Leitor - Uma interface que permite visualizar informações do leitor bem como as estantes dele.
- Perfil do Livro - Uma interface de uma classe abstrata "livro" que permite visualizar todas as informações do próprio livro, comentários e avaliações dadas por diversos leitores.