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

<!-- ################# -->
<details>
<summary>NPCs agora podem ficar imortais com a flag "Godmode"</summary><p>
<br/><i>Alguns NPCs não devem morrer.</i>

[Commit](https://github.com/Xalalau/hu3life-updated/commit/a3750b9a2515f0b54f2fd5177ae81ad5cf10c64c)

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

[Commit](https://github.com/Xalalau/hu3life-updated/commit/3a53d56272699a015a68a9ebc7387ce6cdd57c0d)

Modificações:
- bool CBasePlayer::HasAnyAmmo();

Retorno:
- true = possui alguma munição;
- false = não possui munição.

Arquivos:
- cl_dll/ammo.cpp
- cl_dll/ammohistory.h

<!-- ################# -->
<details>
<summary>Selecionar jogadores aleatoriamente</summary><p>
<br/><i>Uma forma segura e global de pegar jogadores aleatoriamente.</i>

[Commit](https://github.com/Xalalau/hu3life-updated/commit/14b73d3f81bc32b4810eb59b64b2b31c34d351d8)

Modificações:
int UTIL_GetRandomPLayerID();

Arquivos:
- dlls/multiplay_gamerules.cpp
</p></details>

<!-- ################# -->
<details>
<summary>Imprimir mensagens com códigos menos bizarros</summary><p>
<br/><i>Facilita a impressão de mensagens client-side no console, chat ou meio da tela.</i>

[Commit](https://github.com/Xalalau/hu3life-updated/commit/5d906971c594a1400b914263f2f06350c3c5ed9a)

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

- [Jogo alterado de Half-Life para Hu3-Life no server browser](https://github.com/Xalalau/H3LEnhanced/commit/d8f62bc2ab178dfedf2662011fe50280e0609ef5)

<!-- ################# -->
<details>
<summary>Comando para remover armas e itens dos jogadores</summary><p>
<br/><i>Em alguns momentos nós não podemos deixar o jogador ser mortalmente perigoso.</i>

Modificações:
- Remove todas as armas e itens do todos os jogadores.

Como usar:
- ```mp_hu3_strip 1``` = remove todas as armas e itens de todos os jogadores e automaticamente volta a valer 0.

Arquivos:
- [game/server/Server.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/Server.cpp);
- [game/server/entities/player/CBasePlayer.frame.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/player/CBasePlayer.frame.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>Modo de terceira pessoa</summary><p>
<br/><i>Não estamos nem aí que o HL não foi projetado para a terceira pessoa!</i>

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
- [game/client/ui/hud/CHudAmmo.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudAmmo.cpp);
- [game/server/entities/CHu3XSpot.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CHu3XSpot.h);
- [game/server/entities/CHu3XSpot.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CHu3XSpot.cpp);
- [game/client/input/input.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/input/input.cpp);
- [game/client/renderer/in_camera.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/renderer/in_camera.cpp);
- [game/client/renderer/camera.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/renderer/camera.h);
- [game/client/ui/hud/CHudAmmo.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudAmmo.cpp);
- [game/client/ui/hud/CHudAmmo.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudAmmo.h);
- [game/server/CServerGameInterface.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/CServerGameInterface.cpp);
- [game/shared/entities/player/CBasePlayer.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/player/CBasePlayer.h);
- [game/shared/entities/player/CBasePlayer.server.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/player/CBasePlayer.server.cpp);
- [game/shared/entities/weapons/CBasePlayerWeapon.shared.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CBasePlayerWeapon.shared.cpp);
- [game/shared/entities/weapons/CBarnacleGrapple.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CBarnacleGrapple.cpp);
- [game/shared/entities/weapons/CBarnacleGrapple.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CBarnacleGrapple.h);
- [game/shared/entities/weapons/CCrossbow.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CCrossbow.cpp);
- [game/shared/entities/weapons/CCrossbow.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CCrossbow.h);
- [game/shared/entities/weapons/CDisplacer.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CDisplacer.cpp);
- [game/shared/entities/weapons/CDisplacer.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CDisplacer.h);
- [game/shared/entities/weapons/CEgon.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CEgon.cpp);
- [game/shared/entities/weapons/CEgon.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CEgon.h);
- [game/shared/entities/weapons/CGauss.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CGauss.cpp);
- [game/shared/entities/weapons/CGauss.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CGauss.h);
- [game/shared/entities/weapons/CGlock.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CGlock.cpp);
- [game/shared/entities/weapons/CGlock.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CGlock.h);
- [game/shared/entities/weapons/CHornetGun.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CHornetGun.cpp);
- [game/shared/entities/weapons/CHornetGun.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CHornetGun.h);
- [game/shared/entities/weapons/CM249.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CM249.cpp);
- [game/shared/entities/weapons/CM249.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CM249.h);
- [game/shared/entities/weapons/CMP5.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CMP5.cpp);
- [game/shared/entities/weapons/CMP5.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CMP5.h);
- [game/shared/entities/weapons/CPython.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CPython.cpp);
- [game/shared/entities/weapons/CPython.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CPython.h);
- [game/shared/entities/weapons/CShockRifle.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CShockRifle.cpp);
- [game/shared/entities/weapons/CShockRifle.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CShockRifle.h);
- [game/shared/entities/weapons/CShotgun.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CShotgun.cpp);
- [game/shared/entities/weapons/CShotgun.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CShotgun.h);
- [game/shared/entities/weapons/CSniperRifle.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CSniperRifle.cpp);
- [game/shared/entities/weapons/CSniperRifle.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CSniperRifle.h);
- [game/shared/entities/weapons/CSporeLauncher.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CSporeLauncher.cpp);
- [game/shared/entities/weapons/CSporeLauncher.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CSporeLauncher.h).
</p></details>

<!-- ################# -->
<details>
<summary>Modo Cooperativo</summary><p>
<br/><i>Jogar sozinho não é bom o suficiente e depender do Sven Coop é impossível graças a nossa escolha de usar o HLEnhanced, então fomos em frente e programamos o nosso próprio modo cooperativo.</i>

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

Arquivos (explicados, devido a complexidade desse sistema):
- [game/server/gamerules/CHalfLifeCoop.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/CHalfLifeCoop.cpp):
   - Aqui fica o modo cooperativo em si.
- [game/server/entities/triggers/CChangeLevel.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CChangeLevel.cpp):
   - É conectada com a função ChangeLevelCoop().
- [game/server/gamerules/CGameRules.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/CGameRules.h); e
- [game/server/gamerules/CGameRules.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/CGameRules.cpp):
   - Uso vazio e generalizado do changelevel do modo coop.
- [game/server/gamerules/CHu3LifeCoop.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/CHu3LifeCoop.h); e
- [game/server/gamerules/CHu3LifeCoop.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/CHu3LifeCoop.cpp):
   - Guarda as variáveis do modo coop que precisam ser acessadas e modificadas em diversos arquivos.
- [game/server/gamerules/GameRules.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/GameRules.h); e
- [game/server/gamerules/GameRules.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/GameRules.cpp):
   - A seleção original do modo coop foi modificada para suportar nossos códigos.
- [game/server/entities/NPCs/CRoach.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CRoach.cpp):
   - Uma chamada de GetLightLevel() estava crashando o modo coop e por isso foi bloqueada.
- [game/server/entities/CWorld.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CWorld.cpp):
   - Precache do sprite do changelevel.
- [game/server/CGlobalState.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/CGlobalState.cpp):
   - Desativei o keyvalue "globalname".
- [game/server/gamerules/CHalfLifeRules.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/gamerules/CHalfLifeRules.cpp):
   - Adicionado comando remove_in_sp.
- [game/server/entities/plats/CFuncTrackTrain.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/plats/CFuncTrackTrain.cpp):
   - Adicionado delay no início dos func_tracktrain ("iguala" o tempo com o singleplayer).
- [game/server/entities/NPCs/CBaseMonster.combat.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBaseMonster.combat.cpp):
   - Quantidade de tripas largadas reduzidas nos NPCs para aliviar possíveis lags.
- [game/server/entities/triggers/CFrictionModifier.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CFrictionModifier.cpp):
   - Entidade desativada no modo cooperativo devido a bugs. Não nos interessa consertar isso.
- [game/shared/entities/weapons/CKnife.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CKnife.cpp); e
- [game/shared/entities/weapons/CKnife.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CKnife.h)
   - No cooperativo a latinha não salva o sprite selecionado após um changelevel.
- [game/shared/entities/player/CBasePlayer.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/player/CBasePlayer.h);
   - Mudança na declaração de GiveNamedItem;
- [game/server/entities/player/CBasePlayer.weapons.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/player/CBasePlayer.weapons.cpp);
   - Mudança na declaração de GiveNamedItem;
   - Gambiarra no processamento de munição.
- [game/server/Server.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/Server.cpp);
   - Declaração dos comandos de console.
- [game/server/entities/triggers/CBaseTrigger.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CBaseTrigger.cpp); e
- [game/server/entities/triggers/CBaseTrigger.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CBaseTrigger.h):
   - Tratamento especial a teletransportes que precisam carregar todos os jogadores de uma vez. Esses arquivos processam o comando "teleport_all_in_coop".
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Física

<!-- ################# -->
<details>
<summary>Efeitos de danos e gore</summary><p>
<br/><i>As tripas voam enlouquecidamente pelo mapa cagando tudo de sangue..</i>

Modificações:
- A quantidade de tripas liberadas foi aumentada;
- A quantidade de decalques de sangue posicionados foi aumentado;
- Quando as tripas são soltas elas aceleram em vez de desacelerar;
- Quando as tripas atingem a velocidade máxima, elas começam a sumir aos poucos;
- Os NPCs são arremessados para trás com um ângulo de 0 até 45º, do chão para cima, e força entre 0 e 800 unidades;
- Todos os inimigos ao levarem dano soltam filetes de sangue amarelo.

Arquivos:
- [game/server/Weapons.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/Weapons.cpp);
- [game/server/entities/NPCs/CBaseMonster.combat.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBaseMonster.combat.cpp);
- [game/server/Server.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/Server.cpp);
- [game/server/entities/CBaseEntity.combat.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CBaseEntity.combat.cpp);
- [game/server/entities/NPCs/CBaseMonster.combat.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBaseMonster.combat.cpp);
- [game/server/entities/effects/CGib.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/effects/CGib.cpp).

Comandos:

- ```hu3_gore VALOR"``` = Troque VALOR por 0 ou 1 para desativar ou ativar o gore exagerado do Hu3-Life.
</p></details>

<!-- ################# -->
<details>
<summary>Wall jumping</summary><p>
<br/><i>Pegamos isso [daqui](http://articles.thewavelength.net/226/) e portamos para o nosso mod.</i>

Modificações:
- Ao pular contra paredes e começar a escorregar por elas, o player pode, antes de tocar no chão, apertar os botões movimentação para direções diferentes e tornar a pular como se estive se impulsionando nela. Isso é muito interessante pois possibilita escalar becos e locais bizarros nos mapas.

Arquivos:
- [pm_shared/pm_shared.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/pm_shared/pm_shared.cpp).
</p></details>

<!-- ############################################################ -->
<!-- ############################################################ -->
## Interface

<!-- ################# -->
<details>
<summary>Chat dos jogadores</summary><p>
<br/><i>O local certo para praticar spam!</i>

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
- [game/client/ui/vgui/vgui_SpectatorPanel.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/vgui/vgui_SpectatorPanel.cpp);
- [game/server/client.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/client.cpp);
- [game/client/ui/hud/CHudSayText.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudSayText.h);
- [game/client/ui/hud/CHudSayText.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudSayText.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>HUD do Hu3 Suit</summary><p>
<br/><i>O visor do Hu3 Suit jamais poderia ser igual ao do hev-suit!</i>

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
- [common/Color.h](https://github.com/Xalalau/H3LEnhanced/blob/master/common/Color.h);
- [game/client/ui/hud/CHudAmmo.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudAmmo.cpp);
- [game/client/ui/hud/CHudBattery.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudBattery.cpp);
- [game/client/ui/hud/CHudFlashlight.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudFlashlight.cpp);
- [game/client/ui/hud/CHudHealth.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudHealth.cpp);
- [game/client/ui/hud/ammohistory.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/ammohistory.cpp);
- [game/client/ui/hud/ammohistory.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/ammohistory.h).
</p></details>

<!-- ################# -->
<details>
<summary><s>Traduções para Português brasileiro</s></summary><p>
<br/><i>Infelizmente muitas frases importantes estão escritas em Inglês no meio do código fonte...</i>

Modificações:
- **Esse item é um rascunho**! A ideia é expor os textos em arquivos de fácil acesso, tirar do hardcoded!

Arquivos:
- [game/server/CServerGameInterface.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/CServerGameInterface.cpp). (desfeito)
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

Modificações:
- Suporte a mira em terceira pessoa;
- Projéteis saem com velocidades aleatórias, que vão de quase parando a instantânea.

Arquivos:
- [game/shared/entities/weapons/CCrossbow.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CCrossbow.cpp)
</p></details>

<!-- ################# -->
<details>
<summary>weapon_crowbar</summary><p>
<br/><i>Dê bananadas nos seus inimigos até que eles morram!</i>

Modificações:
- Foi adicionado o tiro secundário, que é a capacidade do jogador varejar a banana em alguém.

Arquivos:
- [game/shared/entities/weapons/CCrowbar.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CCrowbar.cpp);
- [game/shared/entities/weapons/CCrowbar.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CCrowbar.h)
- [game/server/entities/weapons/CFlyingCrowbar.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CFlyingCrowbar.cpp);
- [game/server/entities/weapons/CFlyingCrowbar.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CFlyingCrowbar.h);
- [game/server/entities/weapons/CWeaponBox.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CWeaponBox.cpp).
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
<br/><i>A "Cornus", antiga "Touros" - uma arma extremamente interessante! Ela funciona muito bem (como a gente quer...)!</i>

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
- [game/server/entities/weapons/CFlyingTourosSecondary.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CFlyingTourosSecondary.cpp);
- [game/server/entities/weapons/CFlyingTourosSecondary.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CFlyingTourosSecondary.h);
- [game/server/entities/weapons/CWeaponBox.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CWeaponBox.cpp);
- [game/server/entities/weapons/CFlyingTouros.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CFlyingTouros.cpp);
- [game/server/entities/weapons/CFlyingTouros.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CFlyingTouros.h);
- [game/shared/entities/weapons/CDesertEagle.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CDesertEagle.cpp);
- [game/shared/entities/weapons/CDesertEagle.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CDesertEagle.h).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_gauss</summary><p>
<br/><i>Cajado Maçom Supremo - Uma relíquia mágica da maçonaria, com grande poder de destruição.</i>

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- O tiro primário continua sendo o laser amarelo, mas agora ele causa explosões nos alvos. Também foi aumentada a máxima quantidade de ricocheteios e o ângulo mínimo para que isso aconteça - caso o jogador acerte o mapa;
- O tiro secundário foi modificado de forma que o jogador, ao segurar o botão direito do mouse, carrega a arma até que ela atire. A composição disso consta de 3 estágios de emissões diferentes de anéis de força (cada um com sua cor, área e dano a NPCs), que terminam em um tiro de laser vermelho com dano altíssimo (o qual fere e vareja para trás o próprio jogador, pisca a tela na cor vermelha e solta um infame som de "BRASIL IL IL IL!").

Arquivos:
- [game/shared/entities/weapons/CGauss.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CGauss.cpp);
- [game/shared/entities/weapons/CGauss.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CGauss.h).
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

Modificações:
- Suporte a mira de terceira pessoa do Hu3-Life;
- Tempos de ações ajustados para as novas animações;
- Ataque primário posiciona decalques no mapa. São bolinhas que em sequência formam linhas, aproximadamente;
- Ataque primário também causa dano nos inimigos;
- Ataque secundário alterna entre vários decalques para variar as cores e fazer fundos;
- Adicionados novos sons;
- 3% de chance de executar o som "Eu pichava sim e curtia muito..." durante ataque primário ou secundário.

Arquivos:
- [game/client/ui/hud/CHudAmmo.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudAmmo.cpp);
- [game/client/ui/hud/CHudAmmo.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/client/ui/hud/CHudAmmo.h);
- [game/server/Decals.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/Decals.cpp);
- [game/shared/entities/weapons/CKnife.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CKnife.cpp);
- [game/shared/entities/weapons/CKnife.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CKnife.h);
- [game/server/UserMessages.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/UserMessages.cpp);
- [game/server/UserMessages.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/UserMessages.h).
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

modificações:
- Suporte a mira em terceira pessoa;
- Precisão melhorara em 2x no multiplayer e 3x no singleplayer.

Arquivos:
- [game/shared/entities/weapons/CMP5.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CMP5.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_pipewrench</summary><p>
<br/><i>Vassouras nos lembram Feminismo e Exército Brasileiro.</i>

Modificações:
- Tempos de ações ajustados para as novas animações;
- Ataque primário desfere golpes de vassoura;
- 10% de chance de reproduzir o som "Varre varre vassourinha!!";
- Ataque secundário joga o oponente bem longe. Caso o jogador segure o botão do mouse, o ataque se mantém preparado.

Arquivos:
- [game/shared/entities/weapons/CPipewrench.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CPipewrench.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>weapon_satchel</summary><p>
<br/><i>Churrasqueira Controle Remoto.</i>

Modificações:
- Adicionado o som "Aperta o número 1, liga".

Arquivos:
- [game/shared/entities/weapons/CSatchel.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CSatchel.cpp).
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

Modificações:
- Jato de porra ao invés de laser; (kkkkkkkk)
- Mancha de porra na parede;
- Utilização de modelo um extra para bom suporte ao modo world.

Arquivos:
- [game/server/entities/weapons/CTripmineGrenade.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CTripmineGrenade.cpp);
- [game/shared/entities/weapons/CTripmine.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/shared/entities/weapons/CTripmine.cpp).
</p></details>

<!-- ############################################################ -->
### Gerais

<!-- ################# -->
<details>
<summary>beam</summary><p>
<br/><i>Os lasers do HL no geral.</i>

Modificações:
- Foram engrossados em 50 unidades. Não tem miserinha com laser nesse mod não!

Arquivos:
- [game/server/entities/effects/CBeam.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/effects/CBeam.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>foodshooter</summary><p>
<br/><i>Espalha comidas brasileiras pelo ambiente.</i>

Modificações:
- É apenas uma cópia do gibshooter mas que utiliza os nossos modelos de comida.

Arquivos:
- [game/server/entities/effects/CFoodShooter.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/effects/CFoodShooter.cpp);
- [game/server/entities/effects/CFoodShooter.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/effects/CFoodShooter.h).
</p></details>

<!-- ################# -->
<details>
<summary>func_healthcharger</summary><p>
<br/><i>Unidade de Parede do SUS - O governo não cuida de você só na vida real, ele cuida de você no Hu3-Life também!</i>

Modificações:
- Causa entre 7 pontos de cura ou dano no jogador a cada pulso até que não tenha mais carga no aparelho, mas sem nunca deixar a vida ficar abaixo de 1.

Arquivos:
- [game/server/entities/items/CWallHealth.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/items/CWallHealth.cpp).
</p></details>

<!-- ################# -->
<details>
<summary>func_parent</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Ao se mover, essa entidade arrasta consigo até 16 outras entidades. Ex: parede de espinhos mortal, que é composta por várias partes.

Arquivos:
- [game/server/entities/CFuncParent.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CFuncParent.cpp);
- [game/server/entities/CFuncParent.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CFuncParent.h).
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

Mudanças:
- Agora as latinhas recuperam 50 de vida - é pura saúde!

Arquivos:
- [game/server/entities/effects/CItemSoda.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/effects/CItemSoda.cpp).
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

Mudanças:
- Executa comandos de console de acordo com um target escolhido e depois se destrói. É ativada por outra entidade (via target).

Argumentos:
- command: comando a ser executado
- hu3target: escolher uma das seguintes opções, que faz o comando rodar [...]:
   - "clients" = em cada jogador;
   - "server" = no servidor;
   - "random client" = em um jogador qualquer.

Arquivos:
- [game/server/entities/CPointCMD.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CPointCMD.cpp);
- [game/server/entities/CPointCMD.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CPointCMD.h).
</p></details>

<!-- ################# -->
<details>
<summary>point_counter</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Incrementa um número inteiro até que ele atinja certo valor e então ativa outra entidade selecionada;
- A contagem é exibida no HUD.

Arquivos:
- [game/server/entities/CPointCounter.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CPointCounter.cpp);
- [game/server/entities/CPointCounter.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CPointCounter.h).
</p></details>

<!-- ################# -->
<details>
<summary>point_timer</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Ativa entidades após certo tempo;
- A contagem é exibida no HUD.

Arquivos:
- [game/server/entities/CPointTimer.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CPointTimer.cpp);
- [game/server/entities/CPointTimer.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/CPointTimer.h).
</p></details>

<!-- ################# -->
<details>
<summary>trigger_cmd</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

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
- [game/server/entities/triggers/CTriggerCMD.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CTriggerCMD.cpp);
- [game/server/entities/triggers/CTriggerCMD.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CTriggerCMD.h).
</p></details>

<!-- ################# -->
<details>
<summary>trigger_weapon_condition</summary><p>
<br/><i>Uma classe criada pelo nosso time.</i>

Modificações:
- Ao ser tocada ou ativada por target, ela reage às condições de armamento presente:
   - Se qualquer dos jogadores tiver uma arma com munição, ativamos uma primeira entidade apontada;
   - Se no máximo os jogadores tiverem armas mas sem munição, ativamos uma segunda entidade apontada;
   - Se ninguém tiver armas, ativamos uma terceira entidade apontada.

Arquivos:
- [game/server/entities/triggers/CTriggerWeaponCondition.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CTriggerWeaponCondition.cpp);
- [game/server/entities/triggers/CTriggerWeaponCondition.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/triggers/CTriggerWeaponCondition.h).
</p></details>

<!-- ############################################################ -->
### Monstros

<!-- ################# -->
<details>
<summary>bope_aereo</summary><p>
<br/><i>O helicóptero do Bope.</i>

Modificações:
- Copiamos outra entidade de avião e mudamos o modelo. Por enquanto esse helicóptero ainda tem o status de rascunho.

Arquivos:
- [game/server/entities/NPCs/CAirBope.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CAirBope.cpp);
- [game/server/entities/NPCs/CAirBope.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CAirBope.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_barnacle</summary><p>
<br/><i>Samambaia Carnívora do Acre - Muito conhecida por ingerir carne humana.</i>

Modificações:
- Velocidade de puxada aumentada;
- Sangue alterado de 25 para 1;
- Ignora jogadores com godmod.

Arquivos:
- [game/server/entities/NPCs/CBarnacle.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBarnacle.cpp);
- [game/server/entities/NPCs/CBarnacle.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBarnacle.h).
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

Modificações:
- Possui 2 modelos de botijão de gás, escolhidos aleatoriamente.
- Possui vários sons de OLHA O GÁS! etc.;
- Pega um player qualquer e spawna aleatoriamente em um info_target que esteja entre 100 e 450 unidades desse;
- Já nasce olhando para o jogador sorteado;
- Corre atrás do jogador selecionado para tentar se explodir nele;
- Pode ser morto com tiros;
- Explode sozinho se demorar mais de 15 segundos correndo pelo mapa.

Arquivos:
- [game/server/entities/NPCs/CMonsterMaker.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CMonsterMaker.cpp);
- [game/server/entities/NPCs/CButano.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CButano.cpp);
- [game/server/entities/NPCs/CButano.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CButano.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_generic_god</summary><p>
<br/><i>Essa função é um atalho nosso antigo e fácil para criarmos seres imorríveis, imatáveis, indestruíveis.</i>

Modificações:
- Cria um monstro com sangue tão estupidamente alto que ele pode ser considerado imortal.

Arquivos:
- [game/server/entities/NPCs/CGenericMonsterGod.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CGenericMonsterGod.cpp).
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

Modificações:
- Extremamente hostis, atacam qualquer ser vivo;
- Normalmente erram o golpe, voando por cima das pessoas;
- Dão o mesmo dano de um headcrab;
- São cheios de sons, para todas as situações.

Arquivos:
- [game/server/entities/NPCs/CPeacock.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPeacock.cpp);
- [game/server/entities/NPCs/CPeacock.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPeacock.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_peitos_gloriosos</summary><p>
<br/><i>Uma moça de peitos muito especiais e digitalmente animados.</i>

Modificações:
- É um clone do cientista porém modificado para carregar o modelo da peitos_gloriosos e gemer bastante.

Arquivos:
- [game/server/entities/NPCs/CGloriousBreasts.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CGloriousBreasts.cpp);
- [game/server/entities/NPCs/CGloriousBreasts.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CGloriousBreasts.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_pedestre_*</summary><p>
<br/><i>monster_pedestre_1 ao 3 - Nossos cidadãos do morro.</i>

Modificações:
- São clones do cientista porém modificados para carregarem modelos de pedestres e falarem merdas diferentes.

Arquivos:
- [game/server/entities/NPCs/CPedestrian1.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPedestrian1.cpp);
- [game/server/entities/NPCs/CPedestrian1.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPedestrian1.h);
- [game/server/entities/NPCs/CPedestrian2.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPedestrian2.cpp);
- [game/server/entities/NPCs/CPedestrian2.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPedestrian2.h);
- [game/server/entities/NPCs/CPedestrian3.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPedestrian3.cpp);
- [game/server/entities/NPCs/CPedestrian3.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPedestrian3.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_planta</summary><p>
<br/><i>Planta Carnívora da Receita Federal.</i>

Modificações:
- É um clone do zombie com modelo trocado para a dita planta.

Arquivos:
- [game/server/entities/NPCs/CPlant.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPlant.cpp);
- [game/server/entities/NPCs/CPlant.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CPlant.h).
</p></details>

<!-- ################# -->
<details>
<summary>monster_puta_*</summary><p>
<br/><i>Do monster_puta_1 ao monster_puta_4, putas.</i>

Modificações:
- São clones do cientista porém modificados para carregar o modelos de putas e gemerem bastante.

Arquivos:
- [game/server/entities/NPCs/CBitch1.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch1.cpp);
- [game/server/entities/NPCs/CBitch1.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch1.h);
- [game/server/entities/NPCs/CBitch2.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch2.cpp);
- [game/server/entities/NPCs/CBitch2.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch2.h);
- [game/server/entities/NPCs/CBitch3.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch3.cpp);
- [game/server/entities/NPCs/CBitch3.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch3.h);
- [game/server/entities/NPCs/CBitch4.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch4.cpp);
- [game/server/entities/NPCs/CBitch4.h](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/NPCs/CBitch4.h).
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

Modificações:
- Não morre mais por tempo.

Arquivos:
- [game/server/entities/weapons/CSqueakGrenade.cpp](https://github.com/Xalalau/H3LEnhanced/blob/master/game/server/entities/weapons/CSqueakGrenade.cpp).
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