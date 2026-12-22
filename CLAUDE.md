# PokéPoké

Jogo web de Pokémon (Kanto, FireRed/LeafGreen, os 151) com batalhas automáticas. É um site
estático: HTML, CSS e JavaScript puro, sem build, sem framework e sem dependências no navegador.
O save fica no `localStorage` do navegador.

## Rodar e publicar

- Rodar local: `cd src && python3 -m http.server 8765` e abrir `http://localhost:8765/`.
- Publicar: o GitHub Actions (`.github/workflows/pages.yml`) publica a pasta `src/` no GitHub
  Pages a cada push na `main` que mexa em `src/`.
- Não há testes automatizados. As mudanças são conferidas no navegador (Playwright num script
  fora do projeto, num save de teste editado pelo `localStorage`).

## Estrutura

| Arquivo | O que tem |
|---|---|
| `src/index.html` | A página. Carrega os scripts nesta ordem: `i18n*.js` → `config.js` → `game.js` → `battle.js` → `app.js` → `touch-tap.js` → `keys.js` |
| `src/config.js` | **Todos os números e tabelas de equilíbrio** (níveis, chances, preços, tempos, lojas, presentes, trocas, lendários). Para balancear, mexa só aqui |
| `src/game.js` | Regras puras, sem tela: dano, captura, XP, evolução, status, encontros (`rollWild`, `wildTable`), lojas (`shopDue`, `priceOf`), presentes e trocas, desbloqueio de lugares (`isUnlocked`) |
| `src/battle.js` | A tela de batalha (`setupBattle`): o loop por quadro, golpes, cura e captura automáticas, avisos flutuantes, registro |
| `src/app.js` | O resto da interface: criação do treinador, mapa e painel do lugar, menu (Time, Pokédex, Mochila, Treinador, Loja), save |
| `src/i18n*.js` | Textos em pt e en (`i18n.js` escolhe o idioma; cada arquivo tem as chaves de uma parte) |
| `src/data/*.json` | Dados gerados (Pokémon, golpes, itens, mapa, encontros, treinadores). `pt_br.json` tem os nomes e descrições em português |
| `scripts/*.py` | Geram `src/data/` e os assets a partir da PokeAPI e do decomp `pret/pokefirered` (`db/`) |

## Convenções

- **Comentários e textos em português do Brasil.** Os comentários explicam o *porquê* e as regras
  do jogo, no mesmo tom curto do código ao redor.
- **Todo texto de tela passa pelo i18n** (`t('chave', { params })`), sempre com as duas versões
  (pt e en). Ao remover um uso, remova a chave que ficou sem uso nos dois idiomas.
- **Sem migração de saves antigos.** Mudou o formato? Não escreva código de compatibilidade.
- **Números de equilíbrio ficam no `config.js`**, nunca soltos no código.
- **Dados gerados:** ao corrigir um texto em `src/data/items.json` (ou outro JSON gerado), corrija
  também o script em `scripts/` que o gera, senão a correção se perde. Os textos em português
  ficam em `src/data/pt_br.json`.
- **Nomes de Pokémon do jogador em textos** (avisos, confirmações, dicas) usam `monName` (app.js)
  ou `logName` (battle.js), que põem o ✨ depois do nome quando é shiny.
- **Redesenho:** a batalha usa `patchHtml` (só mexe no que mudou). Efeitos de piscar e afundar nos
  elementos redesenhados usam `el.animate()`, porque uma classe CSS seria apagada no próximo redesenho.

## Regras do jogo

### Progressão e mapa
- Na 1ª vez no mapa, as boas-vindas (um `<dialog>`, uma vez só: `player.welcomed`) explicam a 1ª
  missão: treinar na Rota 1 até abrir Viridian, buscar a Encomenda e entregar ao Oak em Pallet.
- O nível de treinador (`TOWN_LEVELS`), as insígnias (`BADGE_GATES`), as MOs na mochila
  (`HM_GATES`, `HM_FROM_BADGE`) e os itens-chave (`KEY_GATES`) liberam os lugares. Rotas e cavernas
  abrem junto com a cidade de partida (`OPENS_WITH`). A Caverna Cerulean só abre depois do título
  de Campeão (`POSTGAME`). O cadeado do lugar diz tudo o que falta.
- Itens-chave e MOs 01 a 05 vêm de presente, como no FRLG (`GIFTS`), e liberam a jornada:
  - Encomenda do Oak (Viridian) → entregue em Pallet, dá a Pokédex (o botão do menu, travado até
    lá) e as 5 primeiras Poké Balls (o jogo começa sem nenhuma), e abre a loja de Viridian.
  - MO05 (Rota 2, com 10 espécies na Pokédex). Fósseis: Âmbar (Pewter), Domo e Hélice (Mt. Moon),
    revividos em Cinnabar (os três, para dar para ter os 151).
  - Bilhete S.S. (Rota 25) → MO01 em Vermilion. Vale-Bicicleta (Vermilion) → Bicicleta de graça.
  - Porta-Fichas (Celadon) → os Pokémon da loja de Celadon. Chá (Celadon) → Saffron.
  - Chave do Elevador e Lente Silph (Celadon) → Torre Pokémon → Poké Flauta → Rotas 12 a 18,
    Fuchsia e Safári (onde vêm a Dentadura de Ouro, a MO03 e, em Fuchsia, a MO04) e a MO02 (Rota 16).
  - Bicicleta → Rota 17. Cartão-Chave (Saffron) → Sabrina e Lapras. Chave Secreta (Mansão) → Blaine.
- Líderes que pedem item para desafiar (`GYM_KEYS`): Lt. Surge (MO01), Sabrina (Cartão-Chave) e
  Blaine (Chave Secreta).
- A XP para no limite de nível de cada lugar (`LEVEL_CAPS` + `LEVEL_CAP_BONUS`; a Caverna Cerulean,
  fora da tabela, vai até o Nv. máximo, com o aviso próprio). Quem derrotou
  ganha 100% e o resto do time vivo ganha `EXP_SHARE`.
- Ao subir de nível, o Pokémon aprende golpes sozinho (com 4, troca o mais fraco ou inútil, se o
  novo for mais forte) e evolui sozinho. Pedras e Link Cable evoluem pela Mochila.
- O Pikachu escolhido como inicial nunca evolui (`NO_EVOLVE_STARTERS`, como no Yellow); outros
  Pikachu evoluem normalmente.
- O modo de viagem sai da mochila: Voar (MO02) > Bicicleta > Tênis de Corrida > a pé; surf no mar.
- Chegar numa cidade com Centro a torna o ponto de volta da derrota, sem curar.

### Lugar no mapa (piscar e verde)
- O lugar **pisca** pelo próximo passo da jornada: o próximo ginásio, a Liga aberta (título e
  depois revanche), a Bicicleta já de graça, e o treinador secreto.
- Também pisca, junto com o botão no painel, por espécie ou item novo que já dá para pegar: um
  presente pendente (item que falta na mochila ou Pokémon fora da Pokédex), uma troca com o
  Pokémon pedido no time ou no PC que traz espécie nova, e um Pokémon à venda fora da Pokédex que
  o dinheiro já paga.
- O lugar fica **verde** sem nada a fazer: sem líder a vencer, nada a comprar (Pokémon à venda
  contam mesmo sem dinheiro), nenhum presente ou troca pendente (presentes de item contam até
  pegar) e todos os selvagens dali na Pokédex.

### Painel do lugar (botões)
- **Batalhar:** selvagens em terra. **Surfar/Pescar:** selvagens na água (surf e varas); aparece
  desabilitado, com a dica do que falta, enquanto não houver vara ou MO03 que sirva ali.
  Lendários, raros e o Mew só aparecem em terra. Cada um pisca se dá para achar espécie nova.
- **Curar:** cura o time **e o PC**, e não fecha o painel. Mandar um Pokémon ferido para o PC
  não cura (capturas que vão direto para o PC chegam curadas).
- **Presente:** itens-chave, MOs, varas, Tênis de Corrida e Pokémon (`GIFTS`). Uma vez cada, e um
  clique dá todos os que estão prontos (um item recebido já serve para o próximo do mesmo lugar).
  Presente que pede item (`needs`, alguns se gastam: `uses`) ou espécies na Pokédex (`dex`) fica
  cinza nos Especiais e o botão diz o que falta. O que gasta um item é uma **entrega**: o card mostra
  o item entregue → o que vem, e a dica, o aviso e o detalhe do item na Mochila ("Entregue em")
  dizem a troca. O presente que é o inicial do jogador não vem.
- **Troca:** só habilita com o Pokémon pedido no time ou no PC, que não seja shiny nem recebido
  (presente ou troca, campo `gift`). Cada troca, uma vez (`player.trades`).
- **Loja:** fecha o painel e abre a tela da loja. Batalhar, Surfar/Pescar, desafiar líder e Liga
  também fecham (abrem a batalha). Curar, Presente e Troca deixam o painel aberto.
- A seção **Especiais** mostra só o que dá para ganhar ou encontrar de verdade: presentes
  (Pokémon e itens), Pokémon à venda (`SHOP_MONS`), trocas (`TRADES`), o lendário do lugar e os
  raros (`LEGENDARY_HOMES`, `RARE_WILDS`), e o Mew listado junto do Mewtwo. Não usa o `special`
  dos dados originais, que lista coisas que este jogo não tem. Raro com `grass` (o Eevee) vai na
  lista da Grama, com a chance dele, em vez dos Especiais.

### Loja
- Quantidade com −100, −10, −, +, +10, +100 e Máx. Cada passo só habilita se couber inteiro entre
  1 e o Máx. Comprando, o Máx. é o que o dinheiro paga (até encher a mochila); vendendo, tudo.
- A loja de Viridian só abre depois de entregar a Encomenda ao Oak. Os Pokémon à venda (Celadon)
  só com o Porta-Fichas (`COIN_CASE`).
- Pisca na loja: a Bicicleta quando fica de graça (com o Vale-Bicicleta, `BIKE_VOUCHER`; antes custa
  ₽ 1.000.000) e Pokémon à venda que faltam na Pokédex e que o dinheiro já paga.
  Pedras e Link Cable não piscam na loja (a Mochila pisca quando já dá para usar um).
  A aba Comprar, no topo, pisca junto enquanto alguma linha piscar.

### Batalha
- No topo, depois do limite de nível, uma Poké Ball quando todos os selvagens daquela batalha estão na
  Pokédex: os de terra (com raros e lendário) em Batalhar, os da água (surf e varas) em
  Surfar/Pescar.
- Cada lado usa os golpes em sequência, na ordem dos slots; o jogador liga e desliga cada golpe.
  Sem golpe ligado e usável, usa Debater-se (perde `STRUGGLE_RECOIL` do PS).
- Recuo (flinch): o alvo perde a carga do golpe da vez e não recua de novo até chegar a vez dele.
- Golpes prontos no mesmo instante: o jogador vai primeiro contra selvagens; contra treinador, o
  mais rápido (empate: sorteio). Selvagens carregam mais devagar (`WILD_COOLDOWN_MULT`).
- Contra treinador, o próximo Pokémon dele entra com a carga no mesmo ponto da do jogador (a do
  jogador segue de onde estava).
- Desmaiou: entra o próximo de pé. Time todo desmaiado: volta ao último Centro com o time curado,
  perde `WIPE_MONEY_LOSS` do dinheiro e zera a chain.
- Treinadores (ginásio, Liga, secreto) têm remédios (`TRAINER_POTIONS`), um estoque para o time
  todo. Com os PS em `TRAINER_POTION_AT` ou menos, usam o menor que enche o que falta, à parte dos
  golpes (não gasta a vez nem mexe na carga), com `TRAINER_POTION_DELAY` s entre um e outro (o 1º, na
  hora). Um remédio por Pokémon; o último do time (o mais forte) usa todos os que sobrarem.
- Vencer ginásio, Liga ou treinador secreto **não** cura o time.
- Pausa (depois do ×3): ninguém age, as cargas (golpes, cura automática, troca) param onde estão,
  a captura automática para, e não dá para ligar golpes nem trocar de Pokémon. Os derrotados e as
  bolas deles não escurecem. Cada batalha começa rodando. A espera do botão do Mapa também para
  (recarregar na pausa ainda conta como fuga).
- Sair da batalha só depois de uma espera (no ginásio e na Liga, só no fim). Recarregar ou fechar a
  página antes disso conta como derrota. Durante a batalha, o menu, o idioma e o reset ficam
  desabilitados.

### Cura automática (uma barra de carga, um item por vez)
A barra começa cheia em toda batalha nova (selvagem ou treinador) e, desligada, continua
carregando (só não usa item). Cheia, espera até ter o que usar; usou, recarrega do zero.

1. **Poção** em quem está lutando, se o PS estiver abaixo do limite do seletor.
2. Sem precisar de Poção (ou sem nenhuma ligada): **Revive** no 1º desmaiado do time.
3. Senão, com status: **Full Restore** se o PS também estiver abaixo do limite; senão **Full Heal**.

A faixa segue essa ordem (Poções | Revives | Full Heal e Full Restore). A ordem de cada lista é
fixa (`DEFAULT_*_PREFS`); o jogador só liga e desliga cada item. O chip do item usado pisca uma vez.

### Captura
- Cada derrotado recebe **uma** bola: se falhar, ele foge. A bola é a 1ª ligada que o jogador tem,
  na ordem da faixa (lendários e Mew também). A Master Ball começa desligada.
- Na Zona Safári (`SAFARI_ZONE`), só a Safari Ball: a faixa de bolas fica travada nela e, sem
  nenhuma, a captura para com o aviso próprio. Fora dela, a Safari Ball vale como as outras.
- **Captura automática** a partir do Nv. 25 de treinador (`AUTO_CATCH_LEVEL`). Dois seletores
  combinados. Modo: novos (o normal de espécie fora da Pokédex; o shiny, sem nenhum shiny da
  espécie), todos, ou chain (só a espécie da chain atual). Shiny: ambos (normal e shiny), só
  normal ou só shiny (dentro do modo).
- Avisa uma vez por motivo quando para: PC cheio, ou sem bola nenhuma na mochila (na Zona Safári, sem
  Safari Ball), cada um com seu texto. Parar por ter só bolas desligadas na faixa não avisa.
  O aviso só volta depois que o motivo se resolve e acontece de novo, ou numa batalha nova.
- A bola do derrotado pisca para espécie nova e para todo shiny.
- Lendários e o Mew, depois de capturados (na Pokédex), não aparecem mais, e a captura deles não
  começa chain (fica sem chain nenhuma). Enquanto um deles está
  na fila ou nos derrotados (cinzas), não vem outro igual (não dá para pegar dois). O Mew aparece em
  qualquer lugar com selvagens em terra (`MEW_CHANCE`), no nível mais alto dos selvagens dali.

### Avisos da batalha
- **Flutuantes** (dano, cura, status, golpe usado) nascem acima da cabeça do sprite. Duas
  diagonais: no adversário, o que o outro causou nele vai para a direita e as ações dele para a
  esquerda; no Pokémon do jogador, o contrário. No celular, tudo sobe reto. Vários ao mesmo tempo
  empilham em vez de se cobrir.
- **Registro** (log lateral): quase tudo da batalha.
- **Toasts**: captura bem-sucedida, captura automática parada, time no limite de nível; fora da
  batalha, vitória em ginásio/Liga e derrota. Duram 3s + 45ms por letra, até 7s.

### Itens e mochila
- A mochila mostra todos os itens que dá para ter no jogo (`GAME_ITEMS`), com ×0 quando não tem.
- Item-chave: só um. Cada item tem um máximo na mochila (`ITEM_MAX`).
- **Frutas** só servem seguradas: o Pokémon come sozinho na batalha, sem gastar a vez (Oran e
  Sitrus com os PS abaixo de `BERRY_HP_AT`; as de status, assim que o status pega). Segurar não
  tira a fruta da mochila: ele segura o estoque todo e come dali, com uma espera entre uma e outra
  (`BERRY_DELAY_START` → `BERRY_DELAY_END` pelo nível de treinador). Sem nenhuma, continua
  segurando e volta a comer quando cair outra; dá para segurar até com ×0. No Time, o estoque
  aparece ao lado do item. Só um Pokémon segura cada fruta: dar para outro tira do anterior.
  Selvagens que nascem com fruta comem a deles uma vez; capturado, ela vai para
  a mochila.
- O detalhe de cada item diz onde conseguir (loja, presente, drop). A descrição de efeito das
  pedras e do Link Cable diz quem evolui.
