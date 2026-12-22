# BUILD BEYOND
## Game Design Document (GDD)

**Versão:** 0.8  
**Última atualização:** 22/12/2026  
**Engine:** Unity  
**Status:** Planejamento

---

# 1. Visão geral

## 1.1. Conceito

Build Beyond é um RPG sandbox de construção, exploração e combate, inspirado em jogos como Build A Boat for Treasure.

O jogo permitirá que os jogadores construam máquinas, veículos, estruturas e outros projetos utilizando um sistema modular de blocos e componentes.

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

---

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

Os blocos terão propriedades próprias de resistência, que variarão de acordo com o material utilizado.

O jogador não poderá modificar diretamente a resistência dos blocos.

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
- Quando todos estiverem prontos, o carregamento de novas construções será bloqueado.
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

---

# 6. Sistema de RPG

## 6.1. Visão geral

O jogo contará com um sistema de evolução de personagens baseado em níveis, classes e atributos.

## 6.2. Classes

O sistema contará inicialmente com cinco classes:

1. Lutador.
2. Assassino.
3. Mago.
4. Tanque.
5. Atirador.

As características, habilidades, especializações e diferenças entre as classes serão definidas posteriormente.

## 6.3. Sistema de níveis

A cada nível conquistado, o jogador receberá 3 pontos de status para distribuir entre os atributos disponíveis.

## 6.4. Atributos

| Atributo | Função |
|---|---|
| Dano físico | Aumenta o dano causado por ataques físicos. |
| Dano mágico | Aumenta o dano causado por ataques mágicos. |
| Resistência | Melhora a capacidade de resistir a danos. |
| Vida | Aumenta os pontos de vida do personagem. |
| Agilidade | Melhora características relacionadas à agilidade. |

As fórmulas de evolução e os efeitos numéricos de cada atributo ainda serão definidos.

---

# 7. Sistema de Construção

## 7.1. Visão geral

O sistema de construção utilizará blocos e componentes modulares.

O jogador poderá combinar diferentes peças para criar estruturas e máquinas com funcionalidades variadas.

## 7.2. Ferramentas principais

O sistema contará com as seguintes ferramentas:

- **Adicionar:** adicionar blocos e componentes.
- **Excluir:** remover blocos e componentes.
- **Pincel:** modificar a cor dos blocos.
- **Conector:** criar conexões manuais.
- **Escala:** modificar as dimensões dos blocos.
- **Propriedades:** acessar e modificar propriedades dos componentes.
- **Espacial:** manipular a posição e a organização espacial das construções.

## 7.3. Conexões

O sistema contará com dois tipos principais de conexões.

**Conexões automáticas**

Permitirão conectar componentes automaticamente de acordo com as configurações do sistema. Também permitirão configurar componentes por meio de teclas de atalho.

**Conexões manuais**

Permitirão
