# Principais Processos de Negócio (Não Triviais)

| Descrição dos PN's |
|----------|
| - **Troca por correspondência a partir da Estante de Trocas:**<br>Neste processo, um leitor insere um livro na sua estante de trocas e automaticamente é feita uma correspondência com um livro na estante de troca de outro leitor consoante aquilo que ele inseriu na sua estante de desejos. O utilizador pode eventualmente depois enviar uma solicitação de troca a outro leitor (outro processo de negócio).<br>[BPMN deste processo de negócio não trivial.](https://github.com/hs1lva/PageTurner/wiki/3-%E2%80%90-An%C3%A1lise-e-Modela%C3%A7%C3%A3o-do-Projeto#troca-por-correspond%C3%AAncia-a-partir-da-estante-de-trocas) |
| - **Troca por correspondência a partir da Estante de Desejos:**<br>Neste processo, um leitor insere um livro na sua estante de desejos, e se tiver livros na estante de troca, automaticamente é feita uma correspondência com um livro na estante de troca outro leitor. O utilizador pode eventualmente depois enviar uma solicitação de troca a outro leitor (outro processo de negócio).<br>[BPMN deste processo de negócio não trivial.](https://github.com/hs1lva/PageTurner/wiki/3-%E2%80%90-An%C3%A1lise-e-Modela%C3%A7%C3%A3o-do-Projeto#troca-por-correspond%C3%AAncia-a-partir-da-estante-de-desejos) |
| - **Troca de Livros Direta:**<br>Neste processo, após pesquisa por um leitor, identifica-se um livro diretamente na estante de trocas do perfil desse leitor e, se tiver livros disponíveis na minha estante de trocas, é possível enviar a solicitação de troca (outro processo de negócio).<br>[BPMN deste processo de negócio não trivial.](https://github.com/hs1lva/PageTurner/wiki/3-%E2%80%90-An%C3%A1lise-e-Modela%C3%A7%C3%A3o-do-Projeto#troca-de-livros-direta) |
| - **Processo Remoção de Conteúdo Ofensivo (Comentários):**<br>Este processo apesar de ser um delete de comentários (CRUD), envolve a deteção automática de conteúdo ofensivo, como comentários com linguagem inapropriada, pelo sistema, seguido da sua remoção. Os administradores têm acesso ao número de comentários eliminados por conteúdo ofensivo por cada leitor para possíveis medidas disciplinares. Após três comentários ofensivos eliminados automaticamente, o sistema irá banir o leitor. Inclui interações entre o sistema e a base de dados para deteção e remoção de conteúdo, bem como entre o sistema e os administradores para análise e ação corretiva.<br>[BPMN deste processo de negócio não trivial.](https://github.com/hs1lva/PageTurner/wiki/3-%E2%80%90-An%C3%A1lise-e-Modela%C3%A7%C3%A3o-do-Projeto#processo-remo%C3%A7%C3%A3o-de-conte%C3%BAdo-ofensivo-coment%C3%A1rios) |
| - **Sugestão de livros:**<br>Este processo implica uma leitura dos gostos do utilizador, analisando assim a categoria de livros que ele costuma ler, o idioma e os autores. Inclui interações entre o utilizador e a base de dados. |
| - **Análise de Dados Estatísticos:**<br>Este processo implica a recolha e análise de dados estatísticos gerais e específicos dos leitores para fornecer insights sobre o desempenho da plataforma aos administradores e até mesmo dados estatísticos para punições. Inclui interações entre o sistema e a base de dados, bem como a apresentação de dados estatísticos através de um dashboard. |

# Mockups

[Mockups Pageturner](https://github.com/hs1lva/PageTurner/blob/main/mockups/Mockups.pdf)

# Desenvolvimento de Produtos e Requisitos
## Product Backlog

| ID | Priority | As the user ... | I want ... | Estimate (hours) | Status |
|----|----------|------------------|------------|------------------|--------|
| 1 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Registo, alteração, remoção e visualização do perfil do leitor | 1 | Para fazer |
| 5 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Gestão da estante pessoal (livros) | 3 | Para fazer |
| 8 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Pesquisa e acesso ao perfil de um livro | 1 | Para fazer |
| 10 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Comentário sobre um livro na estante pessoal | 2 | Para fazer |
| 11 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Visualização de comentários de outros leitores sobre um livro | 1 | Para fazer |
| 12 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Visualização da pontuação geral (avaliação) de um livro | 1 | Para fazer |
| 23 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Recomendação de livros similares com base nos interesses do leitor | 3 | Para fazer |
| 24 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Notificações por email sobre novas correspondências de troca | 1 | Para fazer |
| 27 | ![#f03c15](https://via.placeholder.com/15/f03c15/000000?text=+) Alta | Leitor | Configuração de preferências de notificação | 1 | Para fazer |
| 2 | ![#FFD700](https://via.placeholder.com/15/FFD700/000000?text=+) Média | Leitor | Registo através de OAuth da Google | 1 | Para fazer |
| 4 | ![#FFD700](https://via.placeholder.com/15/FFD700/000000?text=+) Média | Leitor | Alteração da senha da conta do leitor | 1 | Para fazer |
| 13 | ![#FFD700](https://via.placeholder.com/15/FFD700/000000?text=+) Média | Leitor | Download de livros em domínio público | 1 | Para fazer |
| 19 | ![#FFD700](https://via.placeholder.com/15/FFD700/000000?text=+) Média | Leitor | Solicitação de troca de livro a partir da estante de trocas | 1 | Para fazer |
| 20 | ![#FFD700](https://via.placeholder.com/15/FFD700/000000?text=+) Média | Leitor | Aceitação ou rejeição de solicitação de troca de livros | 1 | Para fazer |
| 26 | ![#FFD700](https://via.placeholder.com/15/FFD700/000000?text=+) Média | Leitor | Notificações por email sobre aprovação de solicitação de troca | 1 | Para fazer |
| 31 | ![#FFD700](https://via.placeholder.com/15/FFD700/000000?text=+) Média | Administrador | Banimento de utilizador | 1 | Para fazer |
| 3 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Confirmação da autenticidade do utilizador via email | 1 | Para fazer |
| 6 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Gerir a estante de trocas (livros) | 3 | Para fazer |
| 7 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Gerir a estante de desejos (wishlist) | 3 | Para fazer |
| 9 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Avaliação de um livro na estante pessoal | 2 | Para fazer |
| 14 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Pesquisa e acesso ao perfil de outro leitor | 1 | Para fazer |
| 15 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Visualização das estantes de outros leitores | 1 | Para fazer |
| 16 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Pesquisa de livros nas estantes de outros leitores | 1 | Para fazer |
| 17 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Visualização da lista de correspondências entre estantes de desejos e estantes de trocas | 1 | Para fazer |
| 18 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Solicitação de troca de livro a partir da lista de correspondências | 1 | Para fazer |
| 21 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Disponibilização do meio de contato após aprovação da troca | 1 | Para fazer |
| 22 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Retirada dos livros das estantes de trocas e desejos após aprovação da troca | 0.5 | Para fazer |
| 25 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Notificações por email sobre solicitações de troca recebidas | 1 | Para fazer |
| 28 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Leitor | Identificação e remoção automática de comentários ofensivos | 2 | Para fazer |
| 29 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Administrador | Dashboard para visualização de dados estatísticos gerais da plataforma para os administradores | 1 | Para fazer |
| 30 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Administrador | Dashboard para visualização de dados estatísticos específicos de cada leitor para os administradores | 1 | Para fazer |
| 32 | ![#4CAF50](https://via.placeholder.com/15/4CAF50/000000?text=+) Baixa | Administrador | Realização de backups regulares do sistema | 2 | Para fazer |

## Requisitos Não Funcionais (RNF)

| #   | Tipo         | Formal                                                                      | Específico                                                                                                       | Métrica que podemos utilizar                                                                                                                                                                       |
| --- | ------------ | --------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Segurança    | Garantir a segurança da plataforma e armazenamento de dados.               | Garantir que os dados dos leitores sejam armazenados e transmitidos de forma segura, protegendo contra acessos não autorizados, violações de privacidade e ataques cibernéticos. | Vamos usar a métrica RGPD (Regulamento Geral sobre a Proteção de Dados) e normas de segurança da informação reconhecidas internacionalmente, como ISO/IEC 27001. Além disso, podemos monitorar o sistema com dashboards de acessos à plataforma e/ou alterações à mesma com impacto significativo na base de dados num display real-time para o administrador. Eventualmente para isso, podemos usar plataformas como o ArcSight onde podemos criar Use Cases específicas de monitorização na nossa máquina SIEM auxiliar. |
| 2   | Desempenho   | Garantir que a plataforma seja responsiva e tenha tempos de resposta rápidos, mesmo com um possível grande número de utilizadores simultâneos. | Deve ser capaz de lidar com 500 utilizadores em simultâneo com um tempo de resposta de 3 segundos.              | Utilização do WebPageTest ou Gtmetrix.                                                                                                                                                             |
| 3   | Disponibilidade | Assegurar que a plataforma esteja disponível e acessível para os utilizadores durante a maior parte do tempo, com uma alta taxa de disponibilidade e tempos mínimos de inatividade planeada para manutenção. | A plataforma deve ter uma disponibilidade mínima de 98% no período de uma semana.                             | Utilização do UptimeRobot para monitorar a disponibilidade da plataforma.                                                                                                                           |
| 4   | Escalabilidade | Permitir que a plataforma seja escalável, capaz de lidar com um aumento no número de utilizadores, livros e transações sem comprometer o desempenho. | A plataforma deve ser planeada para suportar um aumento de 200% na carga de trabalho dentro de um período de 6 meses. | Utilização do LoadRunner.                                                                                                                                                                          |
| 5   | Compatibilidade | A plataforma deve ser compatível com uma ampla variedade de dispositivos e navegadores da web para garantir uma experiência consistente. | A plataforma deve ser compatível com os navegadores mais recentes, incluindo Google Chrome, Mozilla Firefox, Safari e Microsoft Edge. | Teste manual de compatibilidade com as versões específicas dos navegadores mencionados.                                                                                                           |
| 6   | Usabilidade  | Assegurar que a interface seja intuitiva, fácil de usar e acessível para utilizadores de diferentes níveis. | A plataforma não deve ter bugs, deve ser de fácil utilização e deverá permitir uma experiência ao utilizador agradável no ponto de vista de design e velocidade. | Desenvolvimento de um frontend responsivo e agradável para o utilizador, utilizando princípios de PW (Progressive Web) e monitoramento contínuo do feedback dos utilizadores para identificar áreas de melhoria. |
| 7   | Manutenibilidade | Facilitar a manutenção e evolução contínua da plataforma.                   | Código bem documentado, modularidade e boas práticas de desenvolvimento.                                         | Documentação Wiki e ficheiros de modelação em Github juntamente com o projeto. O projeto é público para aceitação de contribuições ou desenvolvimentos feitos pela comunidade.                                    |
| 8   | Internacionalização | A plataforma deve ser projetada a ter em conta a diversidade linguística dos utilizadores. | Deve oferecer livros em vários idiomas. Listagem do número de livros por língua.                                | Análise dos idiomas disponíveis na plataforma e contagem do número de livros em cada idioma.                                                                                                       |

## User Stories

| User Story | Descrição |
|------------|-----------|
| 1 | Como leitor, posso registar, alterar, remover e visualizar o meu perfil de utilizador na plataforma, mas não posso alterar o meu email de registo. |
| 2 | Como leitor, quero poder me registar através de OAuth da Google. |
| 3 | Como leitor, após a etapa do registo, tenho que confirmar a autenticidade através de um link enviado para o email de registo. |
| 4 | Como leitor, quero conseguir alterar a minha senha de utilizador. |
| 5 | Como leitor, quero registar, alterar, remover e visualizar um livro da minha estante pessoal. |
| 6 | Como leitor, quero registar, alterar, remover e visualizar um livro da minha estante de trocas. |
| 7 | Como leitor, quero registar, alterar, remover e visualizar um livro da minha estante de desejos (wishlist). |
| 8 | Como leitor, posso pesquisar e aceder ao perfil de um livro. |
| 9 | Como leitor, posso registar, alterar, remover e visualizar uma avaliação em uma escala de 0 a 5 a um determinado livro da minha estante pessoal. |
| 10 | Como leitor, posso registar, alterar, remover e visualizar um comentário acerca de um determinado livro da minha estante pessoal. |
| 11 | Como leitor, posso visualizar comentários realizados por outros leitores a um determinado livro. |
| 12 | Como leitor, posso visualizar a pontuação geral de um livro obtida através da média da avaliação feita por cada leitor. |
| 13 | Como leitor, posso fazer download de um livro disponível em domínio público a partir do perfil do livro. |
| 14 | Como leitor, posso pesquisar e aceder ao perfil de outro leitor. |
| 15 | Como leitor, posso visualizar as estantes de outros leitores. |
| 16 | Como leitor, posso pesquisar um livro dentro das estantes do perfil de outros leitores. |
| 17 | Como leitor, posso visualizar a lista de correspondências entre a minha estante de desejos e a estante de trocas de outros utilizadores, ou vice versa. |
| 18 | Como leitor, posso solicitar a outro leitor a troca de um livro a partir da minha lista de correspondências. |
| 19 | Como leitor, posso solicitar a outro utilizador a troca de um livro a partir da sua estante de troca. |
| 20 | Como leitor, posso aceitar ou não uma solicitação de troca de livros. |
| 21 | Como leitor, após aprovação da solicitação de troca por ambos os interessados, me é disponibilizado um meio de contacto com a outra pessoa. |
| 22 | Como leitor, após aprovação da solicitação de troca por ambos os interessados, será retirado os livros das respetivas estantes de trocas e de desejos. |
| 23 | Como leitor, quero receber recomendações de livros similares que não estejam na minha estante pessoal ou na minha estante de desejos, com base nos autores, idioma, e/ou gênero dos livros contidos nestas estantes. |
| 24 | Como leitor, quero receber notificações por email sempre que surgir uma nova correspondência de troca. |
| 25 | Como leitor, quero receber notificações por email sempre que receber uma solicitação de troca. |
| 26 | Como leitor, quero receber notificações por email sempre que o outro leitor aceitar a minha solicitação de troca. |
| 27 | Como leitor, posso configurar preferências de notificação para deixar de receber um ou mais tipos de notificação. |
| 28 | Como leitor, quando introduzir um comentário ofensivo, esse mesmo comentário será eliminado automaticamente. Após três comentários eliminados automaticamente sou expulso. |
| 29 | Como administrador, tenho acesso a um dashboard em que posso visualizar dados estatísticos gerais referentes à plataforma, tais quais números de leitores registados, número de trocas efetuadas, número de comentários, número de livros registados e avaliações efetuados, leitores com mais trocas efetuadas, leitores com mais livros na estante pessoal, leitores com mais comentários, leitores com mais avaliações e leitores com maior frequência de utilização de palavras ofensivas. |
| 30 | Como administrador, tenho acesso a um dashboard em que posso visualizar dados estatísticos referentes aos leitores da plataforma, tais quais número de trocas efetuadas por cada leitor, número de livros registados na sua estante pessoal, número de comentários e avaliações efetuados e número de vezes que utilizou palavras ofensivas em comentários. |
| 31 | Como administrador, posso banir um leitor da plataforma. |
| 32 | Como administrador, quero poder realizar backups do sistema regulares. |
| 33 | Como administrador, quero receber uma notificação do banimento automático um leitor após 3 comentários ofensivos criados. |
| 34 | Como leitor, após banimento automático, o meu log é adicionado a uma lista de banimentos. |

## Tasks

| User Story | Task ID | Descrição | Responsável | Esforço |
|------------|---------|-----------|-------------|---------|
| 1 | [36](https://github.com/hs1lva/PageTurner/issues/36) | Implementar a funcionalidade de registo de perfil de utilizador (leitor) na plataforma. | Julia Doria Rodrigues | 5 |
| 1 | [37](https://github.com/hs1lva/PageTurner/issues/37) | Implementar a funcionalidade de alteração de perfil de utilizador (leitor) na plataforma (foto de perfil, nome etc.). | Julia Doria Rodrigues | 5 |
| 1 | [38](https://github.com/hs1lva/PageTurner/issues/38) | Implementar a funcionalidade de remoção de perfil de utilizador (leitor) na plataforma. | Julia Doria Rodrigues | 3 |
| 1 | [39](https://github.com/hs1lva/PageTurner/issues/39) | Implementar a funcionalidade de visualização do perfil de utilizador (leitor) na plataforma. | Julia Doria Rodrigues | 4 |
| 1 | [40](https://github.com/hs1lva/PageTurner/issues/40) | Implementar a restrição para não permitir a alteração do email de registo do utilizador (leitor). | Julia Doria Rodrigues | 3 |
| 2 | [41](https://github.com/hs1lva/PageTurner/issues/41) | Implementar a integração OAuth da Google para o registo de utilizadores (leitor). | Hugo Daniel Neves Poças | 5 |
| 3 | [42](https://github.com/hs1lva/PageTurner/issues/42) | Implementar o envio de email de confirmação de registo para os novos utilizadores (leitor). | Hugo Daniel Neves Poças | 4 |
| 4 | [43](https://github.com/hs1lva/PageTurner/issues/43) | Implementar a funcionalidade de alteração de senha de utilizador (leitor). | Hugo Daniel Neves Poças | 4 |
| 5 | [44](https://github.com/hs1lva/PageTurner/issues/44) | Implementar a funcionalidade de registo de livro na estante pessoal do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 5 |
| 5 | [45](https://github.com/hs1lva/PageTurner/issues/45) | Implementar a funcionalidade de alteração de livro na estante pessoal do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 4 |
| 5 | [46](https://github.com/hs1lva/PageTurner/issues/46) | Implementar a funcionalidade de remoção de livro na estante pessoal do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 3 |
| 5 | [47](https://github.com/hs1lva/PageTurner/issues/47) | Implementar a funcionalidade de visualização de livro na estante pessoal do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 3 |
| 6 | [48](https://github.com/hs1lva/PageTurner/issues/48) | Implementar a funcionalidade de registo de livro na estante de trocas do utilizador (leitor). | Julia Doria Rodrigues | 5 |
| 6 | [49](https://github.com/hs1lva/PageTurner/issues/49) | Implementar a funcionalidade de alteração de livro na estante de trocas do utilizador (leitor). | Julia Doria Rodrigues | 4 |
| 6 | [50](https://github.com/hs1lva/PageTurner/issues/50) | Implementar a funcionalidade de remoção de livro na estante de trocas do utilizador (leitor). | Julia Doria Rodrigues | 3 |
| 6 | [51](https://github.com/hs1lva/PageTurner/issues/51) | Implementar a funcionalidade de visualização de livro na estante de trocas do utilizador (leitor). | Julia Doria Rodrigues | 3 |
| 7 | [52](https://github.com/hs1lva/PageTurner/issues/52) | Implementar a funcionalidade de registo de livro na estante de desejos do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 5 |
| 7 | [53](https://github.com/hs1lva/PageTurner/issues/53) | Implementar a funcionalidade de alteração de livro na estante de desejos do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 4 |
| 7 | [54](https://github.com/hs1lva/PageTurner/issues/54) | Implementar a funcionalidade de remoção de livro na estante de desejos do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 3 |
| 7 | [55](https://github.com/hs1lva/PageTurner/issues/55) | Implementar a funcionalidade de visualização de livro na estante de desejos do utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 3 |
| 8 | [56](https://github.com/hs1lva/PageTurner/issues/56) | Implementar a funcionalidade de pesquisa e acesso ao perfil de um livro. | Hugo Daniel Neves Poças | 5 |
| 9 | [57](https://github.com/hs1lva/PageTurner/issues/57) | Implementar a funcionalidade de registo da avaliação de um livro. | Julia Doria Rodrigues | 5 |
| 9 | [58](https://github.com/hs1lva/PageTurner/issues/58) | Implementar a funcionalidade de alteração da avaliação de um livro. | Julia Doria Rodrigues | 4 |
| 9 | [59](https://github.com/hs1lva/PageTurner/issues/59) | Implementar a funcionalidade de remoção da avaliação de um livro. | Julia Doria Rodrigues | 3 |
| 9 | [60](https://github.com/hs1lva/PageTurner/issues/60) | Implementar a funcionalidade de visualização da avaliação de um livro. | Julia Doria Rodrigues | 3 |
| 10 | [61](https://github.com/hs1lva/PageTurner/issues/61) | Implementar a funcionalidade de registo de um comentário num livro. | Arthur Fellipe Cerqueira Gomes | 5 |
| 10 | [62](https://github.com/hs1lva/PageTurner/issues/62) | Implementar a funcionalidade de alteração de um comentário num livro. | Arthur Fellipe Cerqueira Gomes | 4 |
| 10 | [63](https://github.com/hs1lva/PageTurner/issues/63) | Implementar a funcionalidade de remoção de um comentário num livro. | Arthur Fellipe Cerqueira Gomes | 3 |
| 10 | [64](https://github.com/hs1lva/PageTurner/issues/64) | Implementar a funcionalidade de visualização de um comentário num livro. | Arthur Fellipe Cerqueira Gomes | 3 |
| 11 | [65](https://github.com/hs1lva/PageTurner/issues/65) | Implementar a funcionalidade de visualização de comentários de outros leitores num livro. | Hugo Daniel Neves Poças | 4 |
| 12 | [66](https://github.com/hs1lva/PageTurner/issues/66) | Implementar a funcionalidade de cálculo da pontuação geral de um livro com base na média das avaliações dos leitores. | Hugo Daniel Neves Poças | 5 |
| 13 | [67](https://github.com/hs1lva/PageTurner/issues/67) | Implementar a funcionalidade de download de um livro de domínio público a partir do perfil do livro. | Hugo Daniel Neves Poças | 5 |
| 14 | [68](https://github.com/hs1lva/PageTurner/issues/68) | Implementar a funcionalidade de pesquisa e acesso ao perfil de outro leitor. | Julia Doria Rodrigues | 4 |
| 15 | [69](https://github.com/hs1lva/PageTurner/issues/69) | Implementar a funcionalidade de visualização das estantes de outros leitores. | Julia Doria Rodrigues | 4 |
| 16 | [70](https://github.com/hs1lva/PageTurner/issues/70) | Implementar a funcionalidade de pesquisa de um livro nas estantes de outros leitores. | Julia Doria Rodrigues | 4 |
| 17 | [71](https://github.com/hs1lva/PageTurner/issues/71) | Implementar a funcionalidade de visualização da lista de correspondências entre a estante de desejos e a estante de trocas de outro utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 5 |
| 17 | [72](https://github.com/hs1lva/PageTurner/issues/72) | Implementar algoritmo para realizar correspondências. | Arthur Fellipe Cerqueira Gomes | 5 |
| 18 | [73](https://github.com/hs1lva/PageTurner/issues/73) | Implementar a funcionalidade de solicitação de troca de um livro a partir da lista de correspondências. | Hugo Daniel Neves Poças | 5 |
| 19 | [74](https://github.com/hs1lva/PageTurner/issues/74) | Implementar a funcionalidade de solicitação de troca de um livro a partir da estante de trocas no perfil de um leitor. | Hugo Daniel Neves Poças | 5 |
| 20 | [75](https://github.com/hs1lva/PageTurner/issues/75) | Implementar a funcionalidade de aceitação ou recusa de uma solicitação de troca de livros. | Hugo Daniel Neves Poças | 5 |
| 21 | [76](https://github.com/hs1lva/PageTurner/issues/76) | Implementar a funcionalidade de disponibilização de meio de contacto (email) entre os utilizadores após aprovação da solicitação de troca. | Julia Doria Rodrigues | 5 |
| 22 | [77](https://github.com/hs1lva/PageTurner/issues/77) | Implementar a funcionalidade de remoção dos livros das estantes de trocas e de desejos após aprovação da solicitação de troca. | Julia Doria Rodrigues | 5 |
| 23 | [78](https://github.com/hs1lva/PageTurner/issues/78) | Implementar a funcionalidade de recomendação de livros similares com base nos autores, idioma ou genero dos livros nas estantes pessoais e de desejos dos utilizadores. | Julia Doria Rodrigues | 5 |
| 24 | [79](https://github.com/hs1lva/PageTurner/issues/79) | Implementar a funcionalidade de envio de notificação para o leitor por email para novas correspondências de troca. | Arthur Fellipe Cerqueira Gomes | 5 |
| 25 | [80](https://github.com/hs1lva/PageTurner/issues/80) | Implementar a funcionalidade de envio de notificação para o leitor por email para novas solicitações de troca. | Arthur Fellipe Cerqueira Gomes | 5 |
| 26 | [81](https://github.com/hs1lva/PageTurner/issues/81) | Implementar a funcionalidade de envio de notificação por email para aprovação da solicitação de troca por parte do outro utilizador. | Arthur Fellipe Cerqueira Gomes | 5 |
| 27 | [82](https://github.com/hs1lva/PageTurner/issues/82) | Implementar a funcionalidade de configuração de preferências de notificação para cada leitor. | Arthur Fellipe Cerqueira Gomes | 4 |
| 28 | [83](https://github.com/hs1lva/PageTurner/issues/83) | Implementar a funcionalidade de deteção e remoção automática de palavras ofensivas e do próprio comentário com registo em log. | Julia Doria Rodrigues | 5 |
| 29 | [84](https://github.com/hs1lva/PageTurner/issues/84) | Implementar a funcionalidade de apresentação de dados estatísticos gerais no dashboard do administrador. | Hugo Daniel Neves Poças | 5 |
| 29 | [85](https://github.com/hs1lva/PageTurner/issues/85) | Implementar importação de dados para um dashboard acerca dos users connectados na plataforma. | Hugo Daniel Neves Poças | 3 |
| 29 | [86](https://github.com/hs1lva/PageTurner/issues/86) | Implementar importação de dados para um dashboard acerca dos users criados na plataforma. | Hugo Daniel Neves Poças | 3 |
| 30 | [87](https://github.com/hs1lva/PageTurner/issues/87) | Implementar a funcionalidade de apresentação de dados estatísticos individuais dos leitores no dashboard do administrador. | Arthur Fellipe Cerqueira Gomes | 5 |
| 30 | [88](https://github.com/hs1lva/PageTurner/issues/88) | Implementar uma funcionalidade de pesquisa para encontrar um utilizador (leitor). | Arthur Fellipe Cerqueira Gomes | 4 |
| 30 | [89](https://github.com/hs1lva/PageTurner/issues/89) | Implementar uma forma de visualizar dados inseridos na plataforma pelo utilizador (leitor) após a pesquisa, número de comentários apagados automaticamente, número de comentários feitos, número de avaliações feitas e número de livros inseridos na estante pessoal. | Arthur Fellipe Cerqueira Gomes | 5 |
| 31 | [90](https://github.com/hs1lva/PageTurner/issues/90) | Implementar a funcionalidade de banimento de leitores que utilizarem palavras ofensivas em mais de 3 comentários. | Julia Doria Rodrigues | 5 |
| 32 | [91](https://github.com/hs1lva/PageTurner/issues/91) | Implementar a funcionalidade de realização de backups regulares do sistema. | Julia Doria Rodrigues | 3 |
| 33 | [92](https://github.com/hs1lva/PageTurner/issues/92) | Implementar um sistema que notifica o administrador acerca do banimento automático de um leitor após 3 comentários ofensivos criados. | Julia Doria Rodrigues | 5 |
| 34 | [93](https://github.com/hs1lva/PageTurner/issues/93) | Implementar uma lista de banimentos dos leitores que são banidos da plataforma. | Julia Doria Rodrigues | 4 |