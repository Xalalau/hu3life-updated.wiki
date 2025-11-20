<!-- !!! FORMATAÇÃO!!! -->

<!-- ################# -->
<!--
<details>
<summary></summary><p>
<br/><i></i>

modificações:
- .

Arquivos:
- []();
- []().
</p></details>
-->

# ![lupa](http://i.imgur.com/rzWQeHm.png) Modificações do Hu3-Life
<div style="padding-left:10px">
Bem-vindo ao arquivo de alterações do hu3life-updated! Ele visa ajudar na compreensão do projeto e navegação pelo código, além de guiar outros projetos a alcançar resultados semelhantes!<br/>
<br/>
Agrupamos nossas alterações em "NPCs", "Comandos", "Armas", etc. Algumas alterações mais simples estão conectadas a commits e outras mais complexas estão precedidas do caractere "▶", que é clicável e esconde ou mostra **informações diversas** como uma breve descrição das mudanças e uma lista com os arquivos alterados. De acordo com a necessidade, inserimos mais seções e detalhamento.<br/>
<br/>
</div>
---

<!-- ############################################################ -->
<!-- ############################################################ -->
<!-- ############################################################ -->
# Mudanças de base

*Alterações que funcionam no plano de fundo, normalmente servindo à vários outros códigos e incapazes de alterarem por elas mesmas a experiência de jogo.*

<!-- ############################################################ -->
<!-- ############################################################ -->
## Gerais

- [Estrutura do cvar_t alterada](https://github.com/Xalalau/hu3life-updated/commit/53635777b036c9951881ea21514dd9f092498ae0)
- [Armadura máxima ajustada para 666](https://github.com/Xalalau/hu3life-updated/commit/9c953775373f3559c10a49c5a8f59e647c861ae3)
- [Vida máxima ajustada para 169](https://github.com/Xalalau/hu3life-updated/commit/2c73404f156e1fe75dd6a74cf1347d6716ad18a0)
- [Permitir monstros por padrao no multiplayer](https://github.com/Xalalau/hu3life-updated/commit/1cdca09f97c7b577410bca3adfe194d942d827cd)
- [Mudar mensagem de desconexão do jogador](https://github.com/Xalalau/hu3life-updated/commit/e125c2b1219d7d4542a7bedcbc43e4cf0c6135d9)
- [Fazer o gordon trocar de suit só quando ele pega um](https://github.com/Xalalau/hu3life-updated/commit/ba86ca3bfd6299f785d8440d24b19c3fb4798938)
- [Atualizar compiler v142 para v143](https://github.com/Xalalau/hu3life-updated/commit/5b33b19809bc588e0ffa6aace2e4a66c4b72e155)

<!-- ################# -->
<details>
<summary>NPCs agora podem ficar imortais com a flag "Godmode"</summary><p>
<br/><i>Alguns NPCs não devem morrer.</i>

Commits:
- [Adicionada flag de Godmode para NPCs](https://github.com/Xalalau/hu3life-updated/commit/a3750b9a2515f0b54f2fd5177ae81ad5cf10c64c)
- [Fazer ajustes para build no Windows](https://github.com/Xalalau/hu3life-updated/commit/5b33b19809bc588e0ffa6aace2e4a66c4b72e155)

Modificações:
- Para fazer um monstro imortal nós usávamos nossa entidade monster_generic_god, mas conforme ficamos melhores acabamos criando essa flag para expandir tal funcionalidade.

Arquivos:
- dlls/monsters.h
- dlls/talkmonster.cpp
</p></details>

<!-- ################# -->
<details>
<summary>Sincronia de campos do jogador na direção client->server</summary><p>
<br/><i>Usado para gerir nossos campos personalizados.</i>

Modificações:
- A única forma de mandar informações do cliente para o servidor é através de comandos, então fizemos um genérico chamado "hu3_sync_ply_var" para nos servir quando for preciso sincronizar algum campo do jogador.

Commits:
- [hu3_sync_ply_var](https://github.com/Xalalau/hu3life-updated/commit/2465ff38c456b6d3fd754d49015ca4bbcd4a906c)
- [hu3_cam_crosshair e hu3_cam->value](https://github.com/Xalalau/hu3life-updated/commit/eab437282dffa113e275e2be786472c2c59f19ec)

Como usar:
- Por exemplo, em "game/client/renderer/in_camera.cpp" nós temos:

```gEngfuncs.pfnServerCmd(UTIL_VarArgs("hu3_sync_ply_var hu3_cam_crosshair %f\n", hu3_cam->value));```

- onde:
1. ```gEngfuncs.pfnServerCmd``` manda um comando para o servidor;
1. ```UTIL_VarArgs``` junta uma string com valores sem precisar de novas variáveis;
1. ```hu3_sync_ply_var``` é o comando de server que criamos para fazer a sincronia;
1. ```hu3_cam_crosshair``` é o campo do jogador que queremos alterar;
1. ```hu3_cam->value``` é o valor que queremos sincronizar.

Note que para usar o ```hu3_sync_ply_var``` não basta apenas escrever essa linha de código e achar que os valores serão atualizados, é necessário acessar o arquivo onde ele foi implementado e criar uma nova entrada de modificação de campo de usuário conforme as suas necessidades.

Arquivos:
- dlls/client.cpp
- outros
</p></details>

<!-- ################# -->
<details>
<summary>Portar funcionalidade de rodar comandos por mapa em arquivos txt</summary><p>
<br/><i>Direto do HL3Enhanced.</i>

Modificações:
- Ao começar um mapa, comandos são executados automaticamente.

Commits:
- [Base do modo cooperativo](https://github.com/Xalalau/hu3life-updated/commit/f5e09e9dd9edbb49bc610205f51cbece5446dc05)
- [Fazer ajustes para build no Windows](https://github.com/Xalalau/hu3life-updated/commit/5b33b19809bc588e0ffa6aace2e4a66c4b72e155)

Como usar:
- Basta colocar um arquivo txt com o nome do mapa e comandos nele no formato "comando" "valor", 1 comando por linha. Ao começar o mapa, os comandos são executado.
- Exemplo, c0a0.txt: 
"coop_train_spawnpoint" "train"
"coop_train_delay" "6"
"coop_remove" "bill;audiomm"
"sp_remove" "audiomm_coop"
"coop_force_changelevel" "1"
"coop_train_startspeed" "200"

Arquivos:
- dlls/world.cpp (LoadAndRunMapCommands())
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Consertos no Half-Life 1

Por hora, o halflife-updated incluiu todos os nossos consertos originais e a seção está vazia.

<!-- ############################################################ -->
<!-- ############################################################ -->
## Utilidades

<!-- ################# -->
<details>
<summary>Verificar se um jogador possui qualquer munição</summary><p>
<br/><i>Isso é necessário para desarmar totalmente o jogador em algumas partes.</i>

Commits:
- [Adicionada função WeaponsResource::HasAnyAmmo()](https://github.com/Xalalau/hu3life-updated/commit/3a53d56272699a015a68a9ebc7387ce6cdd57c0d)
- [Adicionar HasAnyAmmo no server](https://github.com/Xalalau/hu3life-updated/commit/fb3320c47492df2d6a7ca0597984ddb45bc8c338)

Modificações:
- bool CBasePlayer::HasAnyAmmo();

Retorno:
- true = possui alguma munição;
- false = não possui munição.

Arquivos:
- cl_dll/ammo.cpp
- cl_dll/ammohistory.h
- dlls/player.cpp
- dlls/player.h
</p></details>

<!-- ################# -->
<details>
<summary>Selecionar jogadores aleatoriamente</summary><p>
<br/><i>Uma forma segura e global de pegar jogadores aleatoriamente.</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/14b73d3f81bc32b4810eb59b64b2b31c34d351d8)
- [Consertada declaraçao de UTIL_GetRandomPLayerID()](https://github.com/Xalalau/hu3life-updated/commit/68ab2f2976f7b68bc90b979030424f5abbdc1f19)

Modificações:
int UTIL_GetRandomPLayerID();

Arquivos:
- dlls/multiplay_gamerules.cpp
</p></details>

<!-- ################# -->
<details>
<summary>Imprimir mensagens com códigos menos bizarros</summary><p>
<br/><i>Facilita a impressão de mensagens client-side no console, chat ou meio da tela.</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/5d906971c594a1400b914263f2f06350c3c5ed9a)
- [Fix declaração](https://github.com/Xalalau/hu3life-updated/commit/68ab2f2976f7b68bc90b979030424f5abbdc1f19)

Modificações:
- void hu3_mensagem( char string[], int opcao )

Arquivos:
- cl_dll/hud.h
- cl_dll/text_message.cpp
</p></details>

---

<!-- ############################################################ -->
<!-- ############################################################ -->
<!-- ############################################################ -->
# Mudanças no gameplay

*Alterações que por si só podem impactar diretamente a experiência de jogo.*

<!-- ############################################################ -->
<!-- ############################################################ -->
## Gerais

<!-- ################# -->

- [Jogo alterado de Half-Life para Hu3-Life no server browser](https://github.com/Xalalau/hu3life-updated/commit/70ffa9042c53ec370a68af39ef317ffd27ff3344)

<!-- ################# -->
<details>
<summary>Comando para remover armas e itens dos jogadores</summary><p>
<br/><i>Em alguns momentos nós não podemos deixar o jogador ser mortalmente perigoso.</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/edcdb1d69228667dbf1ce53815f25bcc3464cc73)
- [Conserto na declaração](https://github.com/Xalalau/hu3life-updated/commit/fdc52a13da69833587d15cc62aff0e6c9da10288)

Modificações:
- Remove todas as armas e itens do todos os jogadores.

Como usar:
- ```mp_hu3_strip 1``` = remove todas as armas e itens de todos os jogadores e automaticamente volta a valer 0.

Arquivos:
- dlls/game.cpp
- dlls/player.cpp
</p></details>

<!-- ################# -->
<details>
<summary>Modo de terceira pessoa</summary><p>
<br/><i>Não estamos nem aí que o HL não foi projetado para a terceira pessoa!</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/eab437282dffa113e275e2be786472c2c59f19ec)

Modificações:
- Torna a terceira pessoa utilizável "consertando" o modo como ela age e adicionando uma mira no ponto exato do mapa onde o jogador está olhando. Para isso, criamos os seguintes modo de uso:
   - (0) **Primeira pessoa**: visão padrão;
   - (1) **Terceira pessoa normal**: consta da câmera atrás do jogador o seguindo com suavidade;
   - (2) **Terceira pessoa com câmera solta**: o jogador pode movimentar a câmera ao redor de seu corpo enquanto está parado;
   - (3) **Terceira pessoa com jogador solto**: a câmera permanece presa na posição e o jogador pode mover seu corpo, mas ela torna a segui-lo assim que ele sai do lugar.
- Quando o jogador recarrega, a mira some e aparecem 3 pontinhos em cima de sua cabeça até acabar a ação;
- Toda alternância de modos de câmera imprime uma mensagem no HUD informando qual deles foi selecionado.

Pré-configurações necessárias:
- ```cam_idealyaw 0```
- ```cam_idealpitch 13```

Como usar:
- ```hu3_cam VALOR``` = alterne a câmera substituindo VALOR por 0, 1, 2 ou 3. Esses modos já foram explicados acima;
- ```hu3_cam_alternar``` = incrementa o valor do comando hu3_cam em 1. Este volta para 0 ao passar de 3.

Arquivos:
- cl_dll/camera.h
- cl_dll/hud.h
- cl_dll/in_camera.cpp
- cl_dll/input.cpp
- dlls/client.cpp
- dlls/crossbow.cpp
- dlls/egon.cpp
- dlls/gauss.cpp
- dlls/glock.cpp
- dlls/hornetgun.cpp
- dlls/hu3spot.cpp
- dlls/mp5.cpp
- dlls/player.cpp
- dlls/player.h
- dlls/python.cpp
- dlls/shotgun.cpp
- dlls/weapons.h
- dlls/weapons_shared.cpp
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>Modo Cooperativo</summary><p>
<br/><i>Jogar sozinho não é bom o suficiente e depender do Sven Coop é impossível graças a nossa escolha de usar o HLEnhanced, então fomos em frente e programamos o nosso próprio modo cooperativo.</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/f5e09e9dd9edbb49bc610205f51cbece5446dc05)
- [Removidos hacks de contar munição negativa](https://github.com/Xalalau/hu3life-updated/commit/dde3e18e6d2daf1b27482ec6bad2947083a78430) (bug do repositório antigo)

Gestão de nomes dos jogadores:

- Como fizemos esse modo de forma que seu funcionamento depende de ninguém se chamar "Player", um nome é pego aleatoriamente de uma lista com 120 disponíveis e atribuído a qualquer jogador que entre em partidas sem ter definido um nick. Acho que nem precisamos dizer que só porcaria nessa seleção, não é?

Ordem de (re)spawn dos jogadores:

1. Tenta dar (re)spawn dentro de um trem configurado com mp_hu3_trainspawnpoint;
1. Tenta dar respawn em relação a um landmark (jogadores que já passaram por changelevel);
1. Tenta dar (re)spawn em um info_player_coop;
1. Usa o info_player_start.

Funcionamento do changelevel:

- O changelevel é feito aproveitando a estrutura normal do singleplayer, que consta de um trigger_changelevel com um info_landmark. As interações ocorrem da seguinte forma:
   - Se o jogador entra em contato com o trigger_changelevel, ele fica transparente e sem efeitos físicos, além de receber uma mensagem de chat pessoal informando sua entrada nesse espaço;
   - Quando todos os jogadores entram no mesmo espaço, o jogo se prepara para mudar de nível. Todas as informações importantes são coletadas, o mapa muda utilizando o comando "changelevel" e então todas as informações guardadas são descarregadas de volta. Esse processo garante uma transição extremamente semelhante a do singleplayer;
   - O respawn do jogador a partir daí sempre vai se dar retornando às suas condições iniciais de loading, tendo os efeitos físicos desativados e mantendo uma transparência. Sua condição física se normaliza sozinha assim que for adequado restaurá-la;
   - Toda vez que um mapa é carregado, o anterior volta ao normal. Nós não mantemos as bagunças que os jogadores fazem, apenas as suas informações pessoais. Na verdade nem nos importamos em implementar isso porque a história é linear e não há a necessidade de voltar em nenhum mapa completado.
- As informações de changelevel só passam a existir depois de um changelevel, portanto os jogadores que acabaram de entrar terão um perfil completamente zerado e iniciarão próximo ao spawn de forma genérica, de acordo com o funcionamento deste que já foi informado aqui anteriormente;
- A troca de nível pode ser feita manualmente executando o comando "changelevel", mas ele por si só não mantém as armas e itens dos jogadores e portanto só é útil em locais onde estes se encontram sem suit e vazios;
- O posicionamento do sprite de changelevel normalmente é feito na origem dos info_landmark do mapa, mas se houver algum info_target de mesmo targetname de um info_landmark então o sprite vai na origem desse. Isso é útil para informar corretamente a posição de um trigger_changelevel, que pode não bater com a de um info_landmark.

Comandos (usamos nos arquivos .txt dos mapas):

- ```coop_remove "entidadeA;EntidadeB;Assimpordiante"``` = Remove entidades de targetname escolhidos no modo cooperativo;
- ```sp_remove "entidadeA;EntidadeB;Assimpordiante"``` = Remove entidades de targetname escolhidos no singleplayer;
- ```coop_nophysics "entidadeA;EntidadeB;Assimpordiante"``` = Deixa as entidades de targetname escolhidos com transparência e sem efeitos físicos (não modifica o funcionamento dela);
- ```coop_teleport_plys "entidadeA;EntidadeB;Assimpordiante"``` = Força os trigger_teleport de targetname escolhidos a teletransportar todos os jogadores de uma vez para o target. Isso é importantíssimo em mapas como o c1a0e, que tem cutscenes;
- ```coop_train_spawnpoint "nome_de_um_trem"``` = Faz o modo cooperativo procurar pelo func_tracktrain de targetname escolhido e spawnar os jogadores dentro dele;
- ```coop_train_delay VALOR``` = Faz um coop_train_spawnpoint configurado ter que esperar o tempo VALOR, em segundos, antes de iniciar o seu movimento;
- ```coop_train_startspeed VALOR``` = Força uma velocidade inicial VALOR unidades em um coop_train_spawnpoint configurado (padrão = 200). Usamos isso no c0a0 para iniciar o movimento do trem sem prejudicar o singleplayer;
- ```coop_force_changelevel "entidadeA;EntidadeB;Assimpordiante"``` = Força os trigger_changelevel de targetname escolhidos a se ativar imediatamente quando tocados por qualquer jogador.

Arquivos (explicados, devido a complexidade. Usei o ChatGPT para mapear a base antiga para a nova, pode conter erros nas explicações):
- dlls/hlcoop_gamerules.cpp  
  - Aqui fica o modo cooperativo em si.  
    (equivalente a game/server/gamerules/CHalfLifeCoop.cpp)

- dlls/hlcoop_gamerules.h  
  - Cabeçalhos do modo cooperativo, exportando tipos e funções usados em vários arquivos.  
    (equivalente a game/server/gamerules/CHalfLifeCoop.h)

- dlls/hu3coop.cpp  
  - Guarda a lógica das variáveis do modo coop que precisam ser acessadas e modificadas em diversos arquivos.  
    (equivalente a game/server/gamerules/CHu3LifeCoop.cpp)

- dlls/hu3coop.h  
  - Declarações/estruturas do modo coop compartilhadas entre os arquivos do servidor.  
    (equivalente a game/server/gamerules/CHu3LifeCoop.h)

- dlls/gamerules.cpp  
  - Uso vazio e generalizado do changelevel do modo coop, reaproveitado por outras regras de jogo.  
    (equivalente a game/server/gamerules/CGameRules.cpp)

- dlls/gamerules.h  
  - Declarações das regras de jogo base com suporte ao changelevel do modo cooperativo.  
    (equivalente a game/server/gamerules/CGameRules.h)

- dlls/game.cpp  
  - A seleção original do modo cooperativo foi modificada para suportar nossos códigos (InstallGameRules e afins).  
  - Declaração/registro dos comandos de console relacionados ao modo cooperativo.  
    (combina o papel de game/server/gamerules/GameRules.cpp e game/server/Server.cpp)

- dlls/game.h  
  - Cabeçalhos e forward declarations usados pela seleção de regras de jogo (inclui suporte ao modo cooperativo).  
    (equivalente a game/server/gamerules/GameRules.h)

- dlls/triggers.cpp  
  - Implementa o changelevel integrado ao modo cooperativo, conectado com a função ChangeLevelCoop().  
    (equivalente a game/server/entities/triggers/CChangeLevel.cpp)  
  - Tratamento especial a teletransportes que precisam carregar todos os jogadores de uma vez, processando o comando `"teleport_all_in_coop"`.  
    (equivalente a game/server/entities/triggers/CBaseTrigger.cpp)  
  - Entidade de modificação de fricção desativada no modo cooperativo devido a bugs. Não nos interessa consertar isso.  
    (equivalente a game/server/entities/triggers/CFrictionModifier.cpp)

- dlls/triggers.h  
  - Declarações das entidades de trigger usadas no modo coop (changelevel cooperativo, teleport_all_in_coop, friction desativada, etc.).  
    (equivalente a game/server/entities/triggers/CBaseTrigger.h e CFrictionModifier.h, se existia)

- dlls/world.cpp  
  - Precache do sprite do changelevel usado no modo cooperativo.  
    (equivalente a game/server/entities/CWorld.cpp)

- dlls/cbase.h  
  - Estruturas/base de entidades e estado global; inclui o ajuste que desativa o uso do keyvalue `"globalname"` onde ele causava problemas no modo cooperativo.  
    (equivalente a game/server/CGlobalState.cpp)

- dlls/roach.cpp  
  - Uma chamada de `GetLightLevel()` estava crashando o modo coop e por isso foi bloqueada.  
    (equivalente a game/server/entities/NPCs/CRoach.cpp)

- dlls/combat.cpp  
  - Quantidade de tripas largadas reduzidas nos NPCs para aliviar possíveis lags no modo cooperativo.  
    (equivalente a game/server/entities/NPCs/CBaseMonster.combat.cpp)

- dlls/plats.cpp  
  - Adicionado delay no início dos `func_tracktrain` para "igualar" o tempo com o singleplayer no modo cooperativo.  
    (equivalente a game/server/entities/plats/CFuncTrackTrain.cpp)

- dlls/trains.h  
  - Declarações auxiliares dos `func_tracktrain` com o delay inicial usado no modo cooperativo.  
    (equivalente ao cabeçalho associado a CFuncTrackTrain.cpp)

- dlls/singleplay_gamerules.cpp  
  - Adicionado comando `remove_in_sp` nas regras de singleplayer.  
    (equivalente a game/server/gamerules/CHalfLifeRules.cpp)

- dlls/multiplay_gamerules.cpp  
  - Ajustes nas regras de multiplayer para coexistir com o modo cooperativo customizado (integração com a seleção de regras em `game.cpp`).  
    (relacionado a game/server/gamerules/GameRules.cpp, onde a seleção original foi alterada)

- dlls/player.h  
  - Mudança na declaração de `GiveNamedItem` para suportar o modo cooperativo.  
    (equivalente a game/shared/entities/player/CBasePlayer.h)

- dlls/player.cpp  
  - Mudança na implementação de `GiveNamedItem` para suportar o modo cooperativo.  
  - Parte da gambiarra no processamento de munição no modo cooperativo.  
    (equivalente a game/server/entities/player/CBasePlayer.weapons.cpp)

- dlls/weapons.cpp  
  - Centraliza a lógica de armas afetada pelo modo cooperativo.  
  - Gambiarra no processamento de munição para funcionar corretamente com o modo coop.  
    (também equivalente a game/server/entities/player/CBasePlayer.weapons.cpp)

- dlls/weapons.h  
  - Declarações das funções/helpers de armas usadas pela gambiarra de munição no modo cooperativo.  
    (header correspondente à mesma gambiarra de CBasePlayer.weapons.cpp)

- dlls/knife.cpp  
  - No cooperativo a latinha não salvava o sprite selecionado após um changelevel; aqui foi ajustado para garantir que o sprite correto seja restaurado.  
    (equivalente a game/shared/entities/weapons/CKnife.cpp/.h)

- dlls/glock.cpp  
- dlls/mp5.cpp  
- dlls/shotgun.cpp  
- dlls/crossbow.cpp  
- dlls/egon.cpp  
- dlls/gauss.cpp  
- dlls/python.cpp  
- dlls/rpg.cpp  
- dlls/pipewrench.cpp  
- dlls/flyingcrowbar.cpp  
- dlls/flyingtourossecondary.cpp  
  - Ajustes pontuais de armas para se comportarem corretamente no modo cooperativo (integração com a lógica de munição/respawn usada em `player.cpp` e `weapons.cpp`).  
    (não tinham entradas específicas na lista antiga; relacionados indiretamente à “gambiarra no processamento de munição”)

- dlls/client.cpp  
  - Integração do client (HUD/menus/efeitos) com o modo cooperativo, espelhando as mudanças das regras de jogo no servidor.  
    (sem equivalente direto na lista antiga; corresponde à parte client do sistema coop)

- dlls/cdll_dll.h  
  - Definições compartilhadas entre client e servidor usadas pelos comandos e recursos do modo cooperativo.  
    (sem equivalente direto listado, mas complementa o antigo Server.cpp)

- dlls/subs.cpp  
  - Funções auxiliares chamadas por entidades e triggers, incluindo rotinas usadas pelo modo cooperativo.  
    (sem uma entrada explícita na lista antiga, mas faz parte da cola do sistema)

- dlls/world.cpp  
  - (já descrito acima com o precache do sprite do changelevel, mantido aqui mesmo.)

Arquivos de build / projeto

- linux/Makefile.hldll  
  - Atualizado para compilar os novos arquivos (modo cooperativo, armas auxiliares, etc.) no Linux.

- projects/vs2019/hldll.vcxproj  
  - Projeto do Visual Studio atualizado para incluir os arquivos do modo cooperativo e as armas relacionadas.

- projects/vs2019/hldll.vcxproj.filters  
  - Organização dos arquivos do modo cooperativo e armas no Solution Explorer do VS2019 (apenas organização, sem efeito no runtime).
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Física

<!-- ################# -->
<details>
<summary>Efeitos de danos e gore</summary><p>
<br/><i>As tripas voam enlouquecidamente pelo mapa cagando tudo de sangue..</i>

Commits:
- [Adicionado comando hu3_gore](https://github.com/Xalalau/hu3life-updated/commit/3e2cdc983a1fd6c0cb52bfd76970ec0c8932ca4c)
- [Espirro de sangue nos aliens agora é controlado por hu3_gore](https://github.com/Xalalau/hu3life-updated/commit/c19797d750a06db67a6f84ad0888f501502127e1)
- [Adicionar um verde escuro no sangue de vários inimigos](https://github.com/Xalalau/hu3life-updated/commit/ab960ee5db974e51d563a3117619e42ff606d0af)
- [Dano nos aliens os faz espirrarem sangue amarelo](https://github.com/Xalalau/hu3life-updated/commit/913a128951ff3695bd13735a41c114a218101d88)
- [NPCs podem ser arremessados ao morrerem](https://github.com/Xalalau/hu3life-updated/commit/36454a67513523c44109275ef5c5d1e62d69d796)
- [Corrigir trecho duplicado em hu3_gore](https://github.com/Xalalau/hu3life-updated/commit/6d1181ba69a580185e3957cd2b39a430a13b03cd)

Modificações:
- A quantidade de tripas liberadas foi aumentada;
- A quantidade de decalques de sangue posicionados foi aumentado;
- Quando as tripas são soltas elas aceleram em vez de desacelerar;
- Quando as tripas atingem a velocidade máxima, elas começam a sumir aos poucos;
- Os NPCs são arremessados para trás com um ângulo de 0 até 45º, do chão para cima, e força entre 0 e 800 unidades;
- Todos os inimigos ao levarem dano soltam filetes de sangue amarelo.

Arquivos:
- dlls/combat.cpp
- dlls/game.cpp
- dlls/util.h
- dlls/weapons.cpp

Comandos:

- ```hu3_gore VALOR"``` = Troque VALOR por 0 ou 1 para desativar ou ativar o gore exagerado do Hu3-Life.
</p></details>

<!-- ################# -->
<details>
<summary>Wall jumping</summary><p>
<br/><i>Pegamos isso [daqui](http://articles.thewavelength.net/226/) e portamos para o nosso mod.</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/ce9969d47d2d38fbb7f33174690167fcd25ce48b)

Modificações:
- Ao pular contra paredes e começar a escorregar por elas, o player pode, antes de tocar no chão, apertar os botões movimentação para direções diferentes e tornar a pular como se estive se impulsionando nela. Isso é muito interessante pois possibilita escalar becos e locais bizarros nos mapas.

Arquivos:
- pm_shared/pm_shared.cpp
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Interface

<!-- ################# -->
<details>
<summary>Chat dos jogadores</summary><p>
<br/><i>O local certo para praticar spam!</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/75cbbc793a9d7e7ed36305ba77b0109e59a2235e)
- [Consertar crash](https://github.com/Xalalau/hu3life-updated/commit/bac86a31ba02336c0437810d4c89b6632b8bc605)

Modificações:
- A ideia aqui é diversificar os tipos de mensagens de chat e suas cores, que são explicadas mais abaixo;
- O limite de mensagens na tela subiu de 5 para 8;
- O chat foi movido para esquerda embaixo, que é um lugar familiar para ele;
- Removida a proteção contra spam. Isso aqui é Hu3-Life!

Suporte para impressão com mais cores - modos disponíveis:
- Mensagens de função:
   - Aparecem apenas para o jogador atual e não mostram o nome deste;
   - São geradas por funções dentro do código do jogo.
- Mensagens de chat:
   - Aparecem para todos os jogadores e exibem o nome do jogador que escreveu a mensagem;
   - Podem se comportar como mensagens de função mas se exibindo para todos (isso é útil para uso em certos comandos do Hu3);
   - São geradas pela escrita dos jogadores no chat do jogo ou pelo uso do comando "say" no console.

Controle da cor:

- É feito pela adição de caracteres especiais no final das mensagens, que são:
   - ```|b``` = Deixa a mensagem azul (Blue)
   - ```|r``` = Deixa a mensagem vermelha (Red)
   - ```|g``` = Deixa a mensagem verde (Green)
   - ```|y``` = Deixa a mensagem cinza (graY) (foda-se)
- Se esses caracteres forem omitidos, a cor fica amarela;
- Se a letra após o ```|``` estiver maiúscula, a mensagem de chat sai no "modo de função".
- Não é possível usar a cor amarela nas mensagens de função.

Arquivos:
- cl_dll/saytext.cpp
- dlls/client.cpp
</p></details>

<!-- ################# -->
<details>
<summary>HUD do Hu3 Suit</summary><p>
<br/><i>O visor do Hu3 Suit jamais poderia ser igual ao do hev-suit!</i>

Commits:
- [Implementação](https://github.com/Xalalau/hu3life-updated/commit/ce7afedd7ac717f354e38a1642d9113ba5e878e9)
- [Input do chat personalizado movido para posição correta](https://github.com/Xalalau/hu3life-updated/commit/458106f83d1d68ead242fa3d6748414fbddf613e)
- [Corrigida cor no HUD](https://github.com/Xalalau/hu3life-updated/commit/0f602566c1115b30a99038155459937114670131)
- [Conserto da lanterna no HUD](https://github.com/Xalalau/hu3life-updated/commit/d8eb22a16ebf68efe976df57c3365d7ede5acd0f)

Modificações:
- Adicionado cores branca, um tico cinza e cinza;
- Diversas partes do HUD foram recoloridas;
- Adicionadas configurações para colocar o menu de armas na esquerda, centro ou esquerda;
- Menu de armas movido para a esquerda;
- Espaços dos números redimensionados para melhor exibição;
- Movi o ícone e o número de sangue para cima;
- Movi o ícone e o número armadura para o antigo local do sangue;
- O ícone da lanterna foi movido para a antiga região do ícone da armadura;
- O sprite da lanterna desligada foi escondido;
- O traço que separa o sangue da armadura foi deletado;
- Os ícones de dano foram reposicionados acima da nova região do sangue;
- Inverti a ordem de exibição dos ícones de itens e armas coletados (começa por cima agora).

Arquivos:
- cl_dll/ammo.cpp
- cl_dll/ammohistory.cpp
- cl_dll/battery.cpp
- cl_dll/flashlight.cpp
- cl_dll/health.cpp
- cl_dll/hud.h
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Entidades

<!-- ############################################################ -->
### Armas

<!-- ################# -->
<details>
<summary>weapon_357</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CPython.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CPython.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_crossbow</summary><p>
<br/><i>Arma Relógio 4:20 - Nossos atiradores de elite utilizam esse equipamento.</i>

Commits:
- [Crossbow velocidade aleatória no projétil](https://github.com/Xalalau/hu3life-updated/commit/11fdc21dc87097b24ab6f1d6a65425bf2b794feb)

Modificações:
- Suporte a mira em terceira pessoa;
- Projéteis saem com velocidades aleatórias, que vão de quase parando a instantânea.

Arquivos:
- dlls/crossbow.cpp
</p></details>

<!-- ################# -->
<details>
<summary>weapon_crowbar</summary><p>
<br/><i>Dê bananadas nos seus inimigos até que eles morram!</i>

Commits:
- [Adicionado tiro secundário na arma banana](https://github.com/Xalalau/hu3life-updated/commit/a5794875f634f92cf1f5636f5a761b596206c6b8)
- [Secundário da banana a joga deitada e na direcao do jogador](https://github.com/Xalalau/hu3life-updated/commit/6b0f2c12c1acf1b29e5df643b6c16ee16bf8faf5)

Modificações:
- Foi adicionado o tiro secundário, que é a capacidade do jogador varejar a banana em alguém.

Arquivos:
- dlls/crowbar.cpp
- dlls/flyingcrowbar.cpp
- dlls/weapons.cpp
- dlls/weapons.h
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
</p></details>

<!-- ################# -->
<details>
<summary>weapon_displacer</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CDisplacer.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CDisplacer.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_eagle</summary><p>
<br/><i>A "Cornus", antiga "Touros" - uma arma extremamente interessante! Ela funciona muito bem (como a gente quer...)! Disclaimer: essa arma é um desastre de bugs.</i>

Commits:
- [Adicionar arma Cornus](https://github.com/Xalalau/hu3life-updated/commit/8e8119d0f4d66f6a5c7cd142b7a66d9d599f06b3)
- [Corrigir um problema de animação da Cornus e adicionar um disclaimer](https://github.com/Xalalau/hu3life-updated/commits/master/?after=c2c80532752b73d37b7e0a54d1f0579c608b9f8c+69)
- [Adicionar knife e deagle no fgd](https://github.com/Xalalau/hu3life-updated/commit/9b2f3de64a8106643808825c7acbcffdbdc142ed)
- [Remover modificações do fgd, nós temos um separado](https://github.com/Xalalau/hu3life-updated/commit/9b91fc3c70679b2116f19f315cc69ea4db1b07af)
- [Arma Cornus agora é realmente arremessada durante reload](https://github.com/Xalalau/hu3life-updated/commit/856cdb7482403a7f68dc3949779b4b78eef5fce8)
- [Tempos de animações idle corrigidos na Cornus](https://github.com/Xalalau/hu3life-updated/commit/7619e348637a37e5422979343a0da6307da9e700)
- [Arma Cornus quando cai agora aponta para qualquer lado](https://github.com/Xalalau/hu3life-updated/commit/af7ca9ad5a80e24c10d01ad75e30fd2e6a089cda)
- [Correção na declaração de variáveis da arma Cornus](https://github.com/Xalalau/hu3life-updated/commit/f6700020336c46dad290927562e073f709dfbc80)
- [Cornus: sincronia resolvida, diversos efeitos melhorados](https://github.com/Xalalau/hu3life-updated/commit/47e97a32f2ebdac58d72f9ae803f8fbfa91cb659)
- [Remover CFlyingTouros::GetQuality()](https://github.com/Xalalau/hu3life-updated/commit/51983d8968c0e982992b192182020ac3c5fb21a0)
- [Chances da cornus atirar sozinha reduzidas de entre 10% e 30% para entre 3% e 13%](https://github.com/Xalalau/hu3life-updated/commit/6a195ef04aeace6f7cbc789b24259b77b0c4f108)
- [Corrigir algumas discrepâncias no port da Cornus (arma ainda não funcional)](https://github.com/Xalalau/hu3life-updated/commit/ebf8f21fb8e5da210ef325ddd0ea756f92a0bcb5)
- [Refatorar Cornus (adaptada a codebase nova, ainda bugada além do normal)](https://github.com/Xalalau/hu3life-updated/commit/006ed173d9cb7a8d028491ea7db13ec1bfae272c)

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Suporte a mensagens de chat client-side do Hu3-Life;
- Sistema de qualidade de 1 até 9, onde 1 é péssimo. __Todas as porcentagens de mal funcionamento variam em proporção a isso!__;
- Possíveis efeitos de defeitos:
   - Dano físico;
   - Faíscas;
   - Tela piscar vermelha;
   - Tela tremer;
   - Arma ser varejada;
   - Sons de defeitos.
- Tiro secundário:
   - Joga a arma fora pois ela meio que é inútil;
   - Armas descartadas mantêm suas qualidades e a munições em cartucho.
- Tiro primário:
   - O primeiro tiro define uma qualidade aleatória;
   - 3% a 17% de chance da arma travar e não atirar mais até que o jogador a recarregue;
   - 1% a 9% de chance da arma quebrar (com efeitos). Fica o modelo dela quebrada no chão;
   - 1% a 8% de chance da arma estragar sozinha toda a munição (com efeitos).
- Quantidade de balas atiradas (convertendo a qualidade de 1 a 9 para de 0.0 a 1.0):
   - até 25%, inclusive: 1 bala;
   - entre 25% e 50%, inclusive: 1 ou 2 balas;
   - entre 50% e 75%, inclusive: de 1 a 4 balas;
   - entre 75% e 100%, inclusive: de 2 a 7 balas.
- Precisão:
   - Qualidades baixas desviam mais o ângulo de tiro do que as altas, portanto erram mais os alvos;
   - É difícil dizer exatamente o quanto a arma é ruim nessa parte porque existem bugs no HL aqui, mas tudo funciona bem o suficiente para o Hu3-Life.
- Chances constantes:
   - Entre 4 e 7 segundos tem entre 3% e 13% de chance da arma atirar sozinha. Leva 12 segundos para isso começar a rodar inicialmente. 30% de chance de levar dano de 1 a 5 por estilhaços (causa efeitos). Nota: essa função causa pequenos erros de sincronia nas balas, mas que são resolvidos logos no jogo. Como o efeito é interessante e a arma bem zoada, ele não foi desativado, mas reduzimos bastante sua probabilidade.

Comandos (auxiliares, sem efeitos se usados manualmente):
- ```hu3_touros_qualidade_inicial``` =  Sincronida da qualidade inicial;
- ```hu3_touros_municao_inicial``` = Sincronida da municao primaria inicial;
- ```hu3_touros_municao_sync``` = Sincronida da municao primaria continuamente.

Arquivos:
- cl_dll/ev_hldm.cpp
- cl_dll/ev_hldm.h
- cl_dll/hl/hl_events.cpp
- cl_dll/hl/hl_weapons.cpp
- dlls/cdll_dll.h
- dlls/combat.cpp
- dlls/deserteagle.cpp
- dlls/flyingtouros.cpp
- dlls/flyingtourossecondary.cpp
- dlls/game.cpp
- dlls/game.h
- dlls/gamerules.cpp
- dlls/multiplay_gamerules.cpp
- dlls/player.cpp
- dlls/skill.h
- dlls/weapons.cpp
- dlls/weapons.h
- linux/Makefile.hl_cdll
- linux/Makefile.hldll
- projects/vs2019/hl_cdll.vcxproj
- projects/vs2019/hl_cdll.vcxproj.filters
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters

</p></details>

<!-- ################# -->
<details>
<summary>weapon_gauss</summary><p>
<br/><i>Cajado Maçom Supremo - Uma relíquia mágica da maçonaria, com grande poder de destruição.</i>

Commits:
- [Adicionado Cajado Maçom Supremo](https://github.com/Xalalau/hu3life-updated/commit/5be79127c0f55e1b68011618b25d376b01cdef01)
- [Nerfar um pouco o ataque 1 ignorante do cajado maçom](https://github.com/Xalalau/hu3life-updated/commit/67ff55a97aa3112f388d502b6aaef7ffb97224d1)

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- O tiro primário continua sendo o laser amarelo, mas agora ele causa explosões nos alvos. Também foi aumentada a máxima quantidade de ricocheteios e o ângulo mínimo para que isso aconteça - caso o jogador acerte o mapa;
- O tiro secundário foi modificado de forma que o jogador, ao segurar o botão direito do mouse, carrega a arma até que ela atire. A composição disso consta de 3 estágios de emissões diferentes de anéis de força (cada um com sua cor, área e dano a NPCs), que terminam em um tiro de laser vermelho com dano altíssimo (o qual fere e vareja para trás o próprio jogador, pisca a tela na cor vermelha e solta um infame som de "BRASIL IL IL IL!").

Arquivos:
- dlls/gauss.cpp
- dlls/weapons.h
</p></details>

<!-- ################# -->
<details>
<summary>weapon_egon</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CEgon.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CEgon.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_glock</summary><p>
<br/><i>Arma Pistola Gangster - Objeto digno de um gangster e manipulado por um deus (Gordon). Obviamente ela é sacada e usada na altura da cabeça, pois isso dá estilo às mortes dos inimigos.</i>

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Tempo de recarga alterado para bater com as novas animações.

Arquivos:
- [game/shared/entities/weapons/CGlock.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CGlock.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_grapple</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa;
- Consertos portados de [halflife-op4-updated](https://github.com/SamVanheer/halflife-op4-updated).

Arquivos:
- [game/shared/entities/weapons/CBarnacleGrapple.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CBarnacleGrapple.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_handgrenade</summary><p>
<br/><i>Feijoada - Um produto brasileiro.</i>

Commits:
- [Adicionado som de delícia na arma Feijoada Explosiva](https://github.com/Xalalau/hu3life-updated/commit/ee065cab1c3a5079affd877a057553dfc9c6f531)

Modificações:
- Tempos de ações ajustados para as novas animações;
- Adicionado o som "AH, QUE DELICIA" no ataque primário.

Arquivos:
- [game/shared/entities/weapons/CHandGrenade.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CHandGrenade.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_hornetgun</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CHornetGun.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CHornetGun.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_knife</summary><p>
<br/><i>A Latinha da Pichação profissional dos vagabundos.</i>

Commits:
- [Portar weapon_knife](https://github.com/Xalalau/hu3life-updated/commit/8c2f3a85e67053543dcbae33a4cd856a691f7ff7)
- [Adicionar skill e dano na base na knife](https://github.com/Xalalau/hu3life-updated/commit/18ec1d08386a564b8eb20a274f8500067998f635)
- [Adicionada Latinha de Pichação](https://github.com/Xalalau/hu3life-updated/commit/86764561347eeca188e6e510772bc6a79dfc899f)
- [Adicionar knife e deagle no fgd](https://github.com/Xalalau/hu3life-updated/commit/9b2f3de64a8106643808825c7acbcffdbdc142ed)
- [Remover modificações do fgd, nós temos um separado](https://github.com/Xalalau/hu3life-updated/commit/9b91fc3c70679b2116f19f315cc69ea4db1b07af)
- [Fazer ajustes para build no Windows](https://github.com/Xalalau/hu3life-updated/commit/5b33b19809bc588e0ffa6aace2e4a66c4b72e155)

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Tempos de ações ajustados para as novas animações;
- Ataque primário posiciona decalques no mapa. São bolinhas que em sequência formam linhas, aproximadamente;
- Ataque primário também causa dano nos inimigos;
- Ataque secundário alterna entre vários decalques para variar as cores e fazer fundos;
- Adicionados novos sons;
- 3% de chance de executar o som "Eu pichava sim e curtia muito..." durante ataque primário ou secundário.

Arquivos:
- cl_dll/ev_hldm.cpp
- cl_dll/ev_hldm.h
- cl_dll/hl/hl_events.cpp
- cl_dll/hl/hl_weapons.cpp
- dlls/cdll_dll.h
- dlls/gamerules.cpp
- dlls/knife.cpp
- dlls/player.cpp
- dlls/skill.h
- dlls/weapons.cpp
- dlls/weapons.h
- linux/Makefile.hl_cdll
- linux/Makefile.hldll
- projects/vs2019/hl_cdll.vcxproj
- projects/vs2019/hl_cdll.vcxproj.filters
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters

</p></details>

<!-- ################# -->
<details>
<summary>weapon_m249</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CM249.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CM249.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_mp5</summary><p>
<br/><i>Arma ainda indefinida.</i>

Commits:
- [Adicionada melhor precisão na AK 47](https://github.com/Xalalau/hu3life-updated/commit/696902490562b80ca66b7c2d2b5ed21be61d57b8)

modificações:
- Suporte a mira em terceira pessoa;
- Precisão melhorara em 2x no multiplayer e 3x no singleplayer.

Arquivos:
- dlls/mp5.cpp
</p></details>

<!-- ################# -->
<details>
<summary>weapon_pipewrench</summary><p>
<br/><i>Vassouras nos lembram Feminismo e Exército Brasileiro.</i>

Commits:
- [Portar pipewrench](https://github.com/Xalalau/hu3life-updated/commit/e58649909d87bc825c0e262ca75e5ca2c42e5cf1)
- [Adicionada Vassoura Piaçava](https://github.com/Xalalau/hu3life-updated/commit/1b1cd058c2371f1a503562e2e1505a3deeaa2f32)
- [Remover modificações do fgd, nós temos um separado](https://github.com/Xalalau/hu3life-updated/commit/9b91fc3c70679b2116f19f315cc69ea4db1b07af)
- [Fazer ajustes para build no Windows](https://github.com/Xalalau/hu3life-updated/commit/5b33b19809bc588e0ffa6aace2e4a66c4b72e155)

Modificações:
- Tempos de ações ajustados para as novas animações;
- Ataque primário desfere golpes de vassoura;
- 10% de chance de reproduzir o som "Varre varre vassourinha!!";
- Ataque secundário joga o oponente bem longe. Caso o jogador segure o botão do mouse, o ataque se mantém preparado.

Arquivos:
- cl_dll/ev_hldm.cpp
- cl_dll/ev_hldm.h
- cl_dll/hl/hl_events.cpp
- cl_dll/hl/hl_weapons.cpp
- dlls/cdll_dll.h
- dlls/game.cpp
- dlls/gamerules.cpp
- dlls/pipewrench.cpp
- dlls/player.cpp
- dlls/skill.h
- dlls/weapons.cpp
- dlls/weapons.h
- fgd/halflife.fgd
- linux/Makefile.hl_cdll
- linux/Makefile.hldll
- projects/vs2019/hl_cdll.vcxproj
- projects/vs2019/hl_cdll.vcxproj.filters
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>weapon_satchel</summary><p>
<br/><i>Churrasqueira Controle Remoto.</i>

Commits:
- [Adicionada arma Churrasqueira Controle Remoto](https://github.com/Xalalau/hu3life-updated/commit/c32f1adb79040959a116c5f9c1258087d80bb2cd)

Modificações:
- Adicionado o som "Aperta o número 1, liga".

Arquivos:
- dlls/satchel.cpp
</p></details>

<!-- ################# -->
<details>
<summary>weapon_shockrifle</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CShockRifle.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CShockRifle.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_shotgun</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CShotgun.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CShotgun.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_sniperrifle</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CSniperRifle.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CSniperRifle.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_sporelauncher</summary><p>
<br/><i>Arma ainda indefinida.</i>

modificações:
- Suporte a mira em terceira pessoa.

Arquivos:
- [game/shared/entities/weapons/CSporeLauncher.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CSporeLauncher.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_tripmine</summary><p>
<br/><i>Mina Pênis de Parede.</i>

Commits:
- [Adicionada World View na Mina Pênis de Parede](https://github.com/Xalalau/hu3life-updated/commit/dfa910ff6c5182ff73338fddffe9123683af4ac4)
- [Adicionado jato/mancha de porra na Mina Pênis de Parede](https://github.com/Xalalau/hu3life-updated/commit/0d62a3b4a675744785470824f97555e3b9e40751)

Modificações:
- Jato de porra ao invés de laser; (kkkkkkkk)
- Mancha de porra na parede;
- Utilização de modelo um extra para bom suporte ao modo world.

Arquivos:
- dlls/tripmine.cpp
</p></details>

<!-- ############################################################ -->
### Gerais

<!-- ################# -->
<details>
<summary>beam</summary><p>
<br/><i>Os lasers do HL no geral.</i>

Commits:
- [Todos os lasers foram engrossados em 50 unidades](https://github.com/Xalalau/hu3life-updated/commit/c60acb666567f0e66506e6cb73f07f0aa2af0d9c)

Modificações:
- Foram engrossados em 50 unidades. Não tem miserinha com laser nesse mod não!

Arquivos:
- dlls/effects.cpp
</p></details>

<!-- ################# -->
<details>
<summary>foodshooter</summary><p>
<br/><i>Espalha comidas brasileiras pelo ambiente.</i>

Commits:
- [Adicionado foodshooter](https://github.com/Xalalau/hu3life-updated/commit/ec1777d4e859cc106def9f4339d1099cd755b2fb)

Modificações:
- É apenas uma cópia do gibshooter mas que utiliza os nossos modelos de comida.

Arquivos:
- dlls/effects.cpp
</p></details>

<!-- ################# -->
<details>
<summary>func_healthcharger</summary><p>
<br/><i>Unidade de Parede do SUS - O governo não cuida de você só na vida real, ele cuida de você no Hu3-Life também!</i>

Commits:
- [Adicionada Unidade SUS de Parede](https://github.com/Xalalau/hu3life-updated/commit/547d84e7d45452849a84835415562703ab19a912)

Modificações:
- Causa entre 7 pontos de cura ou dano no jogador a cada pulso até que não tenha mais carga no aparelho, mas sem nunca deixar a vida ficar abaixo de 1.

Arquivos:
- dlls/healthkit.cpp
</p></details>

<!-- ################# -->
<details>
<summary>func_parent</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Commits:
- [Adicionar func_parent](https://github.com/Xalalau/hu3life-updated/commit/e9f3f1c3dda1820f15fcd99434066fd73292f5da)
- [Atualizar set origin do func_parent](https://github.com/Xalalau/hu3life-updated/commit/aae001c8a3b12a94a77b03a30e4dd863e436e84f)

Modificações:
- Ao se mover, essa entidade arrasta consigo até 16 outras entidades. Ex: parede de espinhos mortal, que é composta por várias partes.

Arquivos:
- dlls/cbase.h
- dlls/func_parent.cpp
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>info_player_coop</summary><p>
<br/><i>Um dos nossos spawns especiais para o modo cooperativo.</i>

Modificações:
- Essa é uma entidade citada pelo código da Valve porém não implementada. Em ordem para ter um modo cooperativo funcional, nós clonamos o info_player_start e apenas trocamos seu nome.

Arquivos:
- [game/server/entities/spawnpoints/CInfoPlayerCoop.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/spawnpoints/CInfoPlayerCoop.cpp);
- [game/server/entities/spawnpoints/CInfoPlayerCoop.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/spawnpoints/CInfoPlayerCoop.h).
</p></details>

<!-- ################# -->
<details>
<summary>item_sodacan</summary><p>
<br/><i>No Hu3-Life os refrigerantes fazem muito bem!</i>

Commits:
- [Latinhas de refri agora recuperam 50 de vida](https://github.com/Xalalau/hu3life-updated/commit/7b87bb746e8d7efd27e1a869d65333a0de974e1e)

Mudanças:
- Agora as latinhas recuperam 50 de vida - é pura saúde!

Arquivos:
- dlls/effects.cpp
</p></details>

<!-- ################# -->
<details>
<summary>player</summary><p>
<br/><i>Hu3-Suit.</i>

Modificações:
- Fazer o gordon usar o suit só quando ele pega um.

Arquivos:
- [game/server/entities/items/CItemSuit.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/items/CItemSuit.cpp);
- [game/server/entities/player/CBasePlayer.server.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/player/CBasePlayer.server.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>point_cmd</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Commits:
- [Adicionado point_cmd (por](https://github.com/Xalalau/hu3life-updated/commit/5f230797e5e8a2d4b1e51a562b8fff86668e4fbd) @NickMBR [e](https://github.com/Xalalau/hu3life-updated/commit/5f230797e5e8a2d4b1e51a562b8fff86668e4fbd) @Xalalau[)](https://github.com/Xalalau/hu3life-updated/commit/5f230797e5e8a2d4b1e51a562b8fff86668e4fbd)

Mudanças:
- Executa comandos de console de acordo com um target escolhido e depois se destrói. É ativada por outra entidade (via target).

Argumentos:
- command: comando a ser executado
- hu3target: escolher uma das seguintes opções, que faz o comando rodar [...]:
   - "clients" = em cada jogador;
   - "server" = no servidor;
   - "random client" = em um jogador qualquer.

Arquivos:
- dlls/subs.cpp
</p></details>

<!-- ################# -->
<details>
<summary>point_counter</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Commits:
- [Adicionado point_counter (por](https://github.com/Xalalau/hu3life-updated/commit/4b3fd4058fd98df7da35790105495bddfccfa932) @NickMBR[)](https://github.com/Xalalau/hu3life-updated/commit/4b3fd4058fd98df7da35790105495bddfccfa932)

Modificações:
- Incrementa um número inteiro até que ele atinja certo valor e então ativa outra entidade selecionada;
- A contagem é exibida no HUD.

Arquivos:
- dlls/subs.cpp
</p></details>

<!-- ################# -->
<details>
<summary>point_timer</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Commits:
- [Adicionado point_timer (por](https://github.com/Xalalau/hu3life-updated/commit/66506597408434cd789feb351fcd004f350c6cfe) @NickMBR[)](https://github.com/Xalalau/hu3life-updated/commit/66506597408434cd789feb351fcd004f350c6cfe)

Modificações:
- Ativa entidades após certo tempo;
- A contagem é exibida no HUD.

Arquivos:
- dlls/subs.cpp
</p></details>

<!-- ################# -->
<details>
<summary>trigger_cmd</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Commits:
- [Adicionado trigger_cmd (por](https://github.com/Xalalau/hu3life-updated/commit/1351264b5aab10068ac5b061b356ed08da6be2ab) @NickMBR [e](https://github.com/Xalalau/hu3life-updated/commit/1351264b5aab10068ac5b061b356ed08da6be2ab) @Xalalau[)](https://github.com/Xalalau/hu3life-updated/commit/1351264b5aab10068ac5b061b356ed08da6be2ab)

Modificações:
- Executa comandos de console de acordo com um target escolhido e depois se destrói. É ativada quando o jogador entra em contato com ela.

Argumentos:
- command: comando a ser executado
- hu3target: escolher uma das seguintes opções, que faz o comando rodar [...]:
   - "clients" = em cada jogador;
   - "server" = no servidor;
   - "activator" = no jogador que ativou o trigger;
   - "random client" = em um jogador qualquer.

Arquivos:
- dlls/triggers.cpp
</p></details>

<!-- ################# -->
<details>
<summary>trigger_weapon_condition</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Commits:
- [Adicionar trigger_weapon_condition](https://github.com/Xalalau/hu3life-updated/commit/c41ce24d628bf60a8a4cf838b9795618cfd93f1f)

Modificações:
- Ao ser tocada ou ativada por target, ela reage às condições de armamento presente:
   - Se qualquer dos jogadores tiver uma arma com munição, ativamos uma primeira entidade apontada;
   - Se no máximo os jogadores tiverem armas mas sem munição, ativamos uma segunda entidade apontada;
   - Se ninguém tiver armas, ativamos uma terceira entidade apontada.

Arquivos:
- dlls/triggers.cpp
</p></details>

<!-- ############################################################ -->
### Monstros

<!-- ################# -->
<details>
<summary>bope_aereo</summary><p>
<br/><i>O helicóptero do Bope.</i>

Commits:
- [Adicionado bope_aereo](https://github.com/Xalalau/hu3life-updated/commit/ee10087d56195f12fb8e9f5b4d7c4307991e72f1)
- [Corrigir inclusão de osprey.h no projeto do windows](https://github.com/Xalalau/hu3life-updated/commit/f32d4c862723cd6de05b29c58f3b1fbda934c775)

Modificações:
- Copiamos outra entidade de avião e mudamos o modelo. Por enquanto esse helicóptero ainda tem o status de rascunho.

Arquivos:
- dlls/airbope.cpp
- dlls/osprey.cpp
- dlls/osprey.h
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>monster_barnacle</summary><p>
<br/><i>Samambaia Carnívora do Acre - Muito conhecida por ingerir carne humana.</i>

Commits:
- [Aumetar velocidade de captura de presa da samambaia do Acre](https://github.com/Xalalau/hu3life-updated/commit/bc28c5e4df2bc77c77458230d964e7138b15a430)

Modificações:
- Velocidade de puxada aumentada;
- Sangue alterado de 25 para 1;
- Ignora jogadores com godmod.

Arquivos:
- dlls/barnacle.cpp
</p></details>

<!-- ################# -->
<details>
<summary>monster_bigmomma</summary><p>
<br/><i>Bicho Piruleta - Um rapaz pelado, verde e gigante do Acre. Suas atividades são saltitar e rir. Ele é conhecido pela capacidade de defecar pequenos aliens nativos desse estado e por poder varejar bolas de porra a muitos metros de distância.</i>

Modificações:
- Posição do ataque "Bola de Porra" ajustada;
- Pode soltar até 100 aliens;
- Seu nível de danos sofridos foi adequado ao Hu3-Life.

Arquivos:
- [game/server/entities/NPCs/CBigMomma.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBigMomma.cpp);
- [game/server/entities/NPCs/CBigMomma.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBigMomma.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_bullchicken</summary><p>
<br/><i>Dinossauro Cidadão Do Acre - Um habitante como qualquer outro desse estado.</i>

Commits:
- [Alterar bullsquid para ter um vômito cabuloso](https://github.com/Xalalau/hu3life-updated/commit/5d09960fd0798216aeb31061462528620355c8f4)

Modificações:
- Pancada lança os jogadores bem longe;
- Vômito ficou rápido, grande e mais nojento.

Arquivos:
- [game/server/entities/NPCs/CBullsquid.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBullsquid.cpp);
- [game/server/entities/NPCs/CSquidSpit.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CSquidSpit.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>monster_butano</summary><p>
<br/><i>Depois de te perseguir nas redes sociais, o homem do gás agora vai te perseguir no Hu3-Life.</i>

Commits:
- [Adicionar monster_butano](https://github.com/Xalalau/hu3life-updated/commit/b757aab2002739563f40c387e6ccb743a14dbc67)

Modificações:
- Possui 2 modelos de botijão de gás, escolhidos aleatoriamente.
- Possui vários sons de OLHA O GÁS! etc.;
- Pega um player qualquer e spawna aleatoriamente em um info_target que esteja entre 100 e 450 unidades desse;
- Já nasce olhando para o jogador sorteado;
- Corre atrás do jogador selecionado para tentar se explodir nele;
- Pode ser morto com tiros;
- Explode sozinho se demorar mais de 15 segundos correndo pelo mapa.

Arquivos:
- dlls/butano.cpp
- dlls/butano.h
- dlls/explode.h
- dlls/whores.h
- dlls/zombie.cpp
- dlls/zombie.h
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>monster_generic_god</summary><p>
<br/><i>Essa função é um atalho nosso antigo e fácil para criarmos seres imorríveis, imatáveis, indestruíveis.</i>

Commits:
- [Adicionado monster_generic_god](https://github.com/Xalalau/hu3life-updated/commit/387befbe1fbcb78b8bd8922561f0015371dea4b0)

Modificações:
- Cria um monstro com sangue tão estupidamente alto que ele pode ser considerado imortal.

Arquivos:
- dlls/genericmonster.cpp
</p></details>

<!-- ################# -->
<details>
<summary>monster_houndeye</summary><p>
<br/><i>Bicho Banana Hu3 - Animal da fauna acreana.</i>

Modificações:
- Solta anéis verdes ao invés de azuis. BR.

Arquivos:
- [game/server/entities/NPCs/CHoundeye.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CHoundeye.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>monster_peacock</summary><p>
<br/><i>Pavões do Acre com sede de sangue. Eles voam.</i>

Commits:
- [Adicionar monster_peacock](https://github.com/Xalalau/hu3life-updated/commit/a6dbaa3746bbc6bd343ca66c87b92625bc891972)

Modificações:
- Extremamente hostis, atacam qualquer ser vivo;
- Normalmente erram o golpe, voando por cima das pessoas;
- Dão o mesmo dano de um headcrab;
- São cheios de sons, para todas as situações.

Arquivos:
- dlls/peacock.cpp
- dlls/peacock.h
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>monster_peitos_gloriosos</summary><p>
<br/><i>Uma moça de peitos muito especiais e digitalmente animados.</i>

Commits:
- [Adicionado monster_peitos_gloriosos](https://github.com/Xalalau/hu3life-updated/commit/dea220c4e1c46b31c71473c6b8b22588881dae66)

Modificações:
- É um clone do cientista porém modificado para carregar o modelo da peitos_gloriosos e gemer bastante.

Arquivos:
- dlls/whores.cpp
- dlls/whores.h
</p></details>

<!-- ################# -->
<details>
<summary>monster_pedestre_*</summary><p>
<br/><i>monster_pedestre_1 ao 3 - Nossos cidadãos do morro.</i>

Commits:
- [Adicionar pedestres](https://github.com/Xalalau/hu3life-updated/commit/31126f1a0f5ade8f4a395ef4e0a417cd6dc5c8cf)

Modificações:
- São clones do cientista porém modificados para carregarem modelos de pedestres e falarem merdas diferentes.

Arquivos:
- dlls/pedestrians.cpp
- dlls/pedestrians.h
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>monster_planta</summary><p>
<br/><i>Planta Carnívora da Receita Federal.</i>

Commits:
- [Adicionar monster_planta](https://github.com/Xalalau/hu3life-updated/commit/fa816f6122bf4456a7fff0b9baa2c8187df20df5)

Modificações:
- É um clone do zombie com modelo trocado para a dita planta.

Arquivos:
- dlls/plant.cpp
- dlls/plant.h
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>monster_puta_*</summary><p>
<br/><i>Do monster_puta_1 ao monster_puta_4, putas.</i>

Commits:
- [Adicionar putas](https://github.com/Xalalau/hu3life-updated/commit/426a341aef1ffdd1fc8e8ab20b44b98ba16e9916)
- [Fazer ajustes para build no Windows](https://github.com/Xalalau/hu3life-updated/commit/5b33b19809bc588e0ffa6aace2e4a66c4b72e155)

Modificações:
- São clones do cientista porém modificados para carregar o modelos de putas e gemerem bastante.

Arquivos:
- dlls/scientist.cpp
- dlls/scientist.h
- dlls/whores.cpp
- dlls/whores.h
- linux/Makefile.hldll
- projects/vs2019/hldll.vcxproj
- projects/vs2019/hldll.vcxproj.filters
</p></details>

<!-- ################# -->
<details>
<summary>monster_scientist_falsificado</summary><p>
<br/><i>Às vezes o cientista normal crasha o jogo, então "resolvemos" o problema usando essa falsificação no lugar.</i>

Modificações:
- Carrega um modelo de cientista menos exigente para a engine.

Arquivos:
- [game/server/entities/NPCs/CScientistParaguai.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CScientistParaguai.cpp);
- [game/server/entities/NPCs/CScientistParaguai.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CScientistParaguai.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_scientist_giant</summary><p>
<br/><i>Uma versão gigantesca do nosso cientista normal.</i>

Modificações:
- Carrega um modelo de cientista aumentado em 10x.

Arquivos:
- [game/server/entities/NPCs/CScientistGiant.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CScientistGiant.cpp);
- [game/server/entities/NPCs/CScientistGiant.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CScientistGiant.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_snark</summary><p>
<br/><i>Barriguinha Mole - O melhor leite para o consumo é o pasteurizado.</i>

Commits:
- [Removido limite de tempo de vida do Barriguinha Mole](https://github.com/Xalalau/hu3life-updated/commit/d44feb608bf4b19e9731281583cfcd249dc7b06a)

Modificações:
- Não morre mais por tempo.

Arquivos:
- dlls/squeakgrenade.cpp
</p></details>

<!-- ################# -->
<details>
<summary>monster_tripmine</summary><p>
<br/><i>É um modelo world que criamos para a arma Mina Pênis de Parede.</i>

Modificações:
- A descrição diz tudo.

Arquivos:
- [game/server/entities/weapons/CTripmineGrenade.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CTripmineGrenade.cpp).
</p></details>

<br/>
<br/>