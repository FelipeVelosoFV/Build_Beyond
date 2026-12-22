# BUILD BEYOND
## Game Design Document (GDD)

**Versão:** 1.0  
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
- **Conector:** criar conexões lógicas entre componentes.
- **Escala:** modificar as dimensões dos blocos.
- **Propriedades:** acessar e modificar propriedades dos componentes.
- **Espacial:** manipular a posição e a organização espacial das construções.
- **Âncora:** controlar a ancoragem da construção e iniciar ou encerrar sua simulação física.

## 7.3. Conexões

O sistema contará com conexões físicas e lógicas, tratadas separadamente.

### 7.3.1. Conexões físicas

As conexões físicas serão estabelecidas automaticamente durante a construção.

Dois blocos estarão fisicamente conectados quando estiverem encostados.

A conexão física também existirá quando dois blocos ocuparem parcial ou totalmente o mesmo espaço.

Regras:

- Blocos poderão ocupar o mesmo espaço.
- A sobreposição parcial ou total não impedirá a conexão física.
- A conexão física será estabelecida automaticamente pelo contato entre os blocos.
- Não haverá ferramenta específica para criar conexões físicas manualmente.
- As conexões físicas serão estabelecidas durante a construção.

Quando blocos perderem suas conexões físicas durante a simulação, não haverá reconexão física manual.

Se uma parte da construção for destruída ou separada, o jogador precisará recarregar a construção para recuperá-la.

### 7.3.2. Conexões lógicas

As conexões lógicas permitirão estabelecer relações entre componentes para controlar funcionalidades das construções.

A ferramenta Conector será destinada exclusivamente à criação de conexões lógicas.

Permitirão que o jogador escolha explicitamente os componentes que deseja conectar.

### 7.3.3. Conexões automáticas

O sistema contará com conexões automáticas configuráveis por teclas de atalho.

As conexões físicas e lógicas serão tratadas separadamente.

Alterar a propriedade Âncora de um bloco não deverá remover suas conexões físicas existentes.

Uma mesma construção poderá possuir vários conjuntos independentes de peças conectadas.

## 7.4. Controles dos componentes

| Componente | Controles |
|---|---|
| Rodas | W/S |
| Servos | A/D |

Esses comandos representam o controle dos componentes das construções, não os comandos de movimentação do personagem.

## 7.5. Inventário de construção

Os blocos utilizados nas construções serão consumidos do inventário do jogador.

O consumo será proporcional ao volume das peças, considerando o arredondamento para o inteiro mais próximo.

## 7.6. Manipulação espacial

O jogador poderá modificar a posição e as dimensões dos componentes.

As regras detalhadas de manipulação serão definidas posteriormente.

## 7.7. Ferramentas avançadas de edição

### 7.7.1. Seleção múltipla

O jogador poderá selecionar vários blocos simultaneamente e realizar operações sobre todos os elementos selecionados.

### 7.7.2. Seleção retangular

O jogador poderá selecionar blocos por meio de uma área retangular de seleção.

### 7.7.3. Copiar e colar

O jogador poderá copiar grupos de blocos e colá-los em outras posições da construção.

### 7.7.4. Rotação individual

Será possível rotacionar blocos individualmente, permitindo ajustar sua orientação durante a construção.

### 7.7.5. Espelhamento

O sistema permitirá espelhar construções e grupos de blocos.

### 7.7.6. Sistema de simetria

O jogador poderá utilizar um sistema de simetria para facilitar a criação de construções simétricas.

### 7.7.7. Desfazer e refazer (Undo/Redo)

O sistema permitirá desfazer ações realizadas durante a construção e refazer ações anteriormente desfeitas.

### 7.7.8. Salvamento durante a edição

O jogador poderá salvar suas construções mesmo enquanto ainda estiver trabalhando nelas.

## 7.8. Sistema de posicionamento e precisão

### 7.8.1. Sistema de grade (Grid)

Os blocos utilizarão um sistema de grade como referência para seu posicionamento.

O encaixe na grade será obrigatório e não poderá ser desativado temporariamente pelo jogador.

### 7.8.2. Coordenadas numéricas

O jogador poderá consultar e modificar valores numéricos de posicionamento dos componentes.

### 7.8.3. Movimentação por eixos

Será possível movimentar blocos individualmente ou em grupos utilizando os eixos X, Y e Z.

### 7.8.4. Rotação

O sistema permitirá rotacionar blocos utilizando incrementos configuráveis.

Exemplos:

- 15°.
- 45°.
- 90°.

### 7.8.5. Redimensionamento

Os blocos poderão ser redimensionados livremente, sem limitação obrigatória a dimensões inteiras.

### 7.8.6. Encaixe automático entre peças

O sistema permitirá encaixar automaticamente blocos próximos uns dos outros.

Esse mecanismo será independente do encaixe na grade.

### 7.8.7. Planos de referência

O jogador poderá utilizar diferentes planos de referência durante a construção:

- XY.
- XZ.
- YZ.

## 7.9. Interface e interação

### 7.9.1. Atalhos de teclado

O jogador poderá utilizar atalhos de teclado para alternar entre todas as ferramentas de construção.

### 7.9.2. Barra de ferramentas

O editor terá uma barra de ferramentas permanentemente visível durante a construção.

### 7.9.3. Personalização de atalhos

O jogador poderá personalizar os atalhos de teclado das ferramentas.

### 7.9.4. Seleção pela roda do mouse

O jogador poderá utilizar a roda do mouse para selecionar e alternar entre ferramentas de construção.

### 7.9.5. Câmera livre

O editor contará com uma câmera livre em terceira pessoa, permitindo observar a construção de diferentes ângulos.

### 7.9.6. Perspectiva e ortográfica

O jogador poderá alternar entre os modos de câmera em perspectiva e ortográfica.

### 7.9.7. Visualização Wireframe

O editor contará com um modo de visualização em arame (Wireframe), permitindo visualizar a estrutura dos blocos e construções.

### 7.9.8. Ocultação temporária

O jogador poderá ocultar temporariamente blocos individuais ou grupos de blocos para facilitar a edição.

A ocultação não deverá ser confundida com a exclusão dos componentes da construção.

## 7.10. Propriedades dos blocos

Cada bloco possuirá propriedades próprias que poderão influenciar seu comportamento e sua interação com o ambiente.

### 7.10.1. Massa

Todos os blocos possuirão massa.

O jogador poderá modificar manualmente a massa de cada bloco.

### 7.10.2. Materiais

O jogo contará com diferentes materiais para os blocos.

Exemplos:

- Madeira.
- Metal.
- Pedra.

Cada material possuirá propriedades físicas distintas.

A resistência dos blocos dependerá do material utilizado.

O jogador não poderá modificar diretamente a resistência de um bloco.

### 7.10.3. Transparência

O jogador poderá modificar a transparência dos blocos.

### 7.10.4. Colisão

O jogador poderá definir se um bloco será sólido ou atravessável.

Blocos atravessáveis ignorarão completamente as colisões físicas, inclusive aquelas relacionadas a impactos e dano por colisão.

### 7.10.5. Âncora

O jogador poderá definir se um bloco será ancorado ou livre.

- **Ancorado:** permanecerá imóvel, mesmo quando receber impactos ou forças físicas.
- **Livre:** ficará sujeito à simulação física.

A alteração dessa propriedade não deverá remover as conexões físicas existentes.

### 7.10.6. Atrito

O jogador poderá configurar o atrito dos blocos.

### 7.10.7. Elasticidade

O jogador poderá configurar a elasticidade dos blocos, influenciando seu comportamento em colisões e impactos.

### 7.10.8. Emissão de luz

Os blocos poderão emitir luz própria.

### 7.10.9. Distribuição de massa e centro de massa

A posição e a distribuição da massa dos blocos influenciarão o equilíbrio da construção.

A distribuição de massa deverá ser considerada no comportamento físico das construções.

Os cálculos e os efeitos específicos ainda serão definidos.

### 7.10.10. Gravidade

A gravidade será aplicada às construções de acordo com as regras físicas do ambiente.

O jogador não poderá modificar diretamente a intensidade da gravidade aplicada a uma construção inteira.

## 7.11. Dano, destruição e ambiente

### 7.11.1. Dano individual

Os blocos poderão sofrer dano individualmente e serem destruídos.

A resistência dependerá do material utilizado.

Não haverá deformação dos blocos antes da destruição.

### 7.11.2. Explosões e habilidades

Explosões e habilidades dos jogadores poderão destruir blocos e construções.

O dano de uma explosão será calculado individualmente para cada bloco atingido, considerando a resistência do bloco e a intensidade da explosão.

O sistema de fogo não fará parte do jogo.

Os tipos de explosões, alcance, intensidade e regras específicas de destruição ainda serão definidos.

### 7.11.3. Água e flutuação

A água afetará a física das construções.

A densidade total da construção será calculada utilizando a massa total e a soma dos volumes individuais dos blocos.

O volume de espaços vazios não será considerado. Portanto, duas construções com a mesma massa total e o mesmo volume somado de blocos terão o mesmo comportamento na água, mesmo que possuam formatos diferentes ou sejam ocas.

A densidade de referência da água será 1.

Será utilizada inicialmente uma faixa neutra de densidade entre **0,9 e 1,1**, sujeita a ajustes durante os testes de física.

Comportamento planejado:

- **Densidade muito próxima de zero:** a resistência da água será extremamente forte, fazendo com que a construção praticamente não consiga penetrar na superfície.
- **Densidade abaixo de 0,9:** a construção poderá entrar na água devido à velocidade inicial, mas será desacelerada e começará a subir.
- **Densidade entre 0,9 e 1,1:** a construção poderá entrar na água devido à velocidade inicial, mas perderá velocidade gradualmente até permanecer parada.
- **Densidade acima de 1,1:** a construção afundará.
- **Densidade extremamente alta:** a influência da água será praticamente insignificante, fazendo com que a construção afunde de maneira semelhante a uma queda livre.

A água será simulada por meio de forças físicas, sem exigir colisão sólida convencional com sua superfície.

A intensidade da força vertical aplicada pela água deverá variar de acordo com a densidade da construção.

Esse sistema permitirá que jogadores construam submarinos capazes de permanecer em determinadas profundidades e utilizem motores ou propulsores para controlar sua movimentação vertical.

Os materiais não terão efeitos adicionais na água. O comportamento será determinado pela densidade total calculada dos blocos.

### 7.11.4. Consequências estruturais da destruição

Quando um bloco for destruído, os blocos conectados a ele poderão sofrer consequências físicas.

Essas consequências poderão incluir perda de sustentação ou separação entre blocos.

Uma construção poderá se dividir em vários conjuntos independentes de blocos.

Quando isso acontecer, cada conjunto deverá funcionar como um objeto físico independente.

Blocos que perderem sua sustentação deverão cair sob efeito da gravidade.

As partes separadas deverão preservar suas velocidades e rotações de acordo com a simulação física normal.

Não haverá reconexão física durante a simulação.

As conexões físicas serão estabelecidas somente durante a construção. Caso uma parte seja perdida ou separada, o jogador precisará recarregar a construção para recuperá-la.

### 7.11.5. Estabilidade e equilíbrio

A distribuição de massa dos blocos influenciará o equilíbrio das construções.

Os efeitos específicos sobre estabilidade, tombamento e movimentação ainda serão definidos.

## 7.12. Dano por impacto e colisões

### 7.12.1. Dano por impacto

As colisões entre construções e jogadores poderão causar dano físico.

O dano por impacto permitirá criar armas e mecanismos ofensivos utilizando diferentes partes de uma construção.

Exemplos:

- Socos de mechs.
- Espadas.
- Marretas.
- Outras partes utilizadas para atingir adversários.

O jogador não precisará utilizar exclusivamente blocos de espinho para causar dano por contato.

### 7.12.2. Velocidade mínima e cálculo do dano

Existirá uma velocidade mínima de impacto para que uma colisão possa causar dano.

Colisões abaixo desse limite ainda poderão empurrar ou movimentar os objetos, mas não causarão dano.

Acima da velocidade mínima, o dano aumentará progressivamente conforme a velocidade relativa entre os objetos no momento da colisão.

A massa não será utilizada diretamente no cálculo do dano por impacto.

Isso permitirá que jogadores construam máquinas gigantescas e leves, modificando manualmente a massa dos blocos sem perder a possibilidade de causar dano por velocidade.

A fórmula exata ainda será definida.

### 7.12.3. Distribuição do dano

O dano poderá ser distribuído entre o bloco que recebeu diretamente o impacto e outros blocos da construção.

As regras de distribuição e propagação do dano ainda serão definidas.

### 7.12.4. Destruição por impacto

Caso o dano recebido ultrapasse a resistência de um bloco, ele poderá ser destruído.

A resistência continuará sendo determinada pelo material do bloco.

### 7.12.5. Colisões próprias

Uma construção não poderá causar dano a si mesma.

Partes da mesma construção poderão colidir fisicamente, mas essas colisões não deverão provocar dano entre seus próprios blocos.

### 7.12.6. Blocos ancorados

Blocos ancorados serão imunes a danos físicos causados por impacto.

### 7.12.7. Consequências das colisões

As colisões deverão alterar o movimento das construções de acordo com a simulação física.

A velocidade e o impulso dos objetos poderão ser modificados como consequência dos impactos.

A simulação deverá considerar o comportamento físico normal dos objetos, respeitando as regras específicas do jogo.

## 7.13. Simulação física no modo Construção

O jogador poderá iniciar e encerrar a simulação física da construção por meio da ferramenta apropriada de Âncora.

**Iniciar simulação:**

- O jogador desativa a âncora de toda a construção.
- A construção passa a estar sujeita à simulação física.
- Os blocos livres poderão cair, colidir e se movimentar de acordo com as regras físicas.

**Encerrar simulação:**

- O jogador ativa novamente a âncora de toda a construção.
- A simulação física é interrompida.
- O jogador poderá continuar editando a construção.

Esse mecanismo permitirá testar construções durante o processo de criação sem precisar sair do editor.

---

# 8. Movimentação do personagem

O personagem contará inicialmente com as seguintes mecânicas:

| Mecânica | Controle |
|---|---|
| Movimentação convencional | A definir |
| Corrida | Dois comandos W consecutivos |
| Pulo duplo | Dois comandos Espaço consecutivos |
| Esquiva para direita | Dois comandos D consecutivos |
| Esquiva para esquerda | Dois comandos A consecutivos |
| Esquiva para trás | Dois comandos S consecutivos |

Não haverá esquiva para frente, pois o comando W duplo será utilizado para ativar a corrida.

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
| 0.2 | 22/12/2026 | Confirmação dos controles, Unity e foco multiplayer. |
| 0.3 | 22/12/2026 | Definição das ferramentas avançadas de edição. |
| 0.4 | 22/12/2026 | Definição do sistema de posicionamento e precisão. |
| 0.5 | 22/12/2026 | Definição da interface e interação do editor. |
| 0.6 | 22/12/2026 | Definição das propriedades físicas dos blocos, materiais, dano, destruição, interação com água e controles de esquiva. |
| 0.7 | 22/12/2026 | Definição do cálculo individual de dano por explosões e da relação entre densidade total e flutuação ou afundamento das construções. |
| 0.8 | 22/12/2026 | Definição da influência da distribuição de massa no equilíbrio, gravidade não modificável pelo jogador e consequências estruturais da destruição de blocos. |
| 0.9 | 22/12/2026 | Definição do sistema de densidade e comportamento da água, dano por impacto, colisões, separação de estruturas e simulação física no editor. |
| 1.0 | 22/12/2026 | Definição da velocidade mínima e progressão do dano por impacto, distribuição de dano, destruição por impacto, regras de reconexão física e conexões automáticas por contato e sobreposição de blocos. |

---

# 12. Regras de documentação

1. Decisões aprovadas devem ser documentadas neste arquivo.
2. Sugestões não aprovadas não devem ser tratadas como funcionalidades definitivas.
3. Mecânicas ainda indefinidas devem ser identificadas como pendentes.
4. Alterações em sistemas existentes devem considerar suas dependências.
5. Funcionalidades documentadas não devem ser consideradas implementadas automaticamente.
6. O GDD deve permanecer atualizado durante todo o desenvolvimento.
