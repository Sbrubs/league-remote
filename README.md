# League Remote

Perfil, elo, builds e histórico do League of Legends no PC. E, se quiser, controle a fila e o draft pelo celular, na rede Wi-Fi de casa.

**[Baixar a versão mais recente](../../releases)**

> Projeto pessoal, em fase de testes. Não é um produto da Riot Games nem tem ligação com ela.

## O que faz

**No PC, sem precisar de celular:**

- Perfil, últimas partidas e campeões mais jogados
- Escada de elos: clique no seu elo para ver o caminho até o Desafiante, quanto falta e quem é o top 1 do servidor
- Builds, runas, counters e tier list de todos os campeões
- Uma janela com essas dicas durante a seleção de campeões
- Aba **Partida** durante o jogo, com a build do seu campeão, os itens que você já comprou e o placar
- ARAM: Desordem: aumentos com nota de SS a F. Toque nas três cartas que apareceram para ver a melhor
- Notas do patch

**Com um celular vinculado:**

- Aceitar ou recusar a partida, com aviso no Android
- Escolher e banir campeões, com counters, runas e builds
- Cartas, banco e rerrolagem no ARAM
- Convidar amigos e usar o chat do LoL
- Ver a partida em andamento, com as notas dos aumentos, e o histórico

O app nunca aceita, escolhe ou bane sozinho: toda ação parte de um toque seu.

## Como instalar

Você precisa de um PC com Windows e do League instalado. O celular é opcional: sem ele, faça só os passos 1 e 2, baixando apenas o `.exe`. Para usar, ele precisa estar no mesmo Wi-Fi do PC.

Usa iPhone? Veja [Como usar no iPhone](#como-usar-no-iphone-safari).

1. Em [Releases](../../releases), baixe o `.exe` e o `.apk` **da mesma versão**.
2. No PC, abra o `.exe`. No aviso do Windows, toque em **Mais informações > Executar assim mesmo**. O aviso aparece porque o app não tem assinatura digital.
3. Se o Firewall perguntar, permita o acesso à rede. Sem isso, o celular não encontra o PC.
4. No Android 8 ou mais novo, abra o `.apk` e permita a instalação.
5. No PC, abra a aba **Conexão** e leia o QR code pelo app do celular.

Se preferir digitar o PIN, compare o código de 4 dígitos nas duas telas e toque em **Permitir** no PC.

## Como usar no iPhone (Safari)

Não há app para iPhone, mas dá para usar pelo Safari, sem instalar nada no celular.

1. No PC, instale e abra o League Remote (passos 1 a 3 acima; o `.apk` não é necessário).
2. Conecte o iPhone no **mesmo Wi-Fi** do PC.
3. No PC, abra a aba **Conexão**. Ela mostra o PIN e um endereço parecido com `http://192.168.1.10:8787`.
4. No iPhone, abra o **Safari** e digite esse endereço completo, com `http://` e o número depois dos dois-pontos.
5. Digite o PIN e toque em **Conectar**.
6. O iPhone mostra um código de 4 dígitos. Se o PC mostrar o mesmo código, clique em **Permitir** no PC. Você tem 60 segundos.

**Bom saber:**

- O QR code só funciona no app do Android. No iPhone, use o endereço e o PIN.
- Não há aviso de partida encontrada. Durante a fila, deixe a página aberta e a tela ligada. Se precisar, aumente o tempo em **Ajustes > Tela e Brilho > Bloqueio Automático**.
- Se você fechar a aba, terá que digitar o PIN de novo. O PIN muda cada vez que o League Remote é aberto no PC.

**Se a página não abrir:**

- Confira se o iPhone está no mesmo Wi-Fi, e não nos dados móveis nem em uma rede de visitantes.
- Desligue a VPN do iPhone e do PC, se houver.
- Veja se o League Remote está aberto no PC e se o endereço da aba **Conexão** ainda é o mesmo.
- Confira se o Firewall do Windows permite o League Remote.

## Segurança

- A conversa entre o celular e o PC é cifrada e não passa por servidor na internet.
- Não libere a porta do app no roteador.
- Para remover um celular, use **Ajustes > Celulares** no PC.

## Problemas

Abra uma [issue](../../issues) com a versão, o que você fez e, se puder, uma captura de tela. Antes de enviar, esconda o PIN, o QR code e os nomes de outros jogadores.

## Créditos

Estatísticas do OP.GG. Imagens do CommunityDragon.

League of Legends e Riot Games são marcas da Riot Games, Inc. A Riot Games não endossa nem patrocina este projeto.
