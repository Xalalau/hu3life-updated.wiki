# Instruções originais

Para mais detalhes, veja as instruções no repositório upstream:
[https://github.com/twhl-community/halflife-updated/blob/master/BUILDING.md](https://github.com/twhl-community/halflife-updated/blob/master/BUILDING.md)

Contudo, recomendamos fortemente que você siga as nossas explicações, pois elas são adaptadas ao nosso uso e constamente atualizadas.

# Pré-requisitos

- [Half-Life 1](http://store.steampowered.com/app/70/) comprado e instalado no Steam, preferencialmente na unidade C;
- [Hu3-Life_GitHub](https://github.com/Xalalau/hu3life-updated/wiki/Downloads-~--Testes) extraído e posicionado dentro do HL1;
- [CMake](https://cmake.org/) 3.1.6 ou superior (A versão 3.22 rodou extremamente bem);
- [hu3life-updated](https://github.com/Xalalau/hu3life-updated) baixado e extraído.

# Considerações

1. Utilizamos subpastas "...\hu3life-updated\projects_*" no repositório para armazenar os projetos; o Git está configurado para ignorá-las.

1. Usar versões diferentes do HL ou da GoldSource (como WON, Xash3D, NGHL, "pre-SteamPipe 2013 update" ou LAN/"Non-Steam") provavelmente resultará em crashs e bugs. Se você deseja compilar nosso código para uma dessas bases, tirando a pirata, terá que esperar ou se virar. Veja mais detalhes [aqui](https://github.com/SamVanheer/HLEnhanced/wiki/Compiling);

----

# Instruções

## 1. Baixe e instale a IDE

<details>
<summary>Você vai precisar do <a href="https://www.visualstudio.com/downloads/">Visual Studio 2022 Community Edition</a> com o suporte a aplicações em desktop rodando em C++ habilitado. Se quiser, pode usar também as versões 2015 ou 2017 (não chegamos a compilar com sucesso no 2019).</summary>
<a href="https://user-images.githubusercontent.com/5098527/142715849-3ac236ba-ae4b-4fab-bc85-2286c639b2d9.png"><img src="https://user-images.githubusercontent.com/5098527/142715849-3ac236ba-ae4b-4fab-bc85-2286c639b2d9.png"/></a>
</details>

## 2. Configurando o projeto com CMake

Siga o passo a passo clicando nas setas ``(▶)`` para ver screenshots:

<details>
<summary>1. Digite o diretório do repositório, indique a pasta do projeto e aperte "Configure";</summary>
<a href="https://user-images.githubusercontent.com/5098527/142715500-be085267-fa42-47b8-b3e7-18bfecd6b1a7.png"><img src="https://user-images.githubusercontent.com/5098527/142715500-be085267-fa42-47b8-b3e7-18bfecd6b1a7.png"/></a>
</details>

<details>
<summary>2. Vamos escolher "Visual Studio 17 2022" (ou "15 2017", "14 2015") para o gerador do projeto, "win32" como plataforma opcional (só no VS2022) e marcar "Use default native compilers" no primeiro radio button. Aperte "Finish", irá aparecer uma janela de erro;</summary>
<a href="https://user-images.githubusercontent.com/5098527/142714883-acd0715d-b1d3-4f3f-854d-9d6e556cb32e.png"><img src="https://user-images.githubusercontent.com/5098527/142714883-acd0715d-b1d3-4f3f-854d-9d6e556cb32e.png"/></a>

<a href="https://user-images.githubusercontent.com/5098527/142713330-5d7996bc-9aa4-4f2e-95ab-d7461eba8195.png"><img src="https://user-images.githubusercontent.com/5098527/142713330-5d7996bc-9aa4-4f2e-95ab-d7461eba8195.png"/></a>
</details>

<details>
<summary>3. Coloque a pasta common do seu Steam no campo "STEAM_COMMON" e aperte "Configure". Vão aparecer mais opções para configurar;</summary>
<a href="https://user-images.githubusercontent.com/5098527/142713459-e53df1f8-a890-43f4-8e4e-b34de26e4f41.png"><img src="https://user-images.githubusercontent.com/5098527/142713459-e53df1f8-a890-43f4-8e4e-b34de26e4f41.png"/></a>

<a href="https://user-images.githubusercontent.com/5098527/142713496-e4284277-f19b-4745-b570-0680faeafee0.png"><img src="https://user-images.githubusercontent.com/5098527/142713496-e4284277-f19b-4745-b570-0680faeafee0.png"/></a>
</details>

<details>
<summary>4. Marque "USE_OPFOR" e aperte "Generate". Pronto!<br/>
</summary>
<a href="https://user-images.githubusercontent.com/5098527/142713603-e4bfff95-18a5-419c-832a-385a3af978f0.png"><img src="https://user-images.githubusercontent.com/5098527/142713603-e4bfff95-18a5-419c-832a-385a3af978f0.png"/></a>
</details>

## 3. Compilando

<details>
<summary>1. Para abrir o projeto, acesse a pasta dele e clique no arquivo hu3life-updated.sln;</summary>
<a href="https://user-images.githubusercontent.com/5098527/142713916-73be83c1-f314-44b3-a0f1-584f8a4b5c39.png"><img src="https://user-images.githubusercontent.com/5098527/142713916-73be83c1-f314-44b3-a0f1-584f8a4b5c39.png"/></a>
</details>

<details>
<summary>2. Selecione a configuração de "Debug", a princípio, e a plataforma o "Win32";</summary>
<a href="https://user-images.githubusercontent.com/5098527/142713942-b6d7177b-7603-4d4b-9567-292e5226f880.png"><img src="https://user-images.githubusercontent.com/5098527/142713942-b6d7177b-7603-4d4b-9567-292e5226f880.png"/></a>
</details>

<details>
<summary>3. Desligue erros vindo de warnings nos projetos client e hl, nós não precisamos disso no Hu3-Life! (No (/WX-))</summary>
<a href="https://github.com/user-attachments/assets/94bd190a-a4ea-4c34-aa11-a844f237f4dd"><img width="798" height="542" alt="image" src="https://github.com/user-attachments/assets/94bd190a-a4ea-4c34-aa11-a844f237f4dd" /></a>
</details>

<details>
<summary>4. Compile.</summary>
<a href="https://user-images.githubusercontent.com/5098527/142714043-d8a1ee13-65c6-4bc6-a087-0309d19b62ef.png"><img src="https://user-images.githubusercontent.com/5098527/142714043-d8a1ee13-65c6-4bc6-a087-0309d19b62ef.png"/></a>
</details>

## 4. Depurando

<details>
<summary>1. Certifique-se de que a solução está configurada como "Debug";</summary>
<a href="https://user-images.githubusercontent.com/5098527/142713942-b6d7177b-7603-4d4b-9567-292e5226f880.png"><img src="https://user-images.githubusercontent.com/5098527/142713942-b6d7177b-7603-4d4b-9567-292e5226f880.png"/></a>
</details>

<details>
<summary>2. Clique com o botão direito do mouse em "client" no explorador da solução e selecione "Properties".</summary>
<a href="https://user-images.githubusercontent.com/5098527/142714176-6039faa1-c7d3-4f23-bb4a-cb7484c72ab8.png"><img src="https://user-images.githubusercontent.com/5098527/142714176-6039faa1-c7d3-4f23-bb4a-cb7484c72ab8.png"/></a>
</details>

<details>
<summary>3. Na aba "Debugging", configure os itens como demonstrado abaixo, e também no explorador da solução repita essa configuração no "hl";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"commands" ------- "C:\Program Files (x86)\Steam\steamapps\common\Half-Life\hl.exe";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"commands arguments" ------- "-game Hu3-Life -dev -console";<br/>
&nbsp;&nbsp;&nbsp;&nbsp;"working directory" ------- "C:\Program Files (x86)\Steam\steamapps\common\Half-Life".
</summary>
<a href="https://user-images.githubusercontent.com/5098527/142714297-a5c3f14f-c2ab-4a4e-93d8-6f9e2f9f6cfb.png"><img src="https://user-images.githubusercontent.com/5098527/142714297-a5c3f14f-c2ab-4a4e-93d8-6f9e2f9f6cfb.png"/></a>
</details>

<details>
<summary>4. Crie pontos de interrupção para pausar a execução e checar a memória. Visualmente eles são pontos vermelhos que marcamos logo ao lado das linhas;</summary>
<a href="https://i.imgur.com/fesId6a.png"><img src="https://i.imgur.com/fesId6a.png"/></a>
</details>

<details>
<summary>5. Execute o jogo no modo de depuração utilizando o botão "Local Windows Debugger";</summary>
<a href="http://i.imgur.com/ABclaTp.png"><img src="http://i.imgur.com/ABclaTp.png"/></a>
</details>

<details>
<summary>6. Avalie os estados do jogo na memória utilizando a IDE;</summary>
<a href="https://i.imgur.com/XaTP9Ht.png"><img src="https://i.imgur.com/XaTP9Ht.png"/></a>
</details>

<details>
<summary>7. Se o jogo crashar durante o modo de depuração você vai receber uma pilha de chamadas e poderá checar uma a uma para entender e resolver o problema.</summary>
<a href="https://i.imgur.com/ppOrYxD.png"><img src="https://i.imgur.com/ppOrYxD.png"/></a>
</details>
