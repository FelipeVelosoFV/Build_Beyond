# BUILD BEYOND
## Game Design Document (GDD)

**Versão:** 0.2  
**Última atualização:** 22/12/2026  
**Engine:** Unity  
**Status:** Planejamento

---

# 1. Visão geral

## 1.1. Conceito

Build Beyond é um RPG sandbox de construção, exploração e combate, inspirado em jogos como Build A Boat for Treasure.

O jogo permitirá que os jogadores construam livremente máquinas, veículos, estruturas e outros projetos utilizando um sistema modular de blocos e componentes.

A construção será o principal diferencial do jogo, mas não será obrigatória para aproveitar toda a experiência. Os jogadores também poderão desenvolver seus personagens, participar de combates, enfrentar desafios e competir com outros jogadores.

A proposta é combinar a liberdade criativa dos jogos sandbox com sistemas tradicionais de RPG.

## 1.2. Engine

O desenvolvimento será realizado utilizando a engine Unity.

As decisões técnicas, arquiteturais e de implementação relacionadas à Unity serão documentadas neste próprio GDD.

## 1.3. Pilares do jogo

- **Construção:** oferecer liberdade criativa para desenvolver construções simples ou complexas.
- **RPG:** permitir a evolução dos personagens por meio de níveis, atributos e classes.
- **Combate:** oferecer desafios que possam ser enfrentados utilizando construções e habilidades do personagem.
- **Competitividade:** permitir disputas entre jogadores por meio de corridas e combates.
- **Compartilhamento:** possibilitar que jogadores publiquem, descubram e utilizem construções desenvolvidas por outras pessoas.

## 1.4. Multiplayer

O projeto terá foco inicial em multiplayer online.

Os sistemas de construção, combate e corrida deverão considerar a interação entre múltiplos jogadores.

---

# 2. Modos de jogo

O jogo contará inicialmente com três modos principais:

1. Construção.
2. Combate.
3. Corrida.

Os modos poderão ser acessados por meio de salas públicas ou privadas, conforme suas respectivas regras.

# 3. Modo Construção

## 3.1. Visão geral

O modo Construção será o principal ambiente de criação do jogo.

Os jogadores poderão desenvolver projetos livremente, testar suas funcionalidades e compartilhar suas criações com outros jogadores.

## 3.2. Espaços de construção

Cada jogador terá seu próprio espaço de construção.

Regras:

- Cada espaço terá um limite de área horizontal.
- Não haverá limite de altura para construções.
- Não será permitido construir fora dos limites do próprio espaço.
- O jogador poderá caminhar para fora de seu espaço.
- Construções poderão ser utilizadas fora dos limites do espaço de construção.

Exemplo: um jogador poderá construir um carro dentro de seu espaço e dirigi-lo livremente para fora dele.

## 3.3. Salas

O jogador poderá:

- Criar uma sala pública.
- Criar uma sala privada.
- Entrar em uma sala pública.

## 3.4. Construção colaborativa

Jogadores poderão solicitar autorização para entrar no espaço de construção de outro jogador.

Caso a solicitação seja aceita, poderão construir em conjunto.

As permissões e regras específicas de colaboração ainda serão definidas.

## 3.5. PvP e destruição

O modo contará com PvP opcional.

Quando dois jogadores ativarem o PvP, poderão destruir as construções um do outro.

As regras de dano, resistência e destruição dos blocos serão definidas posteriormente.

## 3.6. Salvamento e carregamento

Os jogadores poderão salvar suas construções e carregá-las posteriormente.

O sistema deverá permitir que um jogador mantenha diferentes projetos e alterne entre eles.

## 3.7. Compartilhamento de construções

Será desenvolvido um sistema para publicação e descoberta de construções.

Funcionalidades planejadas:

- Publicar construções gratuitamente.
- Publicar construções mediante pagamento em moedas.
- Pesquisar construções de outros jogadores.
- Curtir construções.
- Salvar construções de outros jogadores.
- Carregar construções compartilhadas.

O objetivo é criar um ambiente no qual os jogadores possam compartilhar suas criações e aproveitar projetos desenvolvidos pela comunidade.

---

# 4. Modo Combate

## 4.1. Visão geral

O modo Combate será uma experiência cooperativa baseada em fases e desafios progressivos.

Os jogadores poderão utilizar construções próprias para enfrentar os desafios, mas também deverão ser capazes de lutar utilizando seus personagens.

## 4.2. Salas e jogadores

- O jogador poderá criar uma sala pública ou privada.
- Também poderá entrar em salas públicas.
- O modo permitirá partidas solo.
- O limite será de 5 jogadores por sala.

## 4.3. Preparação

Durante a preparação, cada jogador terá seu próprio espaço para carregar uma construção.

Regras:

- Cada jogador poderá carregar uma construção.
- Os jogadores poderão preparar seus projetos antes do início.
- Quando todos os jogadores estiverem prontos, o carregamento de novas construções será bloqueado.
- Após o início da partida, não será possível carregar outra construção.

## 4.4. Progressão das fases

A experiência será composta por 10 fases.

As fases terão dificuldades progressivas e desafios variados.

Tipos de desafios planejados:

- Combate contra inimigos.
- Obstáculos e desafios de movimentação.
- Labirintos.
- Outros desafios que não dependam exclusivamente de combate.

A décima fase contará com um chefe final (Boss).

## 4.5. Combate utilizando o personagem

A destruição da construção não significará a eliminação definitiva da capacidade de combate do jogador.

Mesmo sem sua construção, o jogador poderá continuar lutando utilizando o próprio personagem.

Esse sistema estará diretamente relacionado à evolução do personagem, às classes e aos atributos.

---

# 5. Modo Corrida

## 5.1. Visão geral

O modo Corrida será uma experiência competitiva na qual os jogadores utilizarão construções próprias para disputar percursos.

A proposta não será limitar os jogadores à criação de carros convencionais. Diferentes tipos de veículos e máquinas poderão ser utilizados, dependendo das regras da sala.

## 5.2. Salas e jogadores

- O jogador poderá criar uma sala pública ou privada.
- Também poderá entrar em salas existentes.
- O mínimo será de 2 jogadores.
- O máximo será de 10 jogadores.

## 5.3. Preparação

Durante a preparação, cada jogador terá seu próprio espaço para carregar uma construção.

Regras:

- Cada jogador poderá carregar uma construção.
- O carregamento ficará disponível durante a preparação.
- Quando todos estiverem prontos, novas construções não poderão ser carregadas.

## 5.4. Mapas iniciais

Inicialmente, serão disponibilizados dois mapas:

**Mapa 1 — Estrada reta**

Um percurso predominantemente reto, permitindo disputas de velocidade e testes de desempenho das construções.

**Mapa 2 — Pista com curvas**

Uma pista convencional de corrida, com curvas e mudanças de direção.

## 5.5. Configurações da sala

O criador da sala poderá personalizar as regras da corrida.

Exemplos:

- Permitir ou proibir jatos.
- Permitir ou proibir turbo.
- Permitir ou proibir pistões.
- Outras restrições relacionadas aos componentes das construções.

O objetivo é oferecer diferentes modalidades de corrida, permitindo que os jogadores definam quais recursos poderão utilizar.

---

# 6. Sistema de RPG

## 6.1. Visão geral

O jogo contará com um sistema de evolução de personagens baseado em níveis, classes e atributos.

A evolução permitirá que os jogadores desenvolvam seus personagens e melhorem suas capacidades de combate.

## 6.2. Classes

O sistema contará inicialmente com cinco classes:

1. Lutador.
2. Assassino.
3. Mago.
4. Tanque.
5. Atirador.

As características, habilidades, especializações e diferenças entre as classes serão definidas posteriormente.

## 6.3. Sistema de níveis

Os personagens poderão evoluir por meio de um sistema de níveis.

A cada nível conquistado, o jogador receberá 3 pontos de status para distribuir entre os atributos disponíveis.

## 6.4. Atributos

| Atributo | Função |
|---|---|
| Dano físico | Aumenta o dano causado por ataques físicos. |
| Dano mágico | Aumenta o dano causado por ataques mágicos. |
| Resistência | Melhora a capacidade de resistir a danos. |
| Vida | Aumenta os pontos de vida do personagem. |
| Agilidade | Melhora características relacionadas à agilidade. |

A fórmula de evolução e os efeitos numéricos de cada atributo ainda serão definidos.

---

# 7. Sistema de Construção

## 7.1. Visão geral

O sistema de construção utilizará blocos e componentes modulares.

O jogador poderá combinar diferentes peças para criar estruturas e máquinas com funcionalidades variadas.

## 7.2. Ferramentas

O sistema contará com as seguintes ferramentas:

- **Adicionar:** adicionar blocos e componentes.
- **Excluir:** remover blocos e componentes.
- **Pincel:** modificar a cor dos blocos.
- **Conector:** criar conexões manuais.
- **Escala:** modificar as dimensões dos blocos.
- **Propriedades:** acessar e modificar propriedades dos componentes.
- **Espacial:** manipular a posição e a organização espacial das construções.

## 7.3. Conexões

O sistema contará com dois tipos principais de conexões:

**Conexões automáticas**

Permitirão conectar componentes automaticamente de acordo com as configurações do sistema. Também permitirão configurar componentes por meio de teclas de atalho.

**Conexões manuais**

Permitirão que o jogador escolha explicitamente os componentes que deseja conectar utilizando a ferramenta Conector.

As conexões físicas e lógicas serão tratadas separadamente.

Alterar a propriedade Âncora de um bloco não deverá remover suas conexões físicas existentes.

## 7.4. Controles dos componentes

Os controles iniciais definidos são:

| Componente | Controles |
|---|---|
| Rodas | W/S |
| Servos | A/D |

Esses comandos representam o controle dos componentes das construções, não os comandos de movimentação do personagem.

Outros componentes e seus respectivos controles serão documentados posteriormente.

## 7.5. Inventário de construção

Os blocos utilizados nas construções serão consumidos do inventário do jogador.

O consumo será proporcional ao volume das peças, considerando o arredondamento para o inteiro mais próximo.

## 7.6. Manipulação espacial

O jogador poderá modificar a posição e as dimensões dos componentes.

As regras de manipulação, incluindo movimentação, intervalos e referências espaciais, serão documentadas detalhadamente.

---

## 7.7. Ferramentas avançadas de edição

O sistema de construção contará com ferramentas avançadas para facilitar a manipulação de blocos e o desenvolvimento de construções complexas.

### 7.7.1. Seleção múltipla

O jogador poderá selecionar vários blocos simultaneamente e realizar operações sobre todos os elementos selecionados.

### 7.7.2. Seleção retangular

O jogador poderá selecionar blocos por meio de uma área retangular de seleção.

A ferramenta deverá permitir selecionar múltiplos componentes de maneira rápida.

### 7.7.3. Copiar e colar

O jogador poderá copiar grupos de blocos e colá-los em outras posições da construção.

### 7.7.4. Rotação individual

Será possível rotacionar blocos individualmente, permitindo ajustar sua orientação durante a construção.

### 7.7.5. Espelhamento

O sistema permitirá espelhar construções e grupos de blocos.

### 7.7.6. Sistema de simetria

O jogador poderá utilizar um sistema de simetria para facilitar a criação de construções simétricas.

Os detalhes de configuração e funcionamento serão definidos posteriormente.

### 7.7.7. Desfazer e refazer (Undo/Redo)

O sistema permitirá desfazer ações realizadas durante a construção e refazer ações anteriormente desfeitas.

### 7.7.8. Salvamento durante a edição

O jogador poderá salvar suas construções mesmo enquanto ainda estiver trabalhando nelas, sem precisar finalizar o projeto.

## 7.8. Sistema de posicionamento e precisão

O sistema de construção utilizará ferramentas de posicionamento espacial para permitir construções precisas e organizadas.

### 7.8.1. Sistema de grade (Grid)

Os blocos utilizarão um sistema de grade como referência para seu posicionamento.

O encaixe na grade será obrigatório e não poderá ser desativado temporariamente pelo jogador.

### 7.8.2. Coordenadas numéricas

O jogador poderá consultar e modificar valores numéricos de posicionamento dos componentes.

### 7.8.3. Movimentação por eixos

Será possível movimentar blocos individualmente ou em grupos utilizando os eixos:

- X
- Y
- Z

### 7.8.4. Rotação

O sistema permitirá rotacionar blocos utilizando incrementos configuráveis.

Exemplos de incrementos:

- 15°
- 45°
- 90°

### 7.8.5. Redimensionamento

Os blocos poderão ser redimensionados livremente, sem limitação obrigatória a dimensões inteiras.

### 7.8.6. Encaixe automático entre peças

O sistema permitirá encaixar automaticamente blocos próximos uns dos outros.

Esse mecanismo será independente do encaixe na grade.

### 7.8.7. Planos de referência

O jogador poderá utilizar diferentes planos de referência durante a construção:

- XY
- XZ
- YZ

Esses planos permitirão trabalhar com diferentes orientações e referências espaciais.

# 8. Movimentação do personagem

O personagem contará inicialmente com as seguintes mecânicas:

| Mecânica | Controle |
|---|---|
| Movimentação convencional | A definir |
| Corrida | Dois comandos W consecutivos |
| Pulo duplo | Dois comandos Espaço consecutivos |
| Esquiva | A definir |

Os parâmetros de velocidade, duração, recarga e demais propriedades serão definidos posteriormente.

---

# 9. Tecnologia e implementação

## 9.1. Engine

O projeto utilizará a Unity como engine de desenvolvimento.

## 9.2. Multiplayer online

O desenvolvimento inicial terá foco em multiplayer online.

A arquitetura de rede, sincronização de jogadores, sincronização de construções, gerenciamento de salas e persistência de dados ainda serão especificados.

## 9.3. Documentação técnica

As decisões de implementação deverão ser registradas neste GDD, junto das respectivas mecânicas.

A documentação técnica deverá acompanhar as decisões de design para garantir consistência entre o comportamento planejado e sua implementação na Unity.

---

# 10. Sistemas futuros

Os seguintes sistemas estão previstos para desenvolvimento, mas ainda não possuem especificações suficientes:

- Sistema de habilidades.
- Sistema de equipamentos.
- Sistema de inimigos.
- Sistema de chefes.
- Sistema de recursos e fabricação.
- Sistema de economia.
- Sistema de missões.
- Sistema de exploração.
- Sistema de progressão detalhada.
- Sistema de física e destruição avançada.
- Sistema de publicação e gerenciamento da comunidade.
- Sistema de salvamento de progresso.
- Arquitetura de rede e sincronização multiplayer.

---

# 11. Histórico de versões

| Versão | Data | Alterações |
|---|---|---|
| 0.1 | 22/12/2026 | Criação da documentação inicial. |
| 0.2 | 22/12/2026 | Confirmação dos controles, escolha da Unity e definição do foco inicial em multiplayer online. |

---

# 12. Regras de documentação

1. Decisões aprovadas devem ser documentadas neste arquivo.
2. Sugestões não aprovadas não devem ser tratadas como funcionalidades definitivas.
3. Mecânicas ainda indefinidas devem ser identificadas como pendentes.
4. Alterações em sistemas existentes devem considerar suas dependências.
5. Funcionalidades documentadas não devem ser consideradas implementadas automaticamente.
6. O GDD deve permanecer atualizado durante todo o desenvolvimento.
