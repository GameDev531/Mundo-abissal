# MARÉ RUBRA: SOBREVIVENTES DO ABISMO
### Game Design Document (GDD) — Documento Mestre de Design

> *"O mar não pede permissão. Ele apenas toma. E quando a maré fica vermelha, ele já decidiu o que vai levar."*
> — Inscrição encontrada no casco de um destroço no Arquipélago Cinzento

---

**Versão do Documento:** 1.0 (Bíblia de Design)
**Título Provisório:** *Maré Rubra: Sobreviventes do Abismo*
**Gênero:** Sobrevivência 3D de mundo aberto oceânico, exploração submarina, craft, pirataria medieval-fantástica, combate naval, terror de profundidade.
**Perspectiva:** Híbrida (Primeira pessoa em terra/convés/mergulho + Terceira pessoa opcional em navegação).
**Público-alvo:** 16+ (violência, tensão, horror atmosférico).
**Plataformas-alvo:** PC (primário), Consoles de geração atual (secundário).
**Modo:** Single-player com progressão de mundo persistente; multiplayer cooperativo opcional (pós-lançamento).

---

## ÍNDICE GERAL

1. Pitch Curto
2. Pitch Longo
3. Fantasia do Jogador
4. Pilares do Jogo
5. Gameplay Loop
6. Mecânicas de Sobrevivência
7. Sistema de Barco
8. Sistema de Craft
9. Sistema de Clima
10. Sistema de Estações
11. Sistema de Ilhas
12. Sistema de Vilas
13. Sistema de Cartazes de Procurado
14. Sistema de Facções
15. Sistema de Piratas
16. Sistema da Marinha
17. Sistema de Reputação
18. Sistema de Combate
19. Sistema de Armas
20. Sistema de Armas de Pólvora
21. Sistema de Combate Naval
22. Sistema de Mergulho
23. Sistema de Criaturas
24. Bestiário Completo
25. Sistema do Mar de Sangue
26. Progressão do Jogador
27. Progressão do Barco
28. Progressão de Equipamentos
29. Missões Principais
30. Missões Secundárias
31. Eventos Dinâmicos
32. NPCs Importantes
33. História Principal
34. Lore do Mundo
35. Economia
36. Inventário
37. UI/UX
38. Direção de Arte
39. Direção Sonora
40. Biomas
41. Lista de Recursos
42. Lista de Itens
43. Lista de Receitas
44. Lista de Upgrades
45. Lista de Inimigos
46. Lista de Chefes
47. Chefes Marítimos
48. Chefes Piratas
49. Chefes Abissais
50. Roadmap de Desenvolvimento
51. MVP Jogável
52. Versão Alpha
53. Versão Beta
54. Versão Final
55. DLCs e Expansões
56. Sistemas Fora do MVP
57. Riscos Técnicos
58. Sugestão de Engine
59. Estrutura de Cenas / Prefabs
60. Multiplayer Opcional

---
## 1. PITCH CURTO

*Maré Rubra: Sobreviventes do Abismo* é um jogo de sobrevivência oceânica em 3D onde você começa como um náufrago solitário sobre uma jangada reforçada, com um remo velho, uma faca enferrujada e um mapa rasgado. O oceano é gigantesco, vivo e faminto. Você pesca, coleta água da chuva, conserta seu barco, explora ilhas medievais, negocia em vilas costeiras, caça piratas por recompensa, foge da Marinha, mergulha em ruínas afundadas e transforma sua jangada em um navio de guerra. Mas quanto mais longe você navega, mais estranho o mundo fica — até que, no horizonte, a água vira sangue. O lendário **Mar de Sangue** espera: um oceano escarlate onde sereias monstruosas cantam, leviatãs seguem seu casco por baixo e entidades antigas devoram qualquer tolo despreparado. Sobreviva. Construa. Explore. E descubra que o oceano nunca foi apenas água.

**Gancho de uma frase:** *Construa o navio dos seus sonhos para navegar até o pesadelo que quer te engolir.*

---

## 2. PITCH LONGO

O oceano de *Maré Rubra* não é um cenário — é um antagonista. É a coisa mais linda e mais aterrorizante que o jogador vai conhecer, e o jogo inteiro é sobre a relação de amor, medo e obsessão entre um sobrevivente frágil e uma massa de água que se estende até onde a lore permite imaginar.

O jogador desperta sobre uma jangada improvisada de tábuas amarradas, sem memória clara de como chegou ali, mas com um mapa rasgado no bolso que mostra uma rota impossível terminando numa mancha vermelha rabiscada com a palavra **"Não"**. O tutorial não é uma sala fechada: é o próprio mar calmo do **Mar Inicial**, onde o sol brilha, gaivotas gritam e a fome começa a apertar. O jogador aprende a remar, a pescar, a beber, a consertar tábuas soltas, a temer a primeira tempestade.

Conforme se aventura, o mundo se abre em regiões concêntricas de perigo crescente. Ilhas tropicais dão lugar a costas medievais movimentadas, com docas, tavernas, ferreiros e murais cobertos de cartazes de procurado. O jogador pode ser o que quiser: um pescador honesto que vende peixe e água limpa, um caçador de recompensas que arrasta piratas mortos até postos da Marinha, um contrabandista que corre carga ilegal por rotas escuras, ou o próprio pirata cujo rosto aparece nos cartazes.

Cada decisão constrói reputação com facções vivas — Vilarejos Livres, a Marinha da Coroa Salgada, os Corsários da Âncora Partida, a Guilda dos Mercadores, os Caçadores de Leviatãs e o sussurrante **Culto da Maré Rubra**. E cada facção reage: a Marinha inspeciona sua carga, piratas emboscam durante tempestades, mercadores pedem escolta, cultistas oferecem pactos sombrios.

Mas o coração do jogo é o **medo vertical**. Enquanto a superfície é sobre horizonte, vento e vela, mergulhar é sobre descida. A progressão de mergulho leva o jogador de segurar o fôlego em recifes ensolarados a descer, camada por camada, em direção ao **Abismo Azul**, à **Fenda Negra** e finalmente ao **Mar de Sangue** — o endgame lendário onde o próprio oceano parece consciente e hostil.

O barco é casa, veículo, oficina e personagem. Ele começa como uma balsa que quase vira em ondas médias e termina como uma fortaleza flutuante blindada com metal abissal, lanternas anti-sereia e canhões prontos para enfrentar deuses. Cada prego cravado no convés é uma promessa: *eu vou chegar mais longe.*

*Maré Rubra* combina a paz meditativa de navegar ao entardecer com a adrenalina de um abordagem pirata em meio a raios, e com o terror puro de ver uma sombra do tamanho de uma catedral deslizar silenciosa sob a quilha. É um jogo sobre coragem, ganância, preparo e a linha tênue entre exploração e suicídio.

---

## 3. FANTASIA DO JOGADOR

A fantasia central se resume em três palavras que o jogador deve sentir em cada sessão: **frágil, livre e ousado.**

**"Eu sou um sobrevivente."** — No começo, cada refeição importa. Encontrar um coco é uma vitória. Sobreviver à primeira tempestade sem virar é um triunfo. O jogador sente o peso da vulnerabilidade e o orgúlho de cada pequena conquista.

**"Este barco é MEU."** — O jogador projeta seu lar sobre a água, prego por prego. A satisfação de olhar do leme para uma embarcação que ele desenhou, otimizou e defendeu é o núcleo emocional. Quando um canhão pirata rasga a vela que o jogador costurou à mão, dói. Quando ele repara o casco no meio da batalha e sobrevive, é glória.

**"Eu escolho quem sou."** — Herói ou vilão, mercador ou monstro, aliado da lei ou lenda fora da lei. O oceano não julga; ele apenas responde às ações. A fantasia é de autoria: o jogador escreve sua própria reputação.

**"Eu vou ver o que ninguém viu."** — A pulsão de exploração. Aquela ilha na neblina. Aquele destroço no fundo. Aquele ponto vermelho no mapa. A fantasia de ser a pessoa que foi longe demais e voltou para contar — ou que foi longe demais e virou lenda no cartaz de outra pessoa.

**"Eu tenho medo, e mesmo assim eu desço."** — A fantasia de horror controlado. O jogador sabe que o abismo é errado. Sabe que o canto da sereia é uma armadilha. E mesmo assim, com o coração acelerado, ele aponta a proa para o vermelho.

---

## 4. PILARES DO JOGO

Os dez pilares abaixo são a Constituição do design. Toda mecânica, arte, som e sistema deve responder a pelo menos um deles. Se uma feature não serve nenhum pilar, ela é cortada.

### Pilar 1 — Sobrevivência oceânica realista, mas divertida
As necessidades (fome, sede, temperatura, oxigênio) criam pressão constante sem virar planilha entediante. O realismo serve à tensão, nunca ao tédio. Regra de ouro: *o jogador deve sempre poder se preparar para o que vem.* Punição por descuido, nunca por azar puro.

### Pilar 2 — O barco é casa, veículo, base e personagem
Tudo gravita em torno da embarcação. Ela persiste, evolui, ganha cicatrizes e nome. O apego ao barco é o apego ao jogo.

### Pilar 3 — Ilhas com identidade própria
Nada de ilhas genéricas. Cada uma tem clima, som, fauna, recursos, história ambiental e segredos distintos. Ao ver uma ilha, o jogador deve reconhecê-la.

### Pilar 4 — Pirataria medieval-fantástica
Pólvora primitiva, aço, canhões de ferro fundido, abordagens brutais no convés molhado. Não é ficção científica; é a era da vela com um coração fantástico batendo por baixo.

### Pilar 5 — Clima vivo e determinante
O tempo não é enfeite. Vento move o barco, chuva salva da sede, tempestade mata. O céu é uma mecânica.

### Pilar 6 — Exploração vertical (progressão de profundidade)
A superfície é o horizonte; o mergulho é o abismo. Descer é uma progressão de equipamento, coragem e terror.

### Pilar 7 — Horror gradual
A curva do medo é sagrada: rasos seguros e belos → profundezas estranhas → abismo aterrorizante. O jogo seduz antes de assustar.

### Pilar 8 — Facções vivas e reativas
O mundo tem política. Ações têm consequências sociais duráveis. O oceano é povoado, não vazio.

### Pilar 9 — Craft profundo e significativo
Cada estação de trabalho abre um ramo de possibilidades. Progressão por desbloqueio de conhecimento e recursos, não por níveis abstratos.

### Pilar 10 — O Mar de Sangue como zona lendária de endgame
Um lugar mítico, sussurrado em tavernas, temido por capitães. O topo da montanha. A recompensa por dominar todos os outros pilares.

---

## 5. GAMEPLAY LOOP

### 5.1 Loop de Momento a Momento (segundos)
- Ler o mar: direção do vento, altura das ondas, cor do céu.
- Ajustar vela e leme; equilibrar peso do convés.
- Escanear horizonte com a luneta: velas, ilhas, destroços, aletas.
- Reagir: pescar um cardume que passa, desviar de rocha, recolher madeira flutuante.

### 5.2 Loop de Curto Prazo (minutos — a "sessão de navegação")
1. **Acordar / retomar** no barco; checar medidores (fome, sede, temperatura, dano no casco).
2. **Avaliar clima** e planejar rota até um ponto de interesse.
3. **Coletar** recursos flutuantes e pescar durante o trajeto.
4. **Chegar** a uma ilha, destroço ou vila.
5. **Agir em terra**: explorar, minerar, caçar, negociar, aceitar contrato, lutar.
6. **Craftar**: transformar recursos em comida, ferramentas, munição, upgrades.
7. **Partir** — muitas vezes com um novo objetivo puxado do mural de contratos.

### 5.3 Loop de Médio Prazo (horas — a "campanha regional")
- Estabelecer-se numa região: mapear ilhas, criar rotas comerciais, ganhar reputação.
- Acumular recursos raros para o próximo tier de barco.
- Enfrentar e superar as ameaças da região (chefe pirata local, criatura marinha, patrulha hostil).
- Desbloquear a próxima região mais profunda/perigosa ao obter equipamento-chave (ex.: casco reforçado para o Mar Cinzento, tanque de ar para o Abismo Azul).

### 5.4 Loop de Longo Prazo (o "arco de vida do jogador")
Sobrevivência básica → domínio do craft → poder naval → reputação de facção → mestria de mergulho → exploração do abismo → **preparação ritualística para o Mar de Sangue** → confronto com uma entidade antiga → um dos múltiplos finais.

### 5.5 O Ritmo Emocional (a "respiração" do jogo)
O loop deve alternar **tensão e alívio** como marés:
- **Maré alta (tensão):** tempestade, abordagem, mergulho profundo, entrada em nova região.
- **Maré baixa (alívio):** entardecer calmo cozinhando no convés, uma vila acolhedora com música de taverna, o silêncio de um mar espelhado ao amanhecer.

O design nunca mantém o jogador em tensão ou em tédio por muito tempo. O oceano inspira e expira.

---
## 5.6 REFERÊNCIAS DE INSPIRAÇÃO (DNA de Design)

*Maré Rubra* nasce do cruzamento de três sensações consagradas, sem copiar nenhuma delas. Usamos cada referência apenas como **bússola de sentimento**, criando sistemas, mundo, criaturas e lore 100% próprios.

- **A sensação de "construir seu lar sobre a água" (tipo *Raft*):** a fantasia de partir de destroços flutuantes e transformar tábuas amarradas em uma embarcação que é sua base viva. Herdamos: coleta de recursos flutuantes com gancho, construção modular incremental, a alegria de expandir o barco. **Nosso diferencial:** o barco realmente *navega* como um veleiro com física de vento e ondas, tem progressão de classe de casco (jangada → navio de guerra), e o mundo é um oceano regional aberto, não um ponto fixo à deriva.

- **A sensação de "descer no desconhecido azul e ter medo" (tipo *Subnautica*):** exploração subaquática com progressão de profundidade, biomas verticais, criaturas que assustam pelo tamanho e pelo som, e a tensão de oxigênio + pressão + escuridão. Herdamos: a curva de horror gradual, o mergulho como progressão de equipamento, o abismo como catedral do medo. **Nosso diferencial:** a superfície é tão importante quanto o fundo (pirataria, vela, clima), o horror culmina no Mar de Sangue temático-vermelho, e as criaturas seguem uma mitologia marítima-medieval própria (sereias predatórias, leviatãs, culto da maré).

- **A sensação de "um mundo pirata vasto com mares cada vez mais perigosos" (tipo *One Piece*):** facções em tensão (Marinha vs. piratas), cartazes de recompensa, capitães carismáticos, reputação, e a ideia de que o oceano tem regiões lendárias onde só os mais fortes sobrevivem. Herdamos: o sistema de procurados, a Marinha reativa, o crescendo geográfico de perigo, o tom de aventura épica. **Nosso diferencial:** tom mais sombrio e de sobrevivência realista, magia substituída por fantasia sutil e horror cósmico oceânico, sem poderes sobrenaturais no jogador — a força vem do preparo, do barco e da coragem.

**Fórmula-resumo:** *A base e a coleta de uma balsa de sobrevivência + a descida aterrorizante ao abismo + o mundo político-pirata de mares crescentes = Maré Rubra, uma identidade nova.*

---
## 6. MECÂNICAS DE SOBREVIVÊNCIA

A filosofia: **pressão constante, punição justa, preparo sempre possível.** Nenhum medidor sozinho deve matar rápido; a morte vem de negligência acumulada ou de riscos assumidos conscientemente. Todos os medidores têm sinais de aviso claros (visuais + sonoros) antes de causar dano.

### 6.1 Fome
- **Escala:** 0–100. Drena lentamente com o tempo, mais rápido com esforço (remar, nadar, lutar, frio).
- **Estados:** Saciado (>70, leve regeneração de vida) → Normal (30–70) → Faminto (10–30, stamina reduzida) → Inanição (<10, perda contínua de vida, visão escurecendo nas bordas).
- **Recuperação:** comer. Comidas cozidas saciam mais que cruas; pratos elaborados dão buffs.
- **Sinal de aviso:** ronco do estômago, ícone pulsando, personagem comenta ("Preciso comer algo...").

### 6.2 Sede
- **Escala:** 0–100. Drena mais rápido que a fome, e acelera muito no calor e no esforço. Ironia central do jogo: cercado de água, morrendo de sede (água salgada não pode ser bebida crua — beber causa dano e acelera desidratação).
- **Estados:** Hidratado → Normal → Sedento (stamina e foco reduzidos) → Desidratação (dano contínuo, tela dessaturando, distorção de calor).
- **Recuperação:** água doce (chuva, filtro, frutas, poços, destilador).
- **Interação de sistemas:** verão e tempestade seca aumentam drenagem; regiões frias reduzem.

### 6.3 Temperatura Corporal
- **Escala bidirecional:** Hipotermia (frio) ↔ Conforto ↔ Hipertermia (calor). Núcleo alvo no centro.
- **Fatores de frio:** inverno, Mar Cinzento, chuva encharcando roupa, mergulho profundo, noite, vento forte.
- **Fatores de calor:** verão, ilhas vulcânicas, proximidade de forja/fogo, sol a pino.
- **Efeitos do frio:** tremores (mira instável), stamina reduzida, dano por congelamento em extremos, membros "entorpecidos" (ações mais lentas).
- **Efeitos do calor:** sede acelerada, exaustão, "insolação" (visão turva) em extremos.
- **Mitigação:** roupas (leves vs. térmicas), fogueira/fogão, secar-se ao fogo, bebidas quentes (sopa) ou frescas, abrigo da cabine.

### 6.4 Cansaço / Stamina e Sono
- **Stamina (curto prazo):** barra que esvazia com corrida, remada vigorosa, nado, combate; regenera parada. Fome/sede baixam o teto máximo.
- **Fadiga (longo prazo):** acumula ao ficar acordado muito tempo. Alta fadiga: tela escurecendo, micro-cochilos (câmera piscando), atributos reduzidos.
- **Recuperação:** dormir na cama/rede (avança o tempo, restaura fadiga, mas deixa o barco vulnerável a eventos — dormir em mar aberto é um risco calculado).

### 6.5 Ferimentos e Vida
- **Vida (HP):** dano de quedas, combate, criaturas, ambiente. Regenera lentamente se bem alimentado/hidratado; curas aceleram (bandagens, ervas, poções).
- **Ferimentos específicos** (sistema em camadas acima do HP):
  - **Sangramento:** perda contínua de HP até estancar (bandagem, cauterização). Causado por lâminas, mordidas, estilhaços.
  - **Fraturas:** de quedas graves/impactos — movimento lento até tala + descanso.
  - **Queimaduras:** de fogo/vapor/água-viva — dano ao longo do tempo, precisa de pomada.

### 6.6 Infecção
- Ferimentos não tratados podem infeccionar (chance sobe em climas úmidos, água suja, mordidas de criatura).
- **Estágios:** ferida limpa → inflamada (leve febre, -stamina) → infectada (febre, dano periódico, alucinações leves) → séptica (perigo de morte).
- **Tratamento:** antisséptico (álcool destilado, ervas específicas como **Erva-do-sal**), remédios de médico da tripulação, poções de taverna.

### 6.7 Enjoo Marítimo (Náusea)
- Novo no jogo e temático: em mares agitados, personagem sem "pernas de mar" acumula náusea — leve embaçamento e desconforto sonoro.
- **Progressão do jogador:** o "sea legs" aumenta com tempo navegado; veteranos quase não enjoam. Reduzido por gengibre marinho, biscoitos secos, olhar o horizonte (mecânica opcional de "fixar o olhar").
- Serve à imersão e à curva de aprendizado, nunca punição severa.

### 6.8 Umidade (Encharcamento)
- Estar molhado (chuva, ondas, mergulho) reduz temperatura e aumenta risco de escorregar no convés.
- Roupas encharcadas dão penalidade de frio até secarem ao fogo/sol.
- Pólvora molhada falha (ver Sistema de Armas de Pólvora).

### 6.9 Medo / Tensão (Sanidade Marítima)
- **Medidor de Tensão** que sobe em: profundidades extremas, escuridão total, presença de criaturas colossais, canto de sereia, Mar de Sangue, ficar sozinho por muito tempo sem tripulação.
- **Efeitos crescentes:** respiração audível acelerada, batimentos cardíacos, visão de vulto (falsos positivos assustadores), distorção da tela, sons imaginários, e no extremo, alucinações que podem confundir o jogador (falsa ilha, falso destroço, falsa voz de tripulante).
- **Redução:** luz (lanternas), companhia de tripulação, música calma, retornar a águas rasas, itens de coragem (rum corajoso, amuletos).
- Este medidor é o **motor do horror** e é central no endgame.

### 6.10 Pressão Submarina
- Cada camada de profundidade tem um limite de pressão. Passar sem o equipamento certo causa dano crescente ("aperto") e pode destruir equipamento/matar.
- Progressão de mergulho (Seção 22) é essencialmente uma escada de resistência à pressão.

### 6.11 Oxigênio (Mergulho)
- Barra de ar que esvazia ao mergulhar; esvazia mais rápido com esforço e frio.
- Sinais: batimento cardíaco acelerando, bordas escurecendo, contagem regressiva implícita. Zerar = afogamento (dano rápido).
- Ampliada por: pulmões treinados (skill), tanques, sino de mergulho, bolhas de ar em cavernas/naufrágios.

### 6.12 Filosofia Anti-Tédio
- **Preparo visível:** a HUD comunica riscos com antecedência; nunca "gotcha" injusto.
- **Ferramentas de mitigação sempre acessíveis:** para todo perigo existe pelo menos duas soluções craftáveis.
- **Recompensa por bom manejo:** jogar com sobrevivência de forma competente concede buffs (bem alimentado, descansado, aquecido = "Condição de Capitão", com bônus de stamina e foco).
- **Escala com região:** no Mar Inicial a sobrevivência é gentil e didática; no abismo é implacável. A dificuldade cresce com o jogador, não contra ele.

---
## 7. SISTEMA DE BARCO

O barco é o coração mecânico e emocional do jogo. É simultaneamente veículo, base, oficina, inventário e o "corpo" mais amado do jogador.

### 7.1 Filosofia
- **Modular:** tudo se encaixa numa grade de fixação sobre o casco (grid 3D snap com liberdade de altura).
- **Físico:** o barco tem massa, centro de gravidade, flutuabilidade e resposta ao vento e às ondas. Sobrecarregar um lado faz adernar; peso alto demais desestabiliza.
- **Persistente e cicatrizado:** danos ficam visíveis (tábuas quebradas, velas rasgadas, marcas de fogo) até serem reparados. O barco conta a história das batalhas.
- **Nomeável:** o jogador batiza o barco; o nome aparece no casco e em diálogos de NPC ("Ouvi falar do *Corvo Salgado*...").

### 7.2 Física de Navegação
- **Vela:** captura vento conforme ângulo relativo. Navegar contra o vento exige bordejar (ziguezague). Vela recolhida = parar/reduzir; vela cheia = velocidade máxima mas menos controle em tempestade.
- **Leme:** controla direção; resposta depende de velocidade (parado, quase não vira).
- **Remo:** propulsão de emergência sem vento; lento e cansativo (consome stamina), essencial no barco inicial.
- **Âncora:** fixa a posição para pescar/mergulhar com segurança (impede deriva).
- **Quilha/estabilidade:** melhora com upgrades; define a resistência a virar em ondas grandes.
- **Peso e carga:** cada módulo e item pesa. Barco leve é ágil mas frágil; barco pesado é estável mas lento e faminto por vento.

### 7.3 Componentes de Dano (dano localizado)
O casco não é um único HP. Partes têm vida própria:
- **Casco (tábuas):** rombos causam **entrada de água** — o convés inferior inunda progressivamente, afundando o barco se não for baldeado (balde/bomba d'água) e reparado.
- **Mastro:** se destruído, perde propulsão a vela (só remo).
- **Vela:** rasgos reduzem captura de vento; furos de bala/estilhaço acumulam.
- **Leme:** danificado = direção travada/errática.
- **Módulos:** estações e canhões podem ser destruídos individualmente por fogo inimigo.
- **Incêndio:** fogo (barris explosivos, projéteis incendiários) se espalha pelo convés de madeira; precisa ser apagado com água/areia antes de consumir o barco.

### 7.4 Reparo
- **Kit de reparo** (martelo + tábuas + prego) conserta casco no lugar.
- **Agulha de vela + pano** remenda velas.
- Reparo é possível **durante a batalha**, criando decisões táticas (reparar o rombo ou recarregar o canhão?).
- Estaleiros em ilhas fazem reparos completos e upgrades estruturais que não dá para fazer no mar.

### 7.5 As 10 Classes de Barco (visão; detalhamento na Seção 27)
1. **Jangada Reforçada** — o começo humilde.
2. **Bote de Pesca** — primeira embarcação "de verdade".
3. **Veleiro Leve** — velocidade e alcance.
4. **Escuna Pequena** — equilíbrio, primeira cabine.
5. **Chalupa Armada** — o primeiro canhão.
6. **Navio Médio (Coração de Carvalho)** — casa flutuante completa.
7. **Caravela de Exploração** — feita para longas viagens e mergulho.
8. **Galeão de Guerra Improvisado** — poder de fogo.
9. **Nau Abissal Reforçada** — sobrevive ao Abismo e à Fenda Negra.
10. **A Rubra-Vigília** — a embarcação-fortaleza preparada para o Mar de Sangue.

### 7.6 Módulos de Barco (o que dá para instalar)
Categorizados por função. Cada módulo ocupa espaço, adiciona peso e pode exigir uma classe mínima de casco.

**Produção/Craft:** Mesa de trabalho, Forja portátil, Forno, Fogão, Defumador, Filtro de água, Destilador, Bancada de armas, Bancada de munição, Tear de velas, Mesa de cartografia, Mesa de alquimia marítima.

**Armazenamento:** Baús (pequeno/grande), Barris (água/mantimentos/pólvora), Depósito de carga, Guindaste pequeno (carregar carga pesada do mar/ilha).

**Conforto/Suporte de vida:** Cama/rede, Cabine de capitão (abrigo do clima, salva jogo, restaura fadiga), Tanque de água, Lanternas, Fogueira de convés (com risco de incêndio).

**Navegação/Sensores:** Mastro e velas (vários tipos), Remo reserva, Âncora, Leme melhorado, Bússola de bordo, Sino de tempestade (alerta de clima), Sino de mergulho, Lanterna abissal (luz de profundidade), Mesa de mapas.

**Pesca/Recursos:** Redes de pesca (coleta passiva enquanto navega), Armadilhas de caranguejo, Suporte de arpão, Estação de mergulho (ponto de entrada/saída seguro com tanques de ar).

**Armamento:** Canhões (leve/médio/giratório), Balistas, Suporte de arpão pesado (para criaturas), Barris explosivos (arremessáveis), Placas de metal (blindagem lateral), Proteções laterais (amuradas contra abordagem).

**Endgame:** Revestimento contra pressão (permite descer mais fundo com o barco em áreas submersíveis específicas), Revestimento anti-sereia (reduz efeito do canto), Metal abissal no casco (sobrevive ao Mar de Sangue), Sino de Ruptura (afasta criaturas pequenas), Bandeira (declara facção/afeta reações).

### 7.7 Estabilidade, Sobrecarga e Adernar
- Cada barco tem um **limite de peso** e um **centro de gravidade**. Módulos altos e pesados sobem o centro de gravidade e aumentam o risco de virar.
- **Feedback visual:** um indicador discreto de "trim" (equilíbrio) mostra se o barco está pendendo. Ondas laterais grandes em barco mal equilibrado = risco de capotar.
- Capotar não é game over imediato: o jogador pode tentar reendireitar (mecânica de contrapeso/âncora) ou perder carga solta que boia e pode ser recuperada.

### 7.8 O Barco como Personagem
- Ganha **"personalidade" emergente** pelas escolhas do jogador (barco-oficina, barco-canhoneira, barco-furtivo).
- NPCs reagem à aparência: um galeão blindado com bandeira pirata intimida vilas; um botezinho de pesca passa despercebido pela Marinha.
- Momentos roteirizados fazem a tripulação comentar sobre o barco, reforçando o vínculo ("Ela aguenta mais uma tempestade, capitão. Sempre aguenta.").

---
## 8. SISTEMA DE CRAFT

### 8.1 Filosofia
- **Conhecimento + Recursos + Estação.** Craftar exige saber a receita (aprendida por descoberta, compra, sucata ou tripulação), ter os materiais e estar perto da estação certa.
- **Sem árvore de níveis abstrata.** A progressão é física e diegética: melhores estações → melhores itens. O "nível" do jogador é o conjunto de estações e receitas que ele domina.
- **Craft em qualquer lugar (limitado):** itens simples (bandagem, isca, tábua) podem ser feitos à mão em qualquer lugar. Itens complexos exigem a estação instalada no barco ou numa ilha.

### 8.2 Como Receitas São Aprendidas
1. **Descoberta por experimentação:** combinar materiais compatíveis numa estação revela receitas ("Você descobriu: Ensopado de Peixe").
2. **Sucata/Engenharia reversa:** desmontar itens encontrados em destroços revela seus componentes e desbloqueia a receita.
3. **Compra:** ferreiros, mercadores e a Guilda vendem plantas/esquemas.
4. **Tripulação:** um Ferreiro na tripulação desbloqueia receitas de metal; um Cozinheiro, pratos avançados.
5. **Ruínas e lore:** esquemas raros (metal abissal, anti-sereia) escondidos em ruínas submarinas e no fim de linhas de missão.

### 8.3 As Estações de Craft (o que cada uma faz)
- **Mesa de Trabalho Simples:** ferramentas básicas, cordas, iscas, tábuas, reparos.
- **Mesa de Trabalho Avançada:** ferramentas melhores, componentes de módulo, mecanismos (guindaste, bomba d'água).
- **Forja:** fundir minério em barras; forjar armas brancas, pregos, peças de metal, blindagem.
- **Forno:** cozer argila (potes, tijolos), fazer vidro (areia), carvão vegetal.
- **Fogão:** cozinhar comida (grelhar, ferver), pratos quentes.
- **Defumador:** conservar carne/peixe (carne seca, peixe defumado — duram muito mais).
- **Filtro de Água:** dessalinizar água do mar (lento, básico).
- **Destilador:** água pura em quantidade + álcool (para antisséptico e bebidas) + óleos.
- **Bancada de Armas:** montar/melhorar armas de fogo e brancas, arpões, canhões portáteis.
- **Bancada de Munição:** cartuchos de pólvora, balas, arpões, projéteis de canhão, bombas de fumaça, barris explosivos.
- **Tear de Velas:** costurar e melhorar velas (leves, resistentes, tratadas contra o Mar de Sangue).
- **Mesa de Cartografia:** compilar fragmentos de mapa em mapas de região, marcar pontos, decifrar mapas para o Mar de Sangue.
- **Mesa de Alquimia Marítima:** poções, remédios, venenos, óleos especiais, tinturas anti-medo, e reagentes com **sangue abissal** e **escamas**.

### 8.4 Progressão do Craft por Estação (exemplo do ramo do metal)
Minério de Ferro → (Forno: Carvão) + (Forja) → Barra de Ferro → Pregos/Ferramentas → Peças de Casco → Canhão Leve → ... → Metal Abissal (liga de ferro + sangue abissal + cristal marinho na Forja Abissal) → Casco anti-Mar-de-Sangue.

### 8.5 Qualidade e Modificadores
- Itens podem ter **níveis de qualidade** (Tosco / Comum / Bom / Fino / Mestre) dependendo da estação e da skill/tripulação.
- **Modificadores** em armas/ferramentas (afiado, reforçado, leve, tratado, abissal) obtidos com materiais especiais.
- Comida tem **frescor** (fresca → boa → estragada) e qualidade de preparo (buffs melhores em pratos finos).

### 8.6 Craft e Sobrevivência Integrados
Todo sistema de sobrevivência tem contraparte no craft: sede → filtro/destilador/cantil; fome → fogão/defumador/receitas; frio → tear (roupas)/fogão (sopa); ferimentos → alquimia (remédios); combate → forja/bancadas; mergulho → bancada naval (tanques, sino). O craft é a ponte entre "sobreviver hoje" e "prosperar amanhã".

---
## 9. SISTEMA DE CLIMA

O clima é uma **mecânica ativa**, não um filtro estético. Ele muda a jogabilidade a cada minuto e é a principal fonte de tensão emergente em mar aberto.

### 9.1 Estados de Clima
- **Céu Limpo:** calmo, boa visibilidade, vento fraco/moderado, ideal para tarefas.
- **Nublado:** vento variável, luz difusa, presságio de mudança.
- **Chuva Leve:** enche coletores, molha o convés, reduz um pouco a visibilidade, apaga fogo exposto.
- **Chuva Forte:** grande coleta de água, visibilidade baixa, risco de escorregar, som mascarando perigos (pesca/predadores).
- **Vento Leve / Ventania:** afeta diretamente a velocidade e o manejo das velas.
- **Tempestade:** ondas grandes, raios, visibilidade péssima, balanço violento, risco de virar, itens soltos caem.
- **Tempestade Elétrica:** raios que podem atingir o mastro (dano/incêndio) — mastro de metal atrai mais. Mecânica de risco/recompensa (raios energizam certos cristais).
- **Neblina:** visibilidade quase nula; ilhas e navios surgem de repente; ideal para furtividade e emboscada; sons ganham destaque (perigoso e assustador).
- **Frio Extremo / Calor Intenso:** empurram a temperatura corporal; ligados a região/estação.
- **Mar Agitado / Calmo:** estado do mar semi-independente do céu (pode haver marola sem chuva).
- **Furacão (raro):** evento catastrófico regional; parede de ondas, o jogador deve fugir ou se ancorar em abrigo.
- **Chuva Vermelha (Mar de Sangue):** chuva escarlate que mancha velas e mapa, sobe a Tensão, e é ácida para cascos não tratados.

### 9.2 Efeitos Detalhados
**Chuva:** molha convés (escorregão + frio), apaga fogueiras não cobertas, enche barris de coleta (recurso vital), reduz visibilidade, mascara sons, pode salvar da sede — a chuva é dupla: benção e ameaça.

**Vento:** vetor com direção e força. Define velocidade e exige manejo de vela (ângulo, recolher em excesso). Muda com o tempo e a estação (mais forte no outono). Em tempestade, pode **rasgar velas** e empurrar o barco contra rochas/recifes. O jogador aprende a "ler" o vento pela bandeira, pela fumaça e pelas ondas.

**Tempestade (a grande prova):** o kit de sobrevivência da tempestade: recolher parte da vela para não emborcar, segurar rota firme, amarrar/guardar itens soltos, baldear água de rombos, apagar incêndios de raio, e resistir ao pânico da tripulação. Canhões ficam imprecisos (mira balança). Criaturas ficam mais agressivas. Piratas experientes **caçam durante tempestades** sabendo que a vítima está sobrecarregada.

### 9.3 Sistema de Ondas
- **Ondas Pequenas** (mar calmo): balanço suave, cosmético e agradável.
- **Ondas Médias** (vento): afetam mira e mergulho de entrada.
- **Ondas Grandes** (tempestade): empurram o barco, podem inundar convés baixo, dificultam ficar em pé, risco de virar.
- **Ondas Cruzadas** (regiões perigosas / correntes conflitantes): vêm de ângulos múltiplos, imprevisíveis, exigem navegação ativa.
- **Ondas Vermelhas Pesadas** (Mar de Sangue): densas, lentas e "erradas", parecem ter peso e vontade; reduzem velocidade e sobem a Tensão.
- Ondas interagem com **casco (dano/inundação)**, **combate (mira/estabilidade)** e **mergulho (entrada/saída perigosa)**.

### 9.4 Previsão e Preparo
- **Sino de Tempestade** e leitura do céu (cor, nuvens, comportamento animal — gaivotas fugindo, peixes sumindo) dão aviso antecipado.
- A Mesa de Cartografia e a tripulação (Cartógrafo) melhoram a "previsão".
- O jogo **sempre telegrafa** tempestades no horizonte (parede escura, raios distantes) para que fugir/preparar seja uma escolha, não um azar.

### 9.5 Clima por Região
Cada região tem uma "assinatura climática": Mar Inicial (calmo, ensolarado), Mar Cinzento (névoa e tempestades frias), Abismo (na superfície, sombrio e parado), Mar de Sangue (chuva vermelha, relâmpagos escarlates, céu escuro mesmo de dia).

---

## 10. SISTEMA DE ESTAÇÕES

O tempo passa em ciclos de estações reais, alterando clima, recursos, fauna, e a "sensação" do mundo. Uma estação dura um número configurável de dias (padrão sugerido: 7 dias in-game por estação, ajustável).

### 10.1 Primavera — *A Maré Gentil*
- Mais chuva (fácil coletar água), plantas e ervas crescem, peixes abundantes, animais se reproduzem (mais caça, filhotes).
- Tempestades moderadas. Mar geralmente cooperativo.
- **Estratégia:** época de acúmulo, plantio (hortas de bordo/ilha), reparos e expansão.

### 10.2 Verão — *A Maré Escaldante*
- Calor: sede acelerada, comida estraga mais rápido (defumar/conservar é vital), águas mais claras (melhor mergulho/visibilidade).
- Tempestades tropicais súbitas e violentas. **Piratas mais ativos** (temporada de saque).
- **Estratégia:** priorizar água e conservação; ótimo para mergulho e exploração de ruínas rasas; cuidado com corsários.

### 10.3 Outono — *A Maré Inquieta*
- Ventos fortes (navegação mais rápida, porém mais perigosa), folhagem muda em ilhas temperadas (belíssimo), tempestades frequentes, menos frutas.
- **Estratégia:** aproveitar o vento para viagens longas; estocar comida antes do inverno; época de grandes travessias.

### 10.4 Inverno — *A Maré Cruel*
- Frio e hipotermia, ilhas geladas, água gelada causa dano, menos comida natural, mar mais bravo, alguns predadores mais agressivos (fome os empurra).
- Exige roupas térmicas, fogão, abrigo, estoques. Regiões frias ficam quase letais.
- **Estratégia:** hibernar em vila segura ou encarar o desafio máximo de sobrevivência; caça de baleias/criaturas grandes que aparecem no frio.

### 10.5 Estações × Regiões
As estações modulam cada região de forma diferente: o Mar Inicial no inverno ainda é gerenciável; o Mar Cinzento no inverno é brutal. O Mar de Sangue ignora estações — é eternamente vermelho e errado, o que reforça sua natureza fora do mundo natural.

### 10.6 Ciclo Dia/Noite
- Sobreposto às estações. Noite: frio maior, visibilidade baixa (lanternas essenciais), predadores noturnos, piratas furtivos, Tensão mais alta, mas também beleza (bioluminescência, estrelas para navegação).
- Ferramentas de navegação noturna: **estrelas** (constelações da lore como bússola natural), faróis de vilas, lanternas.

---
## 11. SISTEMA DE ILHAS

As ilhas são as "estrofes" entre os "versos" do mar aberto: pontos de respiro, recurso, história e perigo. O mundo é **semi-procedural**: um conjunto de ilhas-âncora feitas à mão (com lore e chefes) espalhadas em um oceano com ilhas menores geradas por regras, garantindo variedade infinita com identidade curada.

### 11.1 Anatomia de uma Ilha
Toda ilha tem: **Recursos** (o que colher), **Fauna** (o que vive ali), **Perigos** (o que mata), **Pontos de Interesse** (o que explorar), **NPCs possíveis**, **Segredos/Tesouros**, **Clima local** (microclima), **Paisagem sonora própria**, e **História Ambiental** (o que aconteceu ali, contado sem texto — ruínas, ossos, acampamentos abandonados).

### 11.2 Tipos de Ilha
- **Ilha Tropical Pequena:** palmeiras, cocos, caranguejos, praia; recurso rápido, pouco perigo. O "posto de reabastecimento".
- **Ilha com Vila:** civilização, comércio, missões, docas (ver Seção 12).
- **Ilha Vulcânica:** rocha negra, fumarolas, obsidiana, enxofre, calor extremo; recursos raros de fogo (bom para forja), perigo térmico e gases.
- **Ilha de Mangue:** labirinto de raízes na água rasa, navegação lenta, mosquitos (doença), ervas raras, criaturas emboscadoras, ótimo esconderijo de contrabandistas.
- **Ilha Fria:** neve, gelo (água por derretimento), lobos, madeira de coníferas, hipotermia; recursos de inverno.
- **Ilha de Floresta Densa:** madeira nobre, caça grande, predadores, ervas, cavernas com minério; risco de se perder.
- **Ilha de Penhascos:** paredões, ninhos de aves marinhas (ovos), difícil atracar, vistas para navegação, naufrágios encalhados.
- **Ilha Amaldiçoada:** névoa perpétua, silêncio errado, mortos-vivos náufragos ou fenômenos, tesouro guardado por maldição, alta Tensão.
- **Ilha com Ruínas:** vestígios da civilização antiga (ver Lore), puzzles, relíquias, entrada para ruínas submarinas.
- **Ilha de Piratas:** covil fortificado, hostil ou negociável conforme reputação, mercado negro, chefe pirata.
- **Ilha da Marinha:** forte, posto de lei, entrega de recompensas, inspeção, prisão; hostil a criminosos.
- **Ilha Orgânica (Mar de Sangue):** "ilha" que é na verdade carne/coral corrompido, pulsante, viva; endgame, recursos abissais únicos, horror.

### 11.3 Ilhas-Âncora Nomeadas (exemplos feitos à mão)
- **Ilhota do Coco Torto** (Mar Inicial): tutorial-suave, um náufrago amigável, primeiro cartaz.
- **Porto Maré-Mansa** (Costas Medievais): primeira grande vila, hub inicial de comércio e missões.
- **Enseada da Âncora Partida** (Mar dos Corsários): covil pirata, base da capitã Mira das Marés.
- **Forte Sal-e-Ferro** (Rota da Marinha): quartel-general regional da Marinha.
- **Ilha das Mil Gaivotas** (Arquipélago Verde): penhascos, ovos raros, farol antigo.
- **Caldeira Negra** (ilha vulcânica): obsidiana, forja natural, ferreira lendária.
- **Sussurros** (ilha amaldiçoada, Mar Cinzento): vila desaparecida, mistério da névoa.
- **O Altar Afogado** (ilha com ruínas): entrada para a cidade submersa; base do Culto.
- **Coração Rubro** (Mar de Sangue): ilha orgânica pulsante, guarida da entidade final.

### 11.4 Exploração e Recompensa
- **Escaneável à distância** pela luneta: fumaça (habitação), destroços na praia, aves (vida), estruturas.
- **Recompensa em camadas:** superfície (recursos fáceis) → interior/cavernas (minério, ervas, perigo) → segredo (tesouro, lore, esquema raro).
- **Marcos memoráveis:** cada ilha-âncora tem um "postal" (uma vista/estrutura icônica) para fixar a memória do jogador.

### 11.5 Geração Semi-Procedural (regras)
Ilhas menores são montadas por um sistema de biomas + templates: escolhe bioma pela região/estação, popula recursos/fauna por tabelas ponderadas, adiciona 0–2 pontos de interesse (destroço, caverna, acampamento, ruína menor), define microclima e paisagem sonora. Uma **seed do mundo** garante que o oceano do jogador seja consistente entre sessões (persistência).

---

## 12. SISTEMA DE VILAS

As vilas são o pulso humano do jogo: quentes, vivas, medievais e costeiras. Elas contrastam com a solidão do mar e oferecem comércio, missões, descanso e história.

### 12.1 Estrutura Física
- **Docas e Estaleiro:** atracar, reparar, comprar upgrades de casco, guardar barco.
- **Taverna:** comida quente, bebida, boatos, contratação de tripulação, jogos, brigas, música. Coração social da vila.
- **Ferreiro:** armas, ferramentas, reparos de metal, esquemas.
- **Mercado/Praça:** bancas de comida, água, panos, recursos; preços variáveis por região.
- **Torre de Vigia / Muralhas:** guardas, defesa, ponto de vista.
- **Igreja/Templo do Mar:** cura, bênçãos (buffs), lore, missões religiosas, o culto oficial "bom" que teme a Maré Rubra.
- **Poço / Fonte:** água doce grátis (recurso comunitário).
- **Currais e Hortas:** galinhas, cabras, plantações — comércio de comida.
- **Oficinas:** carpinteiro, veleiro, cordoeiro — serviços e materiais.
- **Casas:** madeira e pedra, telhados de sapê/ardósia, chaminés fumegando, lanternas à noite.
- **Mural de Contratos** e **paredes com Cartazes de Procurado** (ver 13).

### 12.2 Vida na Vila (NPCs de Ambiente)
Pescadores remendando redes, crianças correndo e brincando, marinheiros bêbados cantando, mercadores apregoando, guardas patrulhando, mensageiros correndo, contrabandistas sussurrando em becos, um velho contando histórias do mar, um sino tocando as horas. As vilas têm **rotina dia/noite**: mercado de dia, taverna à noite, portões fechando ao anoitecer.

### 12.3 Serviços e Interação
- **Comércio:** comprar/vender com preços regionais, negociação, contrabando (itens ilegais só em becos/mercado negro).
- **Missões:** do mural, de NPCs, da taverna (ver Seções 29–30).
- **Boatos:** conversas dão pistas de tesouros, piratas, tempestades, e do Mar de Sangue. Sistema de "rumores" que alimenta a exploração.
- **Descanso:** dormir na estalagem (seguro, sem risco de mar), curar-se, salvar.
- **Reputação local:** cada vila lembra do jogador (ajudou? roubou? trouxe segurança ou piratas atrás de si?).

### 12.4 Vilas Vivas e Reativas
- Uma vila ameaçada por piratas pede ajuda; se ignorada, pode ser **saqueada/queimada** (estado persistente).
- Uma vila salva prospera e recompensa (descontos, presentes, aliados).
- Escassez sazonal muda estoques e preços (inverno = comida cara).
- Eventos: festival de pesca, surto de doença, chegada de um navio mercante raro com itens exóticos.

### 12.5 Vilas por Facção
Vilarejos Livres (neutros, comerciais), portos da Marinha (ordeiros, vigiados), covis piratas (perigosos, mercado negro), aldeias isoladas dos Povos das Ilhas Selvagens (culturas próprias, hostis ou amigáveis conforme ações). O tipo de vila define tom, música, arquitetura e regras sociais.

---

## 13. SISTEMA DE CARTAZES DE PROCURADO

Um dos sistemas de identidade do jogo, herdando a fantasia de "caçada de recompensas" e transformando-a em pilar diegético. Cartazes de papel envelhecido pregados em murais de vilas, tavernas e fortes.

### 13.1 Anatomia de um Cartaz
Cada cartaz é um objeto interativo (o jogador chega perto, lê, pode arrancar e guardar):
- **Nome / Alcunha** do procurado.
- **Retrato** envelhecido (arte de xilogravura desbotada; pode ser impreciso — "visto pela última vez de barba").
- **Crime(s).**
- **Recompensa** (em moedas, escalando com perigo).
- **Última Localização Conhecida** (região/ilha — dá pista de onde caçar).
- **Nível de Perigo** (estrelas/crânios).
- **Símbolo da Facção** (a que grupo pertence).
- **Vivo ou Morto** (afeta como você deve capturá-lo e a recompensa).
- **Observações / Rumores** (dicas táticas: "usa arpões", "foge em tempestades", "não vá sozinho").

### 13.2 Loop de Caça-Recompensa
1. Ler cartaz → aceitar o alvo (registra no Diário).
2. Investigar última localização; seguir pistas/rumores em tavernas.
3. Rastrear e encontrar o alvo (evento no mar ou covil em ilha).
4. Enfrentar: capturar vivo (mais difícil, mais recompensa, escolha moral) ou matar.
5. Levar prova (o próprio alvo capturado, ou um item-troféu) a um posto da Marinha/vila.
6. Receber recompensa + reputação (sobe com Marinha/Vilas, desce com Piratas).

### 13.3 O Jogador nos Cartazes (reputação reversa)
Se o jogador comete crimes (roubar barcos, atacar civis, contrabando, pirataria), **seu próprio rosto** aparece em cartazes espalhados pelo mundo, com recompensa crescente. Consequências:
- Caçadores de recompensa (NPCs) passam a persegui-lo.
- A Marinha o ataca à vista em certas regiões.
- Vilas podem recusá-lo ou dedurá-lo.
- Ele pode **arrancar seus próprios cartazes** (reduz um pouco a exposição), subornar autoridades, ou "morrer oficialmente" (forjar a própria morte para zerar a recompensa — linha de missão).
- Alta recompensa também traz **notoriedade/prestígio** com piratas e o Culto.

### 13.4 Exemplos de Cartazes (alvos nomeados)
- **"Barba-de-Ferro, o Saqueador de Docas"** — Crime: pilhagem de portos. Recompensa média. Perigo ★★☆. Última vez: Mar dos Corsários. Obs.: "Ataca ao amanhecer; tem tripulação numerosa."
- **"Mira das Marés, a Afundadora"** — Capitã pirata que afunda navios da Marinha. Recompensa altíssima. Perigo ★★★★☆. Carismática, temida e respeitada. (Também recrutável/aliável — ver NPCs.)
- **"O Açougueiro do Arquipélago Cinzento"** — Crime: massacres em vilas de névoa. Perigo ★★★★. Obs.: "Caça na neblina. Não confie no silêncio."
- **"Jonas Sem-Bandeira, o Ladrão de Barcos"** — Crime: furto de embarcações. Recompensa baixa mas escorregadio. Obs.: "Finge ser náufrago. É uma armadilha."
- **"A Sereia de Véu Negro"** — Não é humana. "Recompensa" oferecida pelo Culto ou pela Marinha desesperada. Perigo ★★★★★. Obs.: "NÃO se aproxime do canto. Tape os ouvidos. Volte."
- **"Corvina, a Contrabandista de Cristal"** — Crime: tráfico de cristal marinho e sangue abissal. Perigo ★★★. Ligada ao Culto.
- **"Almirante Renegado Halsen"** — Ex-Marinha que se voltou contra a Coroa. Perigo ★★★★★. Chefe pirata de alto nível.

### 13.5 Cartazes como Narrativa Ambiental
Novos cartazes aparecem conforme eventos do mundo (um pirata sobe de nível após saques; o rosto do jogador surge após um crime). Cartazes antigos amarelam e são cobertos por novos. O mural conta a história política viva da região.

---
## 14. SISTEMA DE FACÇÕES

O oceano é politicamente vivo. Oito facções com agendas, territórios e reações próprias. Cada uma mantém um **medidor de reputação** independente (ver Seção 17), e muitas estão em conflito entre si — agradar uma pode irritar outra.

### 14.1 Vilarejos Livres — *Os Filhos da Costa*
- **Natureza:** neutros, comerciais, pacíficos. A "gente comum" do mar.
- **Oferecem:** comida, água, ferramentas, boatos, missões de ajuda (defesa, entrega, resgate), tripulação civil.
- **Querem:** proteção contra piratas, comércio justo, notícias.
- **Se irritam com:** roubo, violência contra civis, trazer perigo para a vila.

### 14.2 A Marinha da Coroa Salgada — *A Lei sobre as Águas*
- **Natureza:** força de ordem. Pacífica com cidadãos honestos, implacável com criminosos.
- **Oferecem:** recompensas por piratas, proteção de rotas, missões de escolta/patrulha, acesso a fortes e a alguns equipamentos de lei.
- **Querem:** ordem, fim da pirataria, controle do contrabando, e — em segredo — **conter o conhecimento sobre o Mar de Sangue** (encobrem desaparecimentos).
- **Se irritam com:** pirataria, contrabando, roubo de navios da Marinha, agressão a inocentes. Detalhes na Seção 16.

### 14.3 Os Corsários da Âncora Partida — *A Irmandade Livre*
- **Natureza:** confederação frouxa de piratas. Nem todos aliados entre si; muitos rivais.
- **Oferecem:** mercado negro, missões de saque/contrabando, tripulação bruta, acesso a covis, esquemas ilegais, o caminho da lenda pirata.
- **Querem:** ouro, liberdade, respeito, e alguns buscam relíquias e o próprio Mar de Sangue por ganância.
- **Se irritam com:** trabalhar para a Marinha, trair a irmandade, caçar piratas por recompensa.

### 14.4 A Guilda dos Mercadores — *A Rede das Correntes*
- **Natureza:** rede comercial neutra e rica que atravessa todas as regiões em comboios.
- **Oferecem:** melhores preços, contratos de escolta e transporte, mapas comerciais, itens raros importados, um "passe de comércio".
- **Querem:** rotas seguras, lucro, discrição.
- **Se irritam com:** pirataria contra comboios, quebra de contrato.

### 14.5 Os Caçadores de Leviatãs — *A Ordem do Arpão*
- **Natureza:** ordem especializada em criaturas marinhas; parte guilda, parte seita de guerreiros.
- **Oferecem:** equipamento de mergulho raro, arpões pesados, esquemas anti-criatura, missões de caça épica, conhecimento sobre o abismo.
- **Querem:** troféus (dentes, escamas, óleo), glória, e provar-se contra os leviatãs; alguns querem caçar a entidade final.
- **Se irritam com:** desperdício/covardia, aliar-se ao Culto (que "adora o que deveria ser caçado").

### 14.6 O Culto da Maré Rubra — *Os Que Sangram pelo Mar*
- **Natureza:** seita misteriosa e fanática que adora o Mar de Sangue e crê que o oceano deve devorar o mundo para "renová-lo".
- **Oferecem:** conhecimento proibido, mapas para o Mar de Sangue, rituais que dão poder (com custo terrível), pactos, acesso a recursos abissais.
- **Querem:** abrir/alargar a Fenda do Mar de Sangue, "alimentar" a maré, converter ou sacrificar.
- **Se irritam com:** destruir seus altares, salvar vilas da maré, matar a entidade que adoram.
- **Moralmente cinza:** aliar-se dá poder de endgame, mas caminha para finais sombrios.

### 14.7 Os Povos das Ilhas Selvagens — *Os Sem-Mar-Aberto*
- **Natureza:** comunidades isoladas com culturas próprias, que raramente deixam suas ilhas.
- **Oferecem:** ervas e receitas únicas, animais domesticáveis raros, conhecimento ancestral das criaturas, aliança tribal.
- **Querem:** ser deixados em paz, respeito a seus costumes e territórios; alguns têm rixas antigas com a Marinha ou com piratas.
- **Reação:** amigáveis ou hostis conforme as ações do jogador (respeitar tabus, presentear, ajudar vs. saquear).

### 14.8 As Sereias Abissais — *As Vozes do Fundo*
- **Natureza:** predadoras inteligentes, monstruosas e manipuladoras. NÃO são humanas belas — são horrores que usam beleza como isca.
- **"Oferecem":** promessas, informação verdadeira misturada a mentiras, poder — sempre uma armadilha. Uma delas (ver NPCs) tenta manipular o jogador ao longo do jogo.
- **Querem:** atrair, devorar, servir à maré. São o rosto do horror do endgame.
- **Reação:** hostis por natureza; "reputação" com elas é uma corda bamba de negociação com um predador.

### 14.9 Interações Entre Facções (a teia)
- Marinha ⚔ Piratas ⚔ (o eixo central do conflito).
- Marinha ⚔ Culto (a Marinha teme e caça o Culto secretamente).
- Caçadores de Leviatãs ⚔ Culto (guerra ideológica).
- Guilda ↔ todos (comercia com quem paga, mas odeia quem rouba comboios).
- Sereias/Culto ↔ aliados espirituais; ambos ligados à Maré Rubra.
- O jogador navega essa teia: cada aliança tem custo. **Não dá para agradar a todos.**

---

## 15. SISTEMA DE PIRATAS

Os piratas são a ameaça humana recorrente do mar aberto. A meta de design: que **nenhum encontro pirata seja igual**, através de arquétipos de comportamento.

### 15.1 Arquétipos de Comportamento
- **O Abutre:** ataca imediatamente à vista, agressivo, busca o kill rápido.
- **O Perseguidor:** segue de longe, testa a vítima, ataca quando ela parece fraca ou distraída (pescando, em terra).
- **O Lobo em Pele de Cordeiro:** finge ser mercador/náufrago; aproxima-se pacífico e ataca de surpresa (o "tesouro flutuante" que é armadilha).
- **O Cobrador:** exige tributo (carga/ouro) sob ameaça; pagar evita luta, recusar inicia combate.
- **O Fugitivo:** está fugindo da Marinha; pode ignorar o jogador, ou pedir ajuda/esconderijo em troca de recompensa.
- **O Rival:** piratas que lutam entre si — o jogador pode assistir, intervir por um lado, ou pilhar os dois.
- **O Abordador:** especialista em chegar junto, jogar ganchos e invadir o convés para combate corpo a corpo.
- **O Artilheiro:** mantém distância e martela com canhões.
- **O Arpoador:** usa arpões para **prender e puxar** o barco do jogador, impedindo a fuga.
- **O Bombardeiro:** arremessa barris explosivos e bombas de fumaça.
- **O Oportunista de Tempestade:** ataca **durante tempestades**, quando a vítima está sobrecarregada com sobrevivência — o mais perigoso e assustador.

### 15.2 Estrutura de um Bando Pirata
- **Capitão** (com nome, personalidade, às vezes um cartaz), **imediato**, **artilheiros**, **abordadores**, **grumetes**. Barcos variam de escaler a galeão conforme o nível do bando.
- **Frotas:** em regiões perigosas, piratas se agrupam em frotas que **bloqueiam rotas** (evento) — exigem fuga esperta, negociação ou batalha épica.

### 15.3 Combate e Consequência Pirata
- Vencer: pilhar carga, roubar o barco (se melhor que o seu), capturar o capitão (recompensa), recrutar sobreviventes (ex-piratas), ganhar reputação com Marinha/Vilas.
- Perder: barco pilhado (perde carga, não tudo), possível captura (evento de fuga da prisão pirata), afundamento (respawn em destroço/vila com penalidade — nunca perda total permanente no modo padrão).
- **Rendição:** o jogador pode se render (perde carga, mantém vida/barco) ou aceitar rendição inimiga (pilhar sem matar — afeta reputação/moralidade).

### 15.4 Escalada Regional
Mar Inicial: pirata solitário fraco, quase tutorial. Mar dos Corsários: bandos organizados, arquétipos completos, frotas. Regiões profundas: piratas veteranos e desesperados que ousam onde outros não vão. O Culto tem seus próprios "piratas fanáticos".

---

## 16. SISTEMA DA MARINHA

A Marinha da Coroa Salgada é a força de lei — um contraponto aos piratas e um sistema de consequência para os crimes do jogador. Justa por padrão, terrível quando provocada.

### 16.1 Composição da Frota
- **Escaleres de Patrulha:** pequenos, rápidos, patrulham rotas e inspecionam.
- **Fragatas:** o cavalo de batalha; bem armadas, tripulação disciplinada.
- **Navios de Guerra (Naus de Linha):** poder de fogo pesado; aparecem contra grandes ameaças e no endgame.
- **Comboios de Escolta:** protegem mercadores da Guilda.
- **Capitães nomeados** e o **Almirantado** (chefes de facção; um deles é aliado potencial, outro é obstáculo).
- **Postos e Fortes** em ilhas: entrega de recompensas, lei, prisão, inspeção, alguns equipamentos exclusivos.

### 16.2 O Sistema de Lei
- **Inspeção de Carga:** patrulhas podem mandar parar e revistar. Carga ilegal (contrabando, sangue abissal, relíquias roubadas, escravos) = confisco + multa + queda de reputação, ou combate se resistir/fugir.
- **Crimes e Reação:**
  - Contrabando → multa/confisco, "ficha".
  - Roubar barco → hostilidade, cartaz do jogador.
  - Atacar civis/vilas → hostilidade forte, caçada.
  - Roubar navio da Marinha → **hostilidade máxima**, patrulhas de caça dedicadas.
  - Pirataria → cartaz + recompensa crescente sobre a cabeça do jogador.
- **Níveis de Procurado (Heat):** de "Cidadão Modelo" a "Inimigo Público da Coroa", escalando a resposta (de aviso a naus de guerra caçando você).

### 16.3 Reação Graduada
1. **Aviso** (patrulha manda parar).
2. **Inspeção/Multa.**
3. **Perseguição** (se fugir/resistir).
4. **Caçada Ativa** (patrulhas procuram o jogador na região).
5. **Frota de Caça** (endgame do crime: navios de guerra dedicados).

### 16.4 O Lado Honesto (recompensas de ser aliado)
- Entregar piratas capturados → ouro + reputação + patente honorária.
- Missões de escolta, patrulha, defesa de vila → progressão na Marinha.
- Alta reputação → acesso a **equipamento militar** (canhões melhores, blindagem, mosquetes de linha), apoio em batalha (uma patrulha aliada pode socorrer o jogador), e uma rota de final ("Almirante").
- **Perdão:** o jogador criminoso pode buscar redenção (pagar dívidas, entregar piratas maiores, missões de expiação) e limpar a ficha.

### 16.5 A Sombra da Marinha
A Marinha **esconde a verdade sobre o Mar de Sangue**. Encobre desaparecimentos de frotas inteiras, sela mapas, silencia sobreviventes. Uma linha de missão revela essa conspiração e força o jogador a escolher entre a lei confortável e a verdade perigosa.

---

## 17. SISTEMA DE REPUTAÇÃO

A reputação transforma ações em identidade social persistente. Não há "bom" ou "mau" absoluto — há **relações** com cada facção e uma **fama** geral.

### 17.1 Medidores por Facção
Cada facção tem uma barra de -100 (inimigo mortal) a +100 (aliado leal), com faixas: Hostil / Desconfiado / Neutro / Amistoso / Aliado / Campeão. A reputação define preços, acesso, reações, missões disponíveis e apoio em combate.

### 17.2 Títulos de Fama Geral (a "lenda" do jogador)
Um rótulo público que evolui e é reconhecido por NPCs:
- **Sobrevivente Desconhecido** (início).
- **Pescador Confiável.**
- **Comerciante Respeitado.**
- **Caçador de Piratas.**
- **Criminoso Procurado.**
- **Pirata Temido.**
- **Aliado da Marinha / Corsário da Coroa.**
- **Inimigo Público.**
- **Explorador Abissal.**
- **Lenda do Mar de Sangue** (topo: quem foi ao vermelho e voltou).

### 17.3 Ações e Consequências (matriz)
- **Roubar barco:** −Marinha, −Vila, +Pirata, +Heat, cartaz do jogador.
- **Ajudar/salvar vila:** +Vila, +Marinha, boatos positivos, descontos.
- **Afundar piratas:** +Marinha, +Vila, +Caçadores, −Piratas.
- **Atacar civis:** −−Vila, −−Marinha, caçada.
- **Contrabandear:** +Piratas/+Mercado Negro, −Marinha se pego.
- **Salvar náufragos:** +Vila, +tripulação potencial, karma de eventos.
- **Fugir da Marinha:** +Heat, +notoriedade pirata.
- **Matar criatura lendária:** +Caçadores, +fama, boatos, troféus.
- **Pacto com o Culto:** +Culto, poder, −Marinha/−Caçadores, rota de final sombrio.
- **Destruir altar do Culto:** −Culto (caçada fanática), +Marinha/+Caçadores.

### 17.4 Reputação Reativa do Mundo
Preços, saudações, missões, quem te ataca ou te ajuda, se uma vila abre os portões ou toca o sino de alarme — tudo lê a reputação. A fama precede o jogador: entrar num porto como "Lenda do Mar de Sangue" faz a taverna silenciar.

---
## 18. SISTEMA DE COMBATE (CORPO A CORPO)

Combate visceral e situacional, marcado pelo ambiente (convés molhado, balanço do barco, chuva). Não é um hack-and-slash rápido; é peso, timing e risco.

### 18.1 Fundamentos
- **Ataque leve** (rápido, encadeável) e **ataque pesado/carregado** (lento, dano alto, quebra guarda).
- **Bloqueio** (com arma/escudo; gasta stamina, pode ser quebrado).
- **Parry** (bloqueio no timing exato → desequilibra o inimigo, abre execução).
- **Esquiva/rolamento** (i-frames curtos; gasta stamina; arriscado no convés molhado).
- **Stamina** governa tudo: atacar, bloquear, esquivar. Ficar sem stamina = vulnerável.
- **Postura/Equilíbrio inimigo:** golpes acumulam desequilíbrio; inimigo desequilibrado sofre execução/dano crítico.

### 18.2 O Fator Ambiental
- **Convés molhado:** risco de escorregar em esquivas/ataques carregados (chuva, ondas, sangue). Adiciona tensão única ao combate naval de abordagem.
- **Balanço do barco:** o chão se move; mira e posicionamento importam.
- **Espaço apertado:** abordagens são caóticas, corpo a corpo em meio a mastros, barris, canhões — cobertura e ambiente viram armas (empurrar inimigo na água, explodir um barril de pólvora próximo).
- **Fogo e água:** incêndios no convés durante a luta; cair no mar (afogamento/predadores).

### 18.3 Tipos de Golpe por Arma (resumo; detalhes na Seção 19)
Facas (rápidas, curtas), sabres (equilibrados, com estocada e corte), machados (pesados, quebram guarda), lanças (alcance, mantêm inimigo afastado), arpões de mão (alcance + puxão). Cada classe tem moveset próprio e nicho tático.

### 18.4 Contexto: Abordagem Pirata
O clímax do corpo a corpo. Piratas jogam ganchos, cruzam pranchas, invadem o convés. O jogador (e sua tripulação) defende cada seção. Objetivos táticos: proteger o leme/mastro, empurrar invasores, incendiar o barco inimigo, capturar o capitão. Vencer uma abordagem é um dos momentos mais eufóricos do jogo.

### 18.5 Inimigos Não-Humanos em Terra
Fauna hostil (lobos, javalis, ursos, cobras) e criaturas de ilhas amaldiçoadas usam o mesmo sistema com padrões próprios (bote, mordida, investida). Ensina o jogador antes dos horrores do mar.

---

## 19. SISTEMA DE ARMAS

Arsenal medieval-fantástico dividido em brancas, de pólvora, de arremesso e navais. Todas craftáveis/melhoráveis, com qualidade e modificadores (Seção 8.5).

### 19.1 Armas Brancas
- **Faca:** rápida, fraca, sempre útil (também ferramenta). Boa para furtividade/finalização.
- **Adaga:** furtiva, alto dano por trás, baixo alcance.
- **Cutelo:** corte pesado de uma mão, brutal em abordagens, dano de sangramento.
- **Espada Curta:** equilíbrio de velocidade/alcance, versátil.
- **Sabre:** a arma-assinatura pirata; equilibrada, elegante, boa em parry e corte.
- **Machado de Abordagem:** pesado, quebra guarda e madeira (útil para cortar cordas/portas/mastros), lento.
- **Lança:** alcance superior, mantém distância, estocada; fraca em espaço apertado.
- **Arpão de Mão:** híbrido arma/ferramenta; alcance, puxão, ótimo contra criaturas semi-aquáticas; pode ser arremessado com corda para recuperar.
- **Maça/Marreta improvisada:** dano de impacto/atordoamento, boa contra blindados.

### 19.2 Armas de Arremesso
- **Facas Arremessáveis:** silenciosas, dano moderado, recuperáveis.
- **Bombas de Fumaça:** utilitário (fuga, cegar, quebrar mira inimiga).
- **Bombas Incendiárias / Barris Explosivos** (portáteis): área, incêndio, alto risco no próprio convés.
- **Arpão com corda:** prender inimigo/criatura, puxar-se para superfícies.

### 19.3 Progressão e Materiais
Da faca enferrujada inicial → aço → ligas raras → **arma abissal** (com dentes de criatura, escamas, sangue abissal). Modificadores: Afiado (+dano), Reforçado (+durabilidade), Leve (+velocidade), Serrilhado (+sangramento), Tratado (não enferruja), Abissal (dano extra contra criaturas do fundo, brilho anti-medo).

### 19.4 Durabilidade e Manutenção
Armas se desgastam; afiar (pedra de amolar), reparar (forja), ou substituir. Armas enferrujam se guardadas molhadas — incentiva manutenção e a estação de forja de bordo.

---

## 20. SISTEMA DE ARMAS DE PÓLVORA

Pólvora primitiva: poderosa, lenta e temperamental. Um sistema de alto risco/alta recompensa que define a "era" do jogo.

### 20.1 As Armas
- **Pistola de Pólvora:** um tiro, forte, imprecisa a distância, recarga lenta. A "surpresa" no início de uma briga.
- **Mosquete Antigo:** dano alto, bom alcance, recarga **muito** lenta (vulnerável após o tiro). Arma de emboscada/primeiro golpe.
- **Bacamarte (Trabuco):** dispara projéteis em cone; devastador contra grupos a curta distância (ideal em abordagens); péssimo a distância.
- **Pistola de Rotação (dupla/tripla)** — upgrade raro, mais tiros antes de recarregar.

### 20.2 Mecânicas de Pólvora (o tempero)
- **Recarga manual e demorada:** pólvora → bucha → projétil → socar → escorvar. Um ritual vulnerável; a animação importa e pode ser interrompida por dano.
- **Fumaça pós-disparo:** nuvem que atrapalha a própria visão e revela a posição (mas pode servir de cobertura improvisada).
- **Pólvora molha:** na chuva, em mergulho, no convés encharcado, a arma pode **falhar** (misfire). Manter pólvora seca (frasco de chifre, cabine coberta) é gestão real.
- **Munição craftável:** pólvora (enxofre + carvão + salitre) + projéteis (chumbo/ferro). Escassez torna cada tiro uma decisão.
- **Recuo e ruído:** o estampido atrai atenção (criaturas, patrulhas) — nem sempre você quer fazer barulho.

### 20.3 Papel no Combate
Pólvora é o "abridor" e o "finalizador", não o feijão-com-arroz. Um tiro de mosquete abre a abordagem; a pistola resolve um duelo; o bacamarte limpa o convés. Depois do tiro, é aço. Esse ritmo (bang → clang) é a assinatura do combate humano.

---

## 21. SISTEMA DE COMBATE NAVAL

O grande espetáculo: barco contra barco (contra criatura) em mar vivo, com clima e ondas como variáveis táticas.

### 21.1 Armamento de Bordo
- **Canhões (Leve/Médio):** dano ao casco/vela/módulos inimigos; recarga (limpar, pólvora, bala, socar, mirar). Balanço/vento afetam a mira.
- **Canhão Giratório (berço):** pequeno, rápido, anti-tripulação e anti-abordador.
- **Balista Naval:** projétil pesado preciso; pode disparar **arpões de corda** (prender inimigo/criatura), lanças incendiárias, ou dardos de corrente (danificar velas/mastro).
- **Barris Explosivos:** arremessados/rolados no convés inimigo durante aproximação; incêndio devastador.
- **Munição especial:** bala de corrente (corta velas/mastros), bala em cadeia, projétil incendiário, metralha (anti-pessoal).

### 21.2 Táticas
- **Uso do vento:** ganhar o "barlavento" (posição de vento favorável) para velocidade e escolha de engajamento; forçar o inimigo a bordejar.
- **Uso das ondas/tempestade:** lutar em tempestade nivela por baixo a mira mas favorece quem tem melhor casco/estabilidade; usar neblina para emboscar ou escapar.
- **Dano localizado tático:** mirar velas/mastro para imobilizar (e então abordar ou fugir), casco para afundar, convés para matar tripulação.
- **Manobra:** cruzar o "T" (passar pela proa/popa inimiga disparando toda a bordada enquanto ele não pode responder).

### 21.3 Fluxo de uma Batalha Naval
1. **Detecção** (luneta): identificar bandeira, classe, intenção.
2. **Aproximação/Posicionamento:** vento, distância, ângulo.
3. **Troca de fogo:** bordadas, recarga, reparo sob pressão, apagar incêndios.
4. **Decisão:** afundar à distância, abordar (corpo a corpo), fugir, ou negociar/render.
5. **Resolução:** pilhagem, captura, afundamento, ou fuga; consequências de reputação.

### 21.4 Gestão de Tripulação em Combate
- Tripulantes assumem postos: artilheiros (canhões), reparadores (casco), velejadores (manobra), atiradores, abordadores.
- **Moral da tripulação:** cai com dano, incêndio, medo (criaturas, Mar de Sangue); moral baixa = piora de desempenho, até pânico/motim. Sobe com vitórias, comida, rum, liderança.
- O jogador **comanda** (ordens rápidas: "recarregar!", "abordar!", "recolher velas!", "reparar o casco!").

### 21.5 Combate Naval vs. Criaturas
Contra leviatãs e monstros: arpões pesados (prender), balistas, canhões, evasão de ataques ao casco (o monstro bate por baixo/agarra com tentáculos). Introduz o horror ao combate naval e conecta com o mergulho/bestiário. É a ponte para o endgame do Mar de Sangue.

---

## 22. SISTEMA DE MERGULHO

O eixo vertical do jogo — onde a beleza e o horror moram. Progressão de profundidade = progressão de equipamento + coragem.

### 22.1 A Escada de Progressão (10 tiers)
1. **Fôlego Nu:** segurar a respiração; recifes rasos; oxigênio curto. Início.
2. **Máscara Simples:** melhor visão subaquática; um pouco mais de conforto.
3. **Pesos de Mergulho:** descer mais rápido/fundo, controle de flutuabilidade.
4. **Tanque Primitivo (bexiga de ar):** primeiro "oxigênio extra"; abre média profundidade.
5. **Sino de Mergulho:** estrutura descida do barco; bolha de ar (base avançada subaquática, reabastece fôlego).
6. **Roupa Reforçada:** proteção contra frio e leve pressão; abre o começo do escuro.
7. **Equipamento de Pressão:** resiste a camadas fundas; abre o Abismo Azul.
8. **Armadura Abissal:** resiste à pressão extrema e a ataques; abre a Fenda Negra.
9. **Lanterna Abissal:** luz que corta a escuridão total (e afeta criaturas — atrai ou afasta conforme o tipo).
10. **Equipamento de Fenda / Traje Rubro:** o ápice, para os pontos mais fundos e para incursões submarinas ligadas ao Mar de Sangue.

### 22.2 Perigos do Mergulho
- **Oxigênio** (contagem implícita; gerenciar bolhas de ar, sino, tanques).
- **Pressão** (dano se exceder o tier de equipamento).
- **Frio** (profundidade e regiões geladas drenam temperatura/oxigênio).
- **Escuridão** (sem luz, você é cego; a luz atrai atenção).
- **Correntes** (empurram, prendem, arrastam para fendas).
- **Ficar preso** (naufrágios/ruínas: destroços colapsam, portas fecham, algas prendem).
- **Criaturas** (de peixes territoriais a predadores que caçam pela luz/som).
- **Alucinações no abismo** (Tensão alta: falsas saídas, vultos, vozes).
- **Sons gigantes ao longe** (o telegrafar do horror: algo enorme, ainda não visto).

### 22.3 Loop de Mergulho
Ancorar/usar estação de mergulho → equipar → descer gerenciando ar/pressão/luz → coletar (pérolas, coral, minério subaquático, escamas, relíquias, sangue abissal) / explorar ruína / caçar → retornar antes do ar/coragem acabar → processar o espólio no barco. A tensão do "consigo voltar a tempo?" é o núcleo.

### 22.4 O que se Ganha Mergulhando
Recursos exclusivos (pérolas, coral, cristal marinho, sangue abissal, metal abissal), relíquias (valor + lore + esquemas), fragmentos de mapa (inclusive para o Mar de Sangue), acesso a ruínas e a segredos que a superfície não dá. Mergulhar é obrigatório para o endgame.

### 22.5 Ligação com o Barco
O barco é a base do mergulho: âncora (fixar), estação/sino de mergulho (entrada segura + ar), guindaste (içar tesouro pesado), lanterna abissal de bordo (iluminar de cima), e a segurança de saber que sua casa flutua logo acima — até o momento em que algo grande passa entre você e ela.

---
## 23. SISTEMA DE CRIATURAS

As criaturas são organizadas por **profundidade** (que é o eixo de horror) e por **comportamento** (passiva, territorial, predadora, colossal). A regra de ouro: **a raso é vida; ao fundo é ameaça; no abismo é terror.**

### 23.1 Comportamentos-Base
- **Passiva:** ignora o jogador (peixes de cardume, tartarugas); recurso, não perigo.
- **Fugidia:** foge se aproximada; caça exige furtividade/arpão.
- **Territorial:** ataca se invadida (moreia, caranguejo gigante); previsível.
- **Predadora:** caça ativamente por som/luz/sangue (tubarões, lulas); exige evasão/combate.
- **Emboscadora:** espreita e ataca de surpresa (peixe-armadilha, tentáculos).
- **Colossal:** leviatãs e entidades; eventos/chefes; mudam o jogo quando presentes.
- **Manipuladora:** sereias; usam ilusão/som para atrair (o horror inteligente).

### 23.2 Sistemas de Percepção das Criaturas
- **Luz:** sua lanterna atrai predadores das trevas (e afasta alguns tímidos). Gestão de luz é sobrevivência no fundo.
- **Som:** motor, canhão, tiro, batida de casco atraem. Mover-se em silêncio (vela recolhida, âncora, remo suave) esconde.
- **Sangue/isca:** ferir-se ou soltar isca atrai predadores (usável como tática — atrair um monstro para outro).
- **Vibração/vulto:** algumas criaturas sentem movimento; ficar imóvel ("segurar a respiração") pode salvar.

### 23.3 Interação Ecológica
As criaturas interagem entre si (predador-presa): um cardume atrai tubarões que atraem algo maior. O jogador pode explorar a cadeia (atrair um predador para longe, deixar dois monstros brigarem, seguir aves para achar peixe). O oceano parece um ecossistema, não um spawner.

### 23.4 Criaturas Domesticáveis/Companheiras (leve)
Alguns animais de ilha (papagaio de estimação — vigia/companhia; cabra/galinha — comida contínua; um filhote de fera raro) e criaturas marinhas específicas (uma raia que segue o barco) podem ser adotados, dando pequenos bônus e vínculo emocional. Nada de "montarias mágicas" — é sutil e temático.

---

## 24. BESTIÁRIO COMPLETO

Divisão por zona de profundidade. Nomes próprios reforçam identidade. (Chefes têm seção própria, 46–49.)

### 24.1 ÁGUAS RASAS (o mundo seguro e belo)
- **Sardinha-de-prata:** cardume, comida básica, isca; atrai predadores maiores.
- **Peixe-arco-íris (Coralino):** colorido, comida, valor decorativo/comércio.
- **Caranguejo-da-praia:** comida, casca (material), pinça (isca/ferramenta menor).
- **Tartaruga-do-sol:** passiva, casco (escudo/material), ovos (comida); matá-la afeta karma de ilhas.
- **Arraia-manta-pálida:** graciosa, geralmente passiva; ferrão (arma/veneno leve) se ameaçada.
- **Água-viva-lanterna:** passiva mas urticante (queimadura/veneno leve ao toque); brilha à noite; usada em alquimia (luz).
- **Enguia-de-recife:** pequena, territorial em fendas; carne, pele.
- **Tubarão-jovem (Dente-novo):** predador fraco, ensina o medo sem matar; barbatana/dente (material).
- **Peixe-lua tímido:** grande, passivo, muita carne; foge; recurso valioso e pacífico.
- **Cavalo-marinho dourado (raro):** colecionável/alquimia, valor alto.

### 24.2 MÉDIA PROFUNDIDADE (o começo da ameaça)
- **Tubarão-cinza (Corta-maré):** predador real, ataca nadadores; couro, dentes, óleo.
- **Enguia-elétrica-abissal:** choque (atordoa, dano), perigosa em cardume; órgão elétrico (material de craft — energizar cristais).
- **Polvo-das-fendas:** inteligente, agarra, esguicha tinta (cega), foge; tinta (tinta/alquimia), carne.
- **Barracuda-flecha:** rápida, em cardume, morde e recua; dentes, carne.
- **Moréia-gigante:** territorial em cavernas/naufrágios, bote surpresa; couro grosso, carne, dente.
- **Caranguejo-gigante (Quebra-casco):** blindado, pinças perigosas, guarda tesouros/cavernas; carapaça (blindagem), muita carne.
- **Cardume-denso (Prateado-em-massa):** cortina viva que esconde predadores; recurso e perigo (algo pode estar no meio).
- **Água-viva-real (Coroa-flutuante):** grande, urticante forte, à deriva em enxame; veneno/luz.
- **Peixe-pedra oculto:** camuflado no fundo, veneno grave ao pisar; emboscada estática.
- **Foca-do-mar-cinzento:** semi-hostil, curiosa, em colônias; couro, gordura (óleo/combustível).

### 24.3 PROFUNDIDADE ESCURA (a luz morre)
- **Peixe-cego-das-trevas:** caça por vibração; atacar sem luz; carne fosforescente (comida que brilha).
- **Enguia-colossal (Serpe-de-breu):** longa, emboscada das fendas, engole; couro raro, dente grande.
- **Lula-predatória (Garra-de-tinta):** tentáculos, puxa para o escuro, olhos enormes; tinta rara, cartilagem.
- **Peixe-lanterna (Isca-viva):** a luz é armadilha — o corpo é um predador maior escondido atrás da "isca". Ensina desconfiança da luz.
- **Verme-marinho-tubular:** colônias em fontes hidrotermais; filtra minerais raros; passivo mas frágil (não danificar o hábitat = recurso renovável).
- **Criatura-transparente (Véu-de-vidro):** quase invisível, só delatada por reflexo/movimento; toque paralisante; alquimia rara.
- **Predador-que-segue-a-luz (Faminto-pálido):** persegue qualquer fonte de luz; obriga a apagar a lanterna e mergulhar no escuro (terror puro).
- **Imitador-de-som (Eco-falso):** reproduz sons conhecidos (voz de tripulante, sino, canto) para atrair; horror psicológico.
- **Anêmona-devoradora gigante:** armadilha estática de tentáculos num campo; navegação cuidadosa.

### 24.4 ABISMO E ALÉM (o terror)
- **Leviatã-menor (Roedor-de-casco):** ataca o barco por baixo, morde a quilha; evento assustador; sangue/escama/dente abissal.
- **O Bloop (nomeado; ver Chefes Abissais):** som que precede o pavor; presença colossal.
- **Peixe-colossal (Boca-do-fundo):** boca do tamanho do barco; engole embarcações pequenas; chefe.
- **Serpente-marinha (Náglfar, a Que-Enrola):** enrosca e esmaga o casco; combate naval de terror.
- **Sereia monstruosa (ver 24.5):** predadora inteligente.
- **Entidade antiga (ver 24.6 e Chefes):** o topo do horror.
- **Bate-casco (Punho-do-abismo):** algo que só golpeia o fundo do barco à noite/tempestade, nunca totalmente visto.
- **Olhos-no-escuro:** pares de olhos gigantes que aparecem, observam, e somem — presságio, medo, nem sempre atacam (o terror do "e se").
- **Tentáculos-emergentes:** braços que sobem do breu para agarrar convés/nadador; parte de encontros maiores.
- **Monstro-de-tempestade (Trovão-submerso):** só emerge durante tempestades elétricas; caça os corajosos/tolos.

### 24.5 AS SEREIAS ABISSAIS (o horror inteligente)
- **Natureza:** predadoras de forma parcialmente humana e monstruosa — belas à distância/no canto, horríveis de perto (mandíbulas duplas, olhos sem fundo, membros errados).
- **Canto (mecânica central):** afeta o **medidor de Tensão** e pode **atrair o barco** (leme puxa sozinho), distorcer a tela, mascarar perigo, plantar alucinações. Contramedidas: **lanterna anti-sereia**, **revestimento anti-sereia**, tapar ouvidos (cera — reduz também sons úteis), rum corajoso, e simplesmente **não escutar** (recolher velas e sair a remo em silêncio).
- **Tipos:** *Sereia-isca* (jovem, atrai), *Sereia-caçadora* (ataca o convés/nadadores), *Sereia-corista* (em grupo, canto ampliado), e **A Sereia de Véu Negro** (nomeada, quase-chefe, manipuladora — ver NPCs/Chefes).
- **Espólio:** escama de sereia (anti-medo/alquimia), voz cristalizada (item lendário), lágrima abissal.

### 24.6 ENTIDADES ANTIGAS (mito vivo)
Seres do fundo do Mar de Sangue, entre criatura e divindade. Não são "chefes de HP" comuns: são eventos de horror com fases, fraquezas rituais e presença que altera clima/mar. Detalhadas nos Chefes Abissais (Seção 49). A principal: **A Coisa que Sangra o Mar** (nome-título; a lore dá vários nomes cultuais).

### 24.7 Ficha Padrão de Bestiário (template de produção)
Cada criatura no jogo terá: nome/alcunha, zona, comportamento, percepção (luz/som/vibração), padrão de ataque, fraqueza, espólio (materiais/comida), valor de troféu, entrada de lore no Diário (preenchida ao encontrar/estudar), e nível de Tensão que provoca. Esse template garante consistência e "colecionabilidade" do bestiário.

---

## 25. SISTEMA DO MAR DE SANGUE

O endgame lendário. Um lugar, uma prova e um clímax. Deve ser **sussurrado antes de ser visto, temido antes de ser enfrentado, e inesquecível ao ser alcançado.**

### 25.1 O que é o Mar de Sangue
Uma região oceânica onde a água é vermelha-viva e densa, o céu escurece mesmo de dia, o vento carrega vozes, e o próprio mar parece consciente e faminto. A lore o trata como uma ferida no mundo — uma fenda por onde algo antigo sangra para dentro do oceano. Fisicamente é uma zona rara, acessível só com preparo e um mapa decifrado; tematicamente é a materialização de todo o horror do jogo.

### 25.2 Características Ambientais
- Água vermelha densa (reduz velocidade; "pesa").
- Céu escuro perpétuo, névoa rubra, luz coada e errada.
- Ondas pesadas e vermelhas (Seção 9.3).
- Cantos distantes, vozes no vento, ossos flutuando, destroços antigos de frotas inteiras.
- Chuva vermelha (mancha velas/mapa; ácida para cascos não tratados).
- Relâmpagos escarlates.
- Peixes deformados, ilhas orgânicas/corrompidas pulsantes.
- **Bússola falha**, **mapa se mancha/rasga**, tripulação entra em pânico.
- Visões (alucinações fortes): entes queridos, saídas falsas, o barco parecendo afundar quando não está.

### 25.3 Requisitos para Sobreviver (o "portão de preparo")
O jogo comunica claramente que entrar despreparado é suicídio. Requisitos (checklist diegético):
- **Casco reforçado com metal abissal** (resiste à água ácida e aos golpes).
- **Velas de tecido tratado** (não apodrecem na chuva vermelha).
- **Lanternas anti-sereia** e **revestimento anti-sereia** (contra o canto).
- **Sino de Ruptura** (afasta criaturas menores).
- **Arpões pesados** e **canhões preparados** (munição abissal).
- **Estoque alto de comida e água** (não há reabastecimento lá dentro).
- **Tripulação treinada e leal** (moral alta resiste ao pânico; tripulação fraca desmorona/amotina).
- **Mapa de Sangue / Bússola Rubra** (navegar onde instrumentos comuns falham).
- **Proteção contra o canto** (itens/tinturas anti-medo, cera, rum corajoso).
- **Rota de fuga planejada** (marcar o ponto de entrada; o Mar de Sangue tenta te desorientar).

### 25.4 Se o Jogador Entra Despreparado (o "aviso brutal")
Sequência escalonada, projetada para assustar e ensinar, não para trollar:
1. Sereias começam a cantar; a Tensão dispara.
2. A tela distorce; cores sangram; sons ficam errados.
3. O barco perde velocidade (água densa); o leme resiste.
4. Criaturas menores começam a bater no casco (sino de ruptura evitaria).
5. Sombras gigantes deslizam sob o barco.
6. A tripulação entra em pânico/ameaça amotinar.
7. Uma **entidade emerge** — se o jogador não fugir, ela destrói tudo.
O jogo **telegrafa** cada estágio, dando janelas de fuga. A mensagem é inequívoca: *"Você chegou ao endgame cedo demais. Volte mais forte."* Sobreviver a uma entrada precoce e escapar é, por si só, uma história de taverna.

### 25.5 Estrutura de Progressão Dentro do Mar de Sangue
- **Borda Rubra:** a entrada; horror atmosférico, criaturas menores, primeiros testes. Recompensas abissais iniciais.
- **Correntes de Sangue:** labirinto de correntes vermelhas, ilhas orgânicas, sereias-coristas, o Culto presente.
- **O Silêncio Vermelho:** zona de calmaria aterrorizante (nada se move; algo enorme está perto), leviatãs.
- **A Fenda que Sangra:** o coração; a entidade antiga; o clímax e os finais (Seção 33 e Chefes).

### 25.6 Recompensas Únicas
Metal abissal puro, sangue abissal concentrado, escamas de sereia lendárias, relíquias do mundo antigo, esquemas do ápice, lore final, e os itens/finais que definem a lenda do jogador. É o único lugar com certos recursos — a cenoura que justifica todo o preparo.

### 25.7 Por que Funciona como Endgame
Reúne **todos** os sistemas: sobrevivência no limite, o melhor barco, mergulho supremo, combate naval contra colossos, gestão de tripulação sob pânico, e o medidor de Tensão no máximo. É a graduação. Vencer o Mar de Sangue é dominar *Maré Rubra*.

---
## 26. PROGRESSÃO DO JOGADOR

Progressão em **camadas diegéticas**, não níveis abstratos. O jogador cresce em quatro trilhas paralelas que se entrelaçam.

### 26.1 As Quatro Trilhas
1. **Capacidade Física (Skills implícitas):** melhoram pelo uso — pulmão (mergulho mais longo), pernas de mar (menos enjoo), pontaria, força (carregar mais), constituição (resistir a frio/doença). Sem grind artificial: quanto mais você mergulha, melhor mergulha.
2. **Conhecimento (Receitas/Mapas/Bestiário):** o que você sabe fazer, para onde sabe ir, o que conhece do inimigo. Expande por descoberta, compra, sucata, tripulação, lore.
3. **Equipamento (Barco + Itens):** o poder tangível — casco, armas, trajes de mergulho, ferramentas. A trilha mais visível.
4. **Reputação/Influência:** quem te ajuda, quem te teme, que portas se abrem. Poder social.

### 26.2 As Camadas de Jornada (macroprogressão)
Sobrevivência básica → Craft básico → Exploração de ilhas → Barco melhor → Comércio → Combate contra piratas → Reputação → Mergulho → Exploração de ruínas → Enfrentar criaturas grandes → Escolha de facções → Mar profundo → Abismo → **Mar de Sangue** → Final múltiplo.

### 26.3 Gates de Progressão (o que trava/destrava regiões)
Cada região profunda exige uma chave de progressão real, não um "nível":
- Mar Cinzento: casco reforçado + roupa térmica.
- Abismo Azul: equipamento de pressão + lanterna abissal.
- Fenda Negra: armadura abissal + nervos (Tensão gerenciável).
- Mar de Sangue: o checklist completo da Seção 25.3.
Isso garante que **chegar** a um lugar já é uma conquista de preparo.

### 26.4 Ritmo e Curva
- **Início lento e íntimo** (horas de sobrevivência humilde).
- **Meio expansivo** (o mundo se abre; muitas escolhas; comércio e combate).
- **Fim vertical e sombrio** (foco em profundidade e horror).
- A progressão evita "muro de grind": sempre há um próximo objetivo concreto e alcançável, e a exploração recompensa mais que a repetição.

---

## 27. PROGRESSÃO DO BARCO (as 10 classes em detalhe)

Cada classe desbloqueia espaço, estabilidade, velocidade, resistência, módulos e armamento. A subida de classe acontece em **estaleiros** com recursos + esquema + ouro, ou por captura/reforma de barcos maiores.

**1. Jangada Reforçada.** Tábuas amarradas, casco fraco, mínimo espaço, remo, vela improvisada rasgada, um gancho, risco alto de virar. Suporta 1 estação simples/fogueira. *Fantasia: sobreviver.*

**2. Bote de Pesca.** Primeiro casco de verdade; mais estável; espaço para 2–3 módulos (mesa simples, barril, baú); rede e armadilha de caranguejo; vela pequena real. *Fantasia: prover.*

**3. Veleiro Leve.** Velocidade e alcance; mastro decente; mais carga; primeiro leme de verdade; suporta forja/forno pequenos. *Fantasia: viajar.*

**4. Escuna Pequena.** Equilíbrio; **primeira cabine** (abrigo, salvar, dormir); mais módulos; melhor estabilidade em ondas médias; suporte para 1 canhão giratório. *Fantasia: ter um lar.*

**5. Chalupa Armada.** **Primeiro canhão leve**; amuradas (proteção contra abordagem); depósito maior; bancada de munição. *Fantasia: revidar.*

**6. Navio Médio — "Coração de Carvalho".** Casa flutuante completa: cabine de capitão, depósito, várias estações (forja, fogão, defumador, tear), tanque de água, dois canhões, mesa de mapas, tripulação de até ~4. *Fantasia: capitanear.*

**7. Caravela de Exploração.** Feita para longas viagens e mergulho: grande autonomia, estação/sino de mergulho, guindaste, lanterna abissal, ótima navegação, casco reforçado (Mar Cinzento). *Fantasia: descobrir.*

**8. Galeão de Guerra Improvisado.** Poder de fogo: múltiplos canhões por bordada, balistas, blindagem lateral, muita tripulação, moral e comando avançados. *Fantasia: dominar.*

**9. Nau Abissal Reforçada.** Casco de metal abissal parcial, equipamento de pressão de bordo, sobrevive ao Abismo e à Fenda Negra; sino de ruptura; arpões pesados. *Fantasia: desafiar o fundo.*

**10. "A Rubra-Vigília".** A embarcação-fortaleza do endgame: casco pleno de metal abissal, velas tratadas, revestimento e lanternas anti-sereia, bússola rubra, canhões abissais, tripulação de elite. Feita para o Mar de Sangue. *Fantasia: encarar deuses.*

### 27.1 Personalização Além da Classe
Dentro de cada classe, o jogador escolhe **layout, cor/pintura, figura de proa, bandeira, tipo de vela, e ênfase** (canhoneira vs. carga vs. furtiva vs. mergulho). Dois jogadores na mesma classe têm barcos diferentes.

---

## 28. PROGRESSÃO DE EQUIPAMENTOS

A escada de gear pessoal, paralela à do barco.

### 28.1 Ferramentas
Faca enferrujada → faca de aço → multiferramenta; machado/picareta toscos → de ferro → de aço → **abissais** (colhem recursos raros mais rápido, resistem à corrosão). Melhor ferramenta = coleta mais rápida, acesso a nós de recurso de tier maior.

### 28.2 Armas
Ver Seção 19: da faca enferrujada e do arpão de mão às armas abissais e à pistola de rotação, com modificadores e qualidade.

### 28.3 Trajes / Roupas
- **Trapos** (início) → **roupa de marinheiro** (equilíbrio) → **roupa térmica** (frio) → **roupa leve** (calor) → **roupa impermeável** (chuva/umidade) → trajes de mergulho (Seção 22) → **Traje Rubro** (endgame: térmico, pressurizado, anti-medo).
- Roupas têm slots (torso, pernas, cabeça, mãos, pés) e trade-offs (calor vs. mobilidade vs. proteção).

### 28.4 Equipamento de Mergulho
A escada de 10 tiers da Seção 22.1, dos pesos e máscara à armadura abissal e lanterna abissal.

### 28.5 Utilitários e Acessórios
Bússola → bússola rubra; luneta → luneta de longo alcance; cantil → cantil reforçado → destilador de bolso; lanterna → lanterna abissal; amuletos anti-medo; frasco de pólvora seca; kit de reparo → kit avançado.

### 28.6 Filosofia de Gear
Cada peça resolve um problema de sobrevivência/exploração específico. A progressão é sentida como **"agora eu posso ir mais fundo/mais longe/mais frio"**, não como números maiores por números maiores.

---
## 29. MISSÕES PRINCIPAIS (a espinha dorsal)

A campanha principal é o fio que puxa o jogador do Mar Inicial ao Mar de Sangue, sempre opcional em ritmo (mundo aberto), mas emocionalmente irresistível. Estruturada em **Atos**.

### Ato I — *O Náufrago* (Mar Inicial / Arquipélago Verde)
- **P1. Restos de uma Vida:** sobreviver aos primeiros dias; consertar a jangada; alcançar a primeira ilha. Tutorial diegético.
- **P2. O Mapa Rasgado:** decifrar parte do mapa inicial; descobrir que ele pertenceu a um explorador que "foi longe demais". Leva a Porto Maré-Mansa.
- **P3. O Cartógrafo:** conhecer **Alaric, o Velho Cartógrafo**, que reconhece o mapa e planta a semente do mistério (a mancha vermelha, a palavra "Não").

### Ato II — *A Costa e a Lei* (Costas Medievais / Rota da Marinha)
- **P4. Primeiro Nome:** ganhar reputação (missão de escolha: caçar um pirata para a Marinha OU ajudar um contrabandista) — define o tom inicial da fama.
- **P5. A Ferreira:** conhecer **Brünn, a Ferreira de Caldeira Negra**; desbloquear metal e o caminho do casco reforçado.
- **P6. Desaparecidos:** investigar uma vila que sumiu no Mar Cinzento (**Sussurros**); primeiro contato com o horror e com o Culto.

### Ato III — *As Correntes Profundas* (Mar Cinzento / Abismo Azul)
- **P7. O Caçador de Leviatãs:** conhecer **Kael, o Arpoador**; aprender a mergulhar fundo e a caçar grande; ganhar equipamento de pressão.
- **P8. A Cidade Afogada:** explorar as ruínas submarinas (**O Altar Afogado**); descobrir a civilização antiga e a origem da Maré Rubra.
- **P9. A Conspiração:** confrontar a **Capitã Vale, da Marinha**, e descobrir o encobrimento oficial do Mar de Sangue. Escolha de lealdade.

### Ato IV — *A Voz Vermelha* (Fenda Negra / limiar do Mar de Sangue)
- **P10. O Canto:** primeiro encontro pleno com **a Sereia de Véu Negro**, que começa a manipular o jogador (oferece verdade e mentira).
- **P11. O Culto:** infiltrar/enfrentar o **Culto da Maré Rubra** e **Corvina/o Profeta**; obter (ou roubar) o **Mapa de Sangue** e a **Bússola Rubra**.
- **P12. A Vigília:** o grande preparo — construir "A Rubra-Vigília", reunir tripulação de elite, o checklist do Mar de Sangue. Um ato inteiro sobre preparação (que é o clímax do sistema de craft/barco).

### Ato V — *A Fenda que Sangra* (Mar de Sangue)
- **P13. A Travessia Rubra:** sobreviver às zonas do Mar de Sangue.
- **P14. A Coisa que Sangra o Mar:** o confronto final com a entidade antiga.
- **P15. Maré:** o desfecho — um dos múltiplos finais (Seção 33.6), definido por reputação, escolhas e alianças acumuladas.

### 29.1 Design de Missão Principal
Cada missão principal ensina/culmina um sistema (P1 sobrevivência, P7 mergulho, P12 barco/craft), apresenta um NPC-chave, avança a lore, e termina numa escolha que ecoa. Nunca é um corredor: usa o mundo aberto como palco.

---

## 30. MISSÕES SECUNDÁRIAS (a carne do mundo)

Tipos de contrato, do mural, de NPCs e da taverna. Muitas são **procedurais com molde** (alvos/locais variam) para conteúdo infinito; outras são **feitas à mão** (com lore e NPCs recorrentes).

### 30.1 Catálogo de Tipos
- **Entrega de Carga:** levar X de A a B; risco de clima/piratas/deterioração (comida perecível!).
- **Caçar Pirata:** do cartaz de procurado (Seção 13.2).
- **Escolta de Mercador:** proteger um comboio da Guilda contra emboscadas.
- **Resgate de Náufrago:** salvar um sobrevivente à deriva (pode virar tripulante — ou ser armadilha pirata).
- **Ilha Perdida:** seguir um mapa/boato até uma ilha não catalogada (recompensa de exploração).
- **Explorar Naufrágio:** mergulhar num destroço específico por um item/lore.
- **Caçar Criatura Marinha:** para os Caçadores de Leviatãs (troféu, material, glória).
- **Vila Desaparecida:** investigar sumiços (liga ao horror/Culto).
- **Recuperar Relíquia:** de ruína/covil/fundo do mar.
- **Mapear Região:** preencher o mapa de uma área (para o Cartógrafo/Guilda).
- **Defender Vila:** repelir um ataque pirata (evento de combate naval + terrestre).
- **Fugir de Frota Pirata:** sobreviver a um bloqueio/perseguição.
- **Roubar Documento:** furtar prova (contra Marinha/Culto/rival) — furtividade + reputação.
- **Escolha de Lado:** ajudar a Marinha OU os piratas num conflito (afeta reputação forte).
- **Investigar o Mar de Sangue:** cadeia de missões-boato que prepara o endgame.
- **Contrabando:** correr carga ilegal por rotas escuras, evitando inspeção.
- **Domar/Capturar animal raro:** para Povos das Ilhas ou como companheiro.
- **Serviços de Vila:** pescar X para a taverna, trazer madeira para o estaleiro, curar um doente (fetch com sabor local).

### 30.2 Missões-Âncora Nomeadas (feitas à mão, com NPCs)
- **"O Último Barril de Brünn":** entregar aço para a ferreira antes que piratas cheguem à Caldeira Negra.
- **"A Dívida de Jonas":** o ladrão de barcos pede ajuda — confiar nele é uma aposta.
- **"O Rum do Capitão Morto":** caçar um tesouro guiado por um mapa numa garrafa; termina num naufrágio assombrado.
- **"A Canção Errada":** rastrear um imitador-de-som que atrai barcos para as rochas.
- **"Os Olhos de Kael":** ajudar o caçador de leviatãs a vingar-se de **O Roedor-de-Casco**.

### 30.3 Estrutura e Recompensa
Recompensas variam por tipo: ouro, recursos raros, esquemas, reputação, itens únicos, lore, tripulação, e pistas para conteúdo maior. Missões respeitam o mundo aberto (podem ser feitas fora de ordem) e reagem à reputação (um criminoso não recebe missões da Marinha).

---

## 31. EVENTOS DINÂMICOS

O oceano vivo: encontros emergentes que aparecem enquanto o jogador navega, criando histórias espontâneas. Disparados por região, clima, hora, reputação e sorte.

### 31.1 Catálogo de Eventos
- **Piratas atacando um mercador:** intervir (salvar → +reputação/recompensa; pilhar os dois; ignorar).
- **Marinha perseguindo piratas:** ajudar a lei, ajudar o fugitivo, ou observar.
- **Tempestade no horizonte:** parede escura crescendo; fugir, preparar ou encarar.
- **Náufrago pedindo ajuda:** resgate genuíno ou armadilha (Lobo em Pele de Cordeiro).
- **Baleia passando ao lado:** momento de assombro (belo, pacífico) — ou oportunidade de caça arriscada.
- **Criatura gigante sob o barco:** uma sombra colossal desliza abaixo; não ataca, mas gela o sangue (telegrafa o abismo).
- **Ilha surgindo na neblina:** descoberta súbita; oportunidade e perigo.
- **Novo cartaz numa vila:** o mundo político se atualiza.
- **Surto de doença numa ilha:** missão de socorro/quarentena, risco de infecção.
- **Ritual do Culto:** flagrar cultistas num altar (interromper, espiar, juntar-se).
- **Tesouro flutuante:** um baú boiando — pode ser sorte ou isca de pirata/criatura.
- **Canto de sereia em noite de neblina:** o horror emergente; resistir e fugir.
- **Frota pirata bloqueando a rota:** decisão de fuga/negociação/batalha.
- **Cardume gigante + festival de predadores:** ecossistema em ação; pesca farta e perigo.
- **Destroço fresco fumegando:** algo acabou de afundar aqui... o quê? (tensão + espólio + possível predador ainda presente).
- **Mercador raro (a "Nau das Maravilhas"):** um navio de itens exóticos que aparece raramente.
- **Correnteza de bioluminescência:** evento noturno belíssimo, com recurso (água-viva-lanterna) e leve perigo.
- **Aurora / céu raro:** evento estético que sinaliza mudança de estação/sorte.

### 31.2 Design de Eventos
Eventos têm **telegrafia** (você vê/ouve antes), **agência** (múltiplas respostas), e **consequência** (reputação, espólio, história). A densidade cresce em regiões perigosas. Um bom evento vira anedota: "uma vez, em plena tempestade, uma frota pirata me cercou e uma baleia afundou o navio deles."

---

## 32. NPCs IMPORTANTES

Personagens com nome, voz e arco. Recorrentes, memoráveis, e ligados aos sistemas e à história.

### 32.1 Aliados e Mentores
- **Alaric, o Velho Cartógrafo:** guardião do mistério do mapa. Sábio, cansado, assombrado por ter perdido alguém no Mar de Sangue. Ensina navegação/cartografia; dá as missões-chave de lore. Voz da consciência e do aviso.
- **Brünn, a Ferreira de Caldeira Negra:** rude, brilhante, leal. Desbloqueia metal e cascos reforçados. Arco: reconstruir sua forja destruída por piratas; potencial romance/amizade profunda.
- **Kael, o Arpoador (Caçador de Leviatãs):** intenso, obcecado por vingança contra o Roedor-de-Casco. Ensina mergulho profundo e caça grande. Arco: cura ou consumo pela obsessão (o jogador influencia).
- **Capitã Vale, da Marinha:** honrada, presa entre o dever e a verdade. A face humana da lei. Arco: expor a conspiração da Marinha; aliada ou obstáculo conforme escolhas.

### 32.2 Ambíguos e Antagonistas
- **Mira das Marés, a Capitã Pirata:** carismática, temida, com um código próprio. Afunda navios da Marinha. Pode ser inimiga, aliada ou o caminho pirata do jogador. Uma das personagens mais amadas por design (a "vilã com quem você torce").
- **Corvina / O Profeta da Maré Rubra:** líder cultista, sedutor ideológico. Não é um bruto — é convincente, quase razoável, o que o torna assustador. Oferece o Mapa de Sangue por um preço.
- **A Sereia de Véu Negro:** o horror inteligente encarnado. Fala com o jogador (voz na tempestade, visões), oferece verdades venenosas, tenta usar o jogador contra as outras facções. O relacionamento com ela é um jogo psicológico que percorre o Ato IV–V.
- **Almirante Renegado Halsen:** ex-Marinha caído, chefe pirata de alto nível, prova viva de que a lei corrompe. Antagonista de combate.
- **Jonas Sem-Bandeira:** ladrão de barcos trapaceiro e cômico; alívio e teste de confiança recorrente.

### 32.3 A Sobrevivente
- **Nerin, a Sobrevivente do Mar de Sangue:** encontrada quebrada numa ilha; a única que voltou de lá antes de você. Meio lúcida, meio profética. Dá pistas cruciais e finais de arrepiar. Espelho do destino possível do jogador.

### 32.4 O Rival
- **Corsário Dax, o Rival:** outro capitão ambicioso que também melhora seu navio e persegue o Mar de Sangue. Reaparece em pontos-chave, sempre um passo à frente ou atrás; rivalidade que pode virar respeito, aliança ou duelo final. Personaliza a competição do endgame.

### 32.5 Elenco de Apoio
Um mercador covarde recorrente (**Pip**), um sacerdote do mar honesto que teme a maré (**Padre Osric**), taverneiros, mestres de estaleiro, e tripulantes com histórias (Seção sobre tripulação em 32.6 → ver também sistema em Seção 60/geral).

### 32.6 Tripulação (sistema de personagens jogáveis-companheiros)
Recrutáveis em tavernas, resgates e missões. Papéis: **Marinheiro** (manobra), **Cozinheiro** (comida/moral), **Ferreiro** (reparos/craft de metal), **Médico** (cura/doença), **Artilheiro** (canhões), **Cartógrafo** (navegação/previsão), **Mergulhador** (ajuda subaquática), **Caçador** (caça/combate), **Ex-Pirata** (combate/mercado negro), **Sacerdote do Mar** (moral/anti-medo). Cada tripulante tem **moral, medo, fome, sede, habilidade, lealdade e uma história pessoal**, reage ao Mar de Sangue, e **pode abandonar/amotinar** se o capitão for cruel ou imprudente. Cuidar da tripulação é um sistema de sobrevivência social.

---
## 33. HISTÓRIA PRINCIPAL

### 33.1 Premissa
O jogador é um náufrago sem memória clara, resgatado do mar por um pescador ou acordado à deriva numa jangada, com um único pertence estranho: um mapa rasgado que termina numa mancha vermelha e na palavra "Não". A história começa como sobrevivência simples e se revela, camada por camada, como a investigação de uma verdade que o mundo inteiro tenta esconder: **o oceano está mudando, e algo antigo está acordando no fundo.**

### 33.2 O Gancho
Conforme o jogador prospera, sinais se acumulam: criaturas migrando das profundezas para águas rasas; vilas relatando sonhos com uma "maré vermelha"; frotas da Marinha somem sem explicação; piratas e cultistas caçam as mesmas relíquias antigas; e um mapa idêntico ao dele aparece na mão de um morto num naufrágio — o explorador anterior que "foi longe demais". O jogador percebe: ele não é o primeiro. E os que vieram antes não voltaram inteiros.

### 33.3 A Revelação Central (a lore que amarra tudo)
Há eras, existiu uma civilização marítima avançada — **os Talassinos** — que aprendeu a "ouvir" o oceano e descobriu, no ponto mais fundo, uma entidade adormecida: **A Coisa que Sangra o Mar** (nome-título; os cultistas a chamam de *A Mãe Vermelha*, a Marinha a chama de *O Incidente*, os Talassinos a chamavam de *O Coração Afogado*). Tentando controlar seu poder, os Talassinos abriram uma fenda — e o mar sangrou. Sua civilização afundou, virando as ruínas que o jogador explora. A fenda foi selada às pressas por um artefato/ritual, mas o selo enfraquece. O Mar de Sangue é o vazamento. O Culto quer abrir a fenda de vez ("renovar o mundo"); a Marinha quer enterrar a verdade; os Caçadores querem matar a entidade; as sereias são servas/frutos da maré; e o mapa do jogador é o caminho até a fenda.

### 33.4 A Jornada Emocional
De **frágil** (sobreviver) a **poderoso** (dominar o mar) a **assombrado** (entender o que há no fundo) a **decidido** (o que fazer com esse conhecimento). A escalada geográfica espelha a psicológica: quanto mais fundo o jogador vai, mais perto da verdade e mais longe da segurança.

### 33.5 Temas
- **Ganância vs. Preparo:** o mar pune a pressa e recompensa a paciência.
- **A verdade tem um preço:** saber o que há no fundo custa a paz.
- **O que fazemos com o poder:** aliar-se à maré, combatê-la, ou selá-la.
- **O oceano como espelho:** o jogador escreve quem é através de como trata o mundo.

### 33.6 Os Múltiplos Finais (desfechos)
Determinados por reputação, alianças e escolhas-chave acumuladas:
1. **O Mercador que Fugiu:** desistir do Mar de Sangue, vender tudo e viver rico e seguro numa vila — sabendo o que ignora. Final agridoce.
2. **A Lenda Pirata:** tornar-se o pirata mais temido dos mares, rei sem coroa da Irmandade. Final de glória fora da lei.
3. **O Almirante:** aliar-se à Marinha, expor ou enterrar a conspiração, e comandar a frota que patrulha a fronteira do vermelho. Final de ordem.
4. **A Cruzada:** destruir o Culto da Maré Rubra, impedir a abertura da fenda pela força. Final heroico.
5. **O Matador de Deuses:** entrar no Mar de Sangue e **matar** a entidade antiga (o ápice do desafio). Final épico — mas a lore sugere que matar não é selar...
6. **O Pacto com o Abismo:** aliar-se à entidade/às sereias, ganhar poder terrível, tornar-se algo a mais e a menos que humano. Final sombrio.
7. **O Salvador das Marés:** usar o conhecimento antigo para **selar a fenda** e salvar as vilas da maré crescente. Final de sacrifício e esperança.
8. **Devorado:** falhar/escolher entrar despreparado até o fim; ser consumido — e virar a próxima lenda de taverna, o próximo cartaz, o próximo mapa rasgado na mão de um novo náufrago (fecha o ciclo).
9. **A Verdade Viva:** descobrir e aceitar que **o oceano inteiro é um único ser vivo** e a entidade é seu coração; um final de revelação cósmica que recontextualiza todo o jogo.
10. **A Vigília Eterna:** não selar nem destruir, mas assumir o posto de guardião da fenda — o novo "Não" no mapa de outro, para sempre à espreita na borda do vermelho.

### 33.7 Estrutura Não-Linear
A história respeita o mundo aberto: os Atos são gates de conteúdo, não trilhos. O jogador pode passar dezenas de horas comerciando e pirateando antes de tocar a trama principal. Mas os sinais do Mar de Sangue permeiam tudo, puxando gentilmente para o abismo.

---

## 34. LORE DO MUNDO

### 34.1 O Mundo: *O Cinturão de Maré*
O jogo se passa no **Cinturão de Maré**, um vasto oceano pontilhado de arquipélagos, sem "continente" conhecido — a lore sugere que a terra firme é mito ou foi engolida. As pessoas nascem, vivem e morrem sobre a água e as ilhas. O mar é a única pátria.

### 34.2 Cronologia (Eras)
- **A Era Afogada (mito):** os Talassinos e sua civilização de "ouvintes do mar"; a descoberta do Coração Afogado; a fenda; o afundamento. Deixou ruínas, relíquias e o Mar de Sangue.
- **A Era do Silêncio:** séculos após a queda; o mar "esqueceu"; humanos comuns repovoam as ilhas em vilas simples. Nascem lendas do vermelho.
- **A Era das Velas (presente):** florescimento da navegação, da pirataria, da Marinha da Coroa Salgada e da Guilda. O selo enfraquece; o Mar de Sangue cresce; o Culto ressurge. O jogo acontece na virada — quando o mito volta a ser real.

### 34.3 Povos e Culturas
- **Povos das Ilhas Livres:** pescadores, artesãos, gente do mar comum; religião do "Mar Provedor" (Templo do Mar).
- **A Coroa Salgada:** a autoridade que unificou rotas sob a Marinha; ordem, lei, e segredos.
- **A Irmandade da Âncora Partida:** a contracultura pirata, com seus próprios códigos e lendas.
- **Os Povos Selvagens:** descendentes isolados, alguns com sangue/memória talassina, guardiões de saberes antigos sobre as criaturas.
- **O Culto da Maré Rubra:** herdeiros distorcidos do conhecimento talassino, que adoram o que deveria ser temido.

### 34.4 Religião e Mito
Dois polos espirituais: o **Mar Provedor** (fé benigna das vilas — o mar dá peixe, chuva, caminho) e a **Mãe Vermelha** (o culto do horror — o mar toma, renova, devora). A lore joga com a ambiguidade: e se forem o mesmo deus, com duas faces? O Padre Osric prega o primeiro e teme o segundo.

### 34.5 As Ruínas Talassinas
Cidades submersas de pedra pálida e vidro marinho, com escrita espiral (a "língua das correntes"), estátuas de figuras meio-humanas meio-marinhas, e mecanismos movidos a maré. Contêm a história (decifrável via Cartógrafo/relíquias), esquemas do ápice (metal abissal, anti-sereia), e as pistas para a fenda. Explorá-las é arqueologia subaquática — o coração do lore ambiental.

### 34.6 As Sereias na Lore
Não são mulheres-peixe românticas. A lore sugere que são **almas/formas geradas pela maré** — talvez talassinos transformados, talvez "anticorpos" do oceano-vivo, talvez filhas da Mãe Vermelha. Inteligentes, antigas, manipuladoras. O canto é a "voz do mar" tentando atrair de volta o que é seu. A Sereia de Véu Negro pode ser a mais velha — ou a primeira talassina que ouviu o Coração e nunca mais parou de ouvir.

### 34.7 O Mapa Rasgado (o macguffin pessoal)
O mapa do jogador é um fragmento de uma carta talassina completa, passada de explorador em explorador — cada um foi um pouco mais longe e um pouco menos são. A palavra "Não" é a última anotação de quem chegou à fenda e recuou (ou não). Reunir os fragmentos (mergulho, ruínas, NPCs, Culto) compõe o **Mapa de Sangue** e revela a verdade completa. O mapa é, ele mesmo, a história do jogo em objeto.

### 34.8 Detalhes de Mundo (textura)
Constelações com nomes (a **Âncora**, a **Sereia**, o **Olho** — usadas para navegar), moeda (as **coroas salgadas**, cunhadas com sal prensado e metal), gírias de marinheiro, canções de taverna que escondem lore, superstições (não assobiar em tempestade, jogar sal ao cruzar águas fundas, nunca responder a uma voz na neblina). Esses detalhes fazem o Cinturão de Maré sentir-se real e habitado.

---
## 35. ECONOMIA

### 35.1 Moeda e Troca
- **Coroas Salgadas** (moeda principal). Também **escambo** direto (comum em vilas pobres e ilhas selvagens).
- **Preços variáveis por região:** oferta e procura reais. Peixe é barato numa vila pesqueira, caro numa ilha vulcânica; madeira vale ouro numa ilha de pedra. O jogador-mercador lucra movendo bens entre regiões.

### 35.2 Fontes de Renda
Venda de peixe, carne, couro, minérios, pérolas, coral, relíquias; recompensas de cartazes; contratos (entrega, escolta, caça); pilhagem pirata; venda de mapas e esquemas; leilões raros de itens exóticos.

### 35.3 Comércio Ilegal
- **Contrabando:** bens proibidos (sangue abissal, relíquias roubadas, certas armas, "carga viva") rendem muito mais, mas atraem a Marinha (inspeção, confisco, cartaz).
- **Mercado Negro:** em covis piratas e becos, compra/venda sem perguntas, esquemas ilegais, informação.

### 35.4 Custos e Sumidouros de Ouro (sinks)
Reparos e upgrades de barco (estaleiro), munição e pólvora, comida/água em viagem, salários e comida da tripulação, subornos (baixar Heat), **taxas da Marinha** (portos legais cobram atracação/imposto), compra de mapas/esquemas/relíquias/peças. A economia mantém o ouro sempre útil (nunca "dinheiro parado inútil").

### 35.5 Sistemas Especiais
- **Leilões Raros:** eventos em grandes portos com itens únicos (relíquias, esquemas do ápice, animais raros) disputados com NPCs/rivais.
- **Rotas Comerciais:** o jogador pode estabelecer rotas lucrativas (comprar barato/vender caro) — mini-metajogo de mercador, com risco de pirataria.
- **Inflação de Fama:** alta reputação melhora preços (aliado) ou os piora (procurado é roubado/sobretaxado).

### 35.6 Balanceamento
Ganho de ouro escalonado por região (endgame paga mais), sinks crescentes (barcos grandes são caríssimos de manter), e recompensas não-monetárias (esquemas, reputação, lore) para que nem tudo seja "mais ouro". O objetivo: o jogador sempre sente que o ouro importa, sem virar simulador de planilha.

---

## 36. INVENTÁRIO

### 36.1 Três Camadas de Armazenamento
1. **Pessoal (mochila/bolsas):** o que o jogador carrega no corpo. **Peso e volume limitados** (afeta stamina/mobilidade se sobrecarregado). Slots por bolsas equipáveis (upgradáveis).
2. **Baús/Barris do Barco:** armazenamento fixo a bordo; organizável, categorizável; acessível quando no convés.
3. **Carga do Navio (porão):** grande volume para comércio/recursos brutos; **pesa no barco** (afeta velocidade/estabilidade) e é **pilhável** por piratas (risco).

### 36.2 Regras de Item
- **Peso e volume** reais; itens empilham por tipo com limites.
- **Perecibilidade:** comida estraga (acelera no calor); conservas/defumados duram; iscas secam.
- **Molhabilidade:** pólvora e alguns itens sofrem se molhados.
- **Qualidade e durabilidade** (ferramentas/armas).
- **Itens de missão/relíquias:** slot protegido (não some em pilhagem/morte no modo padrão).

### 36.3 Gestão como Gameplay
Decidir o que levar num mergulho (leve = mais ar/mobilidade), o que estocar para uma travessia longa, o que deixar em terra, e como equilibrar carga comercial vs. segurança. O inventário é um sistema de decisões, não só uma lista.

### 36.4 Perda e Recuperação
Ao afundar/morrer (modo padrão): perde parte da carga solta (que boia e pode ser recuperada no destroço), mantém itens de missão e o essencial equipado. Modos mais difíceis aumentam a perda. Nunca há "perda total permanente" no modo normal (evita frustração destrutiva), mas o risco é real o bastante para importar.

---

## 37. UI / UX

### 37.1 Filosofia: Diegético primeiro
A interface prioriza **imersão**: sempre que possível, informação vem do mundo/objetos, não de HUD flutuante. HUD mínima e contextual (aparece quando relevante, some quando não).

### 37.2 Elementos
- **Bússola:** item físico na mão (ou barra discreta no topo); a **bússola rubra** para o endgame.
- **Mapa de Papel:** aberto na mão/na mesa de mapas; desenhado à mão, preenchido pela exploração; mancha e rasga no Mar de Sangue.
- **Diário do Capitão:** missões, bestiário, lore, receitas, cartazes coletados, anotações — tudo em um livro folheável imersivo.
- **Medidores de Sobrevivência:** ícones discretos (fome, sede, temperatura, stamina, oxigênio no mergulho) que só se destacam quando críticos; reforçados por feedback do personagem (respiração, tremor, comentário) e da tela (bordas).
- **Estado do Barco:** ao leme, um "painel" diegético mostra dano por seção, velas, e trim (equilíbrio).
- **Direção do Vento:** bandeira/flâmula no mastro + seta sutil; leitura natural.
- **Previsão de Clima:** via sino de tempestade, céu, e Cartógrafo — não um "app de tempo".
- **Profundidade/Oxigênio (mergulho):** HUD de mergulho minimalista (profundímetro, ar) só debaixo d'água.
- **Reputação/Fama:** consultável no Diário; sentida no mundo (reações de NPC).
- **Cartazes Interativos:** ler/arrancar no mundo, colecionar no Diário.
- **Inventário:** grade organizável por bolsas/baús/porão, com peso/volume visíveis.

### 37.3 Feedback e Acessibilidade
- **Telegrafia clara** de todo perigo (visual + sonoro + comentário) — coerente com "punição justa".
- **Modos de acessibilidade:** legendas, indicadores sonoros visuais (para o horror por som), opções de intensidade de tela-tremida/flash (importante no Mar de Sangue), remapeamento, ajuda de mira/manejo de vela, e um "modo história" que suaviza a sobrevivência.
- **Onboarding diegético:** o tutorial é o Mar Inicial; dicas contextuais surgem no momento certo, sem paredes de texto.

### 37.4 Controles
Esquema pensado para gamepad e teclado/mouse: manejo de vela/leme intuitivo, roda de ações rápidas (comer, beber, curar, lanterna), ordens de tripulação por roda de comando, e alternância suave entre 1ª pessoa (tarefas/combate/mergulho) e 3ª pessoa (navegação/apreciação).

---

## 38. DIREÇÃO DE ARTE

### 38.1 Visão Geral
**3D estilizado-realista com textura artesanal (hand-painted meets PBR).** Formas legíveis e um pouco estilizadas; materiais ricos e realistas (madeira, metal, água, tecido). Nem cartoon puro, nem foto-realismo — um "realismo pintado" que envelhece bem e reforça o tom de conto marítimo sombrio.

### 38.2 Paleta e Progressão de Cor (a cor conta a história)
- **Mar Inicial / Arquipélago Verde:** azuis vibrantes, verdes tropicais, areia dourada, luz quente. Belo, convidativo, seguro.
- **Costas Medievais:** tons terrosos, madeira, pedra, velas ocres; aconchego humano.
- **Mar Cinzento:** dessaturado, névoa, azul-aço, branco-gelo; melancolia e frio.
- **Abismo Azul / Fenda Negra:** azuis profundos → preto, cortados por bioluminescência (ciano, roxo, verde fantasmagórico); beleza alienígena e medo.
- **Mar de Sangue:** vermelho dominante, escuro, névoa rubra, contraluz negra; horror total. A cor é o inimigo.
A saturação e o calor **decaem** conforme o jogador se afunda no perigo — a paleta é um velocímetro de horror.

### 38.3 Direção de Detalhe
- **Madeira molhada brilhando na chuva**, marcas de uso, musgo, sal cristalizado nos cascos.
- **Mar bonito e ameaçador:** água com profundidade real, espuma, translucidez em raso, negrume em fundo.
- **Vilas medievais costeiras:** aconchegantes, funcionais, vividas (roupas no varal, redes, fumaça).
- **Cartazes envelhecidos, xilogravura desbotada.**
- **Lanternas quentes à noite** contra o azul-frio — o contraste emocional recorrente.
- **Criaturas bioluminescentes** desenhadas para assombro e medo; silhuetas fortes e reconhecíveis.
- **Mar de Sangue:** vermelho forte, névoa, formas orgânicas erradas, horror corporal sutil.
- **Céus dramáticos e tempestades cinematográficas** — o céu é protagonista visual.

### 38.4 Design de Criaturas (linguagem visual)
Silhueta primeiro (reconhecível no escuro/à distância), coerência ecológica por zona (rasas = coloridas/naturais; fundas = pálidas/translúcidas/bioluminescentes; abissais = colossais/erradas), e escalonamento de horror (do fofo ao sublime ao aterrorizante). Sereias: bela iscas → revelação monstruosa (mandíbulas, olhos, proporções erradas).

### 38.5 UI Visual
Estética de "carta náutica e diário de bordo": papel, tinta, madeira, latão, cera de vela. Ícones desenhados à mão. Coerente com o mundo diegético.

### 38.6 Iluminação
Protagonista do tom: luz quente e segura nas vilas/convés ao entardecer; luz fria e difusa no Mar Cinzento; escuridão engolidora no abismo (a lanterna como bolha de vida); vermelho doentio no Mar de Sangue. Ciclo dia/noite e clima dirigem o humor de cada cena.

---

## 39. DIREÇÃO SONORA

### 39.1 Filosofia
Som é **50% do horror e 50% da imersão**. Em muitos momentos, o áudio conta o que a imagem esconde (a criatura que você ouve, mas não vê). Mixagem dinâmica que reage a região, clima, profundidade e Tensão.

### 39.2 Paisagem Sonora (ambiente)
- **Barco:** rangido do casco, madeira estalando, cordas retesando, vela estalando ao vento, água batendo no casco, passos no convés molhado.
- **Clima:** vento (do sussurro ao uivo), chuva no convés/na água, trovões, granizo.
- **Superfície viva:** gaivotas, sinos de vila, taverna barulhenta (música, risos, canecas), mercado, marteladas de ferreiro, ondas na praia.
- **Combate:** canhões (o estrondo grave e o eco), estilhaços de madeira, aço contra aço, tiros de pólvora e o zunido do recuo, gritos de abordagem.
- **Mergulho:** respiração ritmada (âncora emocional), som abafado subaquático, bolhas, o "silêncio pressurizado" do fundo, cliques e estalos distantes.
- **Horror:** cantos de sereia (belos e errados), rugidos distantes de leviatã (graves que se sentem no peito), batidas no casco vindas de baixo, o **silêncio assustador do abismo** (quando o ambiente some, algo está perto), ecos imitando vozes conhecidas.

### 39.3 Música (trilha adaptativa)
- **Temas por região:** violões e violas de gamba calorosos no Mar Inicial; cordas melancólicas e coro etéreo no Mar Cinzento; drones e sinos submersos no Abismo; percussão orgânica, coro dissonante e cordas rasgadas no Mar de Sangue.
- **Camadas dinâmicas:** a trilha adiciona/remove instrumentos conforme Tensão, combate, clima, descoberta. Calmaria = mínima/ambiente; perigo = crescendo; horror = anti-música (texturas, não melodias).
- **Canções diegéticas:** shanties de taverna (com lore escondida), a "melodia" das sereias como leitmotif do horror que retorna transformado, o tema do Mar de Sangue anunciado por fragmentos ao longo do jogo (o jogador reconhece o pavor antes de chegar).

### 39.4 Voz e Idioma
Dublagem para NPCs-chave (Alaric, Brünn, Kael, Vale, Mira, Corvina, a Sereia, Nerin, Dax); resmungos/gritaria para tripulação e multidões; o **canto da sereia** como peça sonora central (produção especial). Suporte a legendas e a "idioma inventado" (a língua das correntes talassina) para lore atmosférica.

### 39.5 Áudio 3D e Tecnologia
Áudio posicional/3D essencial (localizar a criatura, o canhão, o perigo pelo som), oclusão (abafado sob a água/atrás do casco), reverb por espaço (caverna, taverna, abismo), e mixagem que "aperta" (compressão/filtros) em momentos de pânico para simular o foco do medo.

---

## 40. BIOMAS

As 10 regiões como biomas jogáveis, cada uma com identidade mecânica, estética e sonora. (Cruzar com Seções 11, 24, 38, 39.)

### 40.1 Mar Inicial — *Berço Azul*
Águas azuis calmas, ilhas pequenas, peixes comuns, caranguejos, tartarugas, gaivotas, madeira flutuante, destroços simples, raros piratas fracos. **Função:** tutorial, sobrevivência gentil, beleza que fisga.

### 40.2 Arquipélago Verde — *As Ilhas Fartas*
Ilhas tropicais com frutas, cocos, animais (javalis, macacos, papagaios), vilas pequenas, praias, cavernas, comerciantes. **Função:** expansão, primeiro comércio, fartura de recursos.

### 40.3 Costas Medievais — *O Coração Habitado*
Vilas maiores, docas, ferreiros, tavernas, mercados, guardas, murais de contratos e cartazes, estaleiros, rumores. **Função:** hub social, missões, reputação, upgrades.

### 40.4 Mar dos Corsários — *Águas Sem Lei*
Dominado por piratas de todos os arquétipos; frotas; covis; mercado negro. **Função:** desafio de combate naval, o caminho pirata, tensão constante.

### 40.5 Rota da Marinha — *Sob a Coroa Salgada*
Patrulhada por frotas, com fortes e postos; lei, inspeção, ordem. **Função:** sistema de crime/lei, aliança com a Marinha, contraste com o Mar dos Corsários.

### 40.6 Ilhas Selvagens — *O Verde Faminto*
Ilhas grandes, florestas densas, predadores (lobos, ursos), ervas raras, minérios, ruínas menores, tribos isoladas. **Função:** exploração terrestre, recursos raros, culturas próprias, perigo em terra.

### 40.7 Mar Cinzento — *A Névoa Fria*
Frio, névoa, ondas fortes, baleias, enguias elétricas, tempestades frequentes, muitos naufrágios, monstros de média profundidade. **Função:** virada de tom (melancolia/horror inicial), sobrevivência térmica, primeiros grandes mistérios.

### 40.8 Abismo Azul — *A Luz que Morre*
O oceano fica muito fundo; a luz some; peixes grandes, bioluminescência, ruínas antigas, pressão perigosa, sons de algo enorme. **Função:** progressão de mergulho profundo, arqueologia talassina, horror crescente.

### 40.9 Fenda Negra — *O Terror Submerso*
Criaturas bizarras, leviatãs menores, peixes cegos gigantes, tentáculos, estruturas impossíveis. **Função:** ápice do horror pré-endgame, teste de nervos e equipamento abissal.

### 40.10 Mar de Sangue — *A Ferida do Mundo*
A região lendária (Seção 25). **Função:** endgame, clímax, finais.

### 40.11 Transições e Fronteiras
As regiões não têm "paredes": elas **sangram** umas nas outras (o azul esfria virando cinza; o cinza escurece virando abismo). Sinais ambientais avisam a mudança de região/perigo (cor da água, temperatura, fauna, som, comportamento da bússola). Cruzar uma fronteira profunda é sempre um momento de tensão deliberado.

---
## 41. LISTA DE RECURSOS

Organizados por origem e raridade. Cada recurso tem: fonte, região típica, usos, raridade.

### 41.1 Madeira e Fibras
- **Madeira comum:** derrubar árvores/coletar destroços flutuantes. Onipresente. Base de tudo (casco, módulos, munição, fogo).
- **Madeira nobre (Carvalho-do-mar):** ilhas de floresta densa. Cascos e módulos resistentes.
- **Madeira de coníferas (gélida):** ilhas frias. Resiste à umidade.
- **Fibra vegetal:** plantas/palmeiras. Corda, pano, redes.
- **Junco/palha:** mangues/praias. Telhado, cestos, isca.

### 41.2 Tecidos e Couros
- **Pano rasgado / Pano:** trapos, fibra tecida. Velas, roupas, bandagens.
- **Lona resistente:** tear + fibra nobre. Velas melhores.
- **Tecido tratado:** lona + óleo/resina (endgame). Velas anti-Mar-de-Sangue.
- **Couro:** caça (javali, foca, lobo). Roupas, bolsas, reforços.
- **Couro grosso (moréia/gigante):** criaturas grandes. Armaduras, trajes de mergulho.

### 41.3 Minérios e Metais
- **Pedra / Argila / Areia:** ilhas/praias. Fornos, tijolos, vidro, ferramentas toscas.
- **Ferro:** cavernas/ilhas. Ferramentas, armas, canhões, pregos.
- **Cobre:** cavernas. Ligas, condução (com órgão elétrico), decoração.
- **Carvão:** vulcânicas/minas; ou carvão vegetal (forno). Combustível de forja.
- **Sal:** evaporação/minas de sal. Conserva comida; moeda; alquimia.
- **Obsidiana:** vulcânicas. Lâminas afiadíssimas, pontas.
- **Enxofre / Salitre:** vulcânicas/cavernas. Pólvora.

### 41.4 Recursos Marinhos
- **Óleo de peixe:** processar peixes gordos/focas. Lanternas, combustível, tratamento de tecido, alquimia.
- **Pérolas:** ostras (mergulho). Alto valor comercial, decoração, alquimia.
- **Coral:** recifes (mergulho). Construção decorativa, alquimia, comércio.
- **Escamas:** criaturas. Reforço leve, alquimia, trajes.
- **Dentes de criatura:** predadores. Armas, ferramentas, troféus.
- **Órgão elétrico:** enguia-elétrica. Energizar cristais/mecanismos.
- **Tinta de polvo/lula:** cefalópodes. Tinta, alquimia (cegar/furtividade).

### 41.5 Recursos Raros e Abissais
- **Cristal marinho:** ruínas/fundo. Óptica (lanternas/luneta), mecanismos talassinos, ligas.
- **Sangue abissal:** criaturas abissais/Mar de Sangue. Ligas abissais, alquimia poderosa, contrabando valioso.
- **Metal enferrujado / Fragmentos de naufrágio:** destroços. Sucata (reaproveitar metal), esquemas por engenharia reversa.
- **Metal abissal:** liga forjada (ferro + sangue abissal + cristal marinho) ou minério raro na Fenda. Casco/armas de endgame.
- **Escama de sereia:** sereias. Anti-medo, itens lendários.
- **Lágrima abissal / Voz cristalizada:** drops lendários de sereia/entidade. Itens únicos de endgame/finais.
- **Relíquias talassinas:** ruínas. Valor, lore, esquemas do ápice.

### 41.6 Recursos de Consumo
- **Água doce** (chuva/filtro/fruta/poço/gelo/destilador).
- **Ervas** (curativas, tóxicas, anti-medo, temperos) — por ilha/bioma.
- **Cogumelos** (comida/veneno/alquimia) — florestas/cavernas.
- **Frutas/Cocos** (comida + água) — tropicais.
- **Ovos** (aves/tartaruga) — penhascos/praias.

---

## 42. LISTA DE ITENS

### 42.1 Itens Iniciais (o kit do náufrago)
Remo velho, faca enferrujada, cantil (quase vazio), pão duro, mapa rasgado, corda curta, isca simples, pedaços de madeira, pano rasgado. *Este é o ponto de partida universal.*

### 42.2 Ferramentas
Machado, picareta, martelo, faca (aço), serra, pá, gancho, vara de pesca, rede, arpão, bússola, luneta, kit de reparo, agulha de vela, balde, cantil reforçado, lanterna, pedra de amolar, frasco de pólvora (seca), destilador de bolso, âncora de mão, cavadeira de ostras, foice de ervas.

### 42.3 Armas (resumo; detalhes Seções 19–20)
Faca, adaga, cutelo, espada curta, sabre, machado de abordagem, lança, arpão de mão, maça improvisada, facas arremessáveis; pistola de pólvora, mosquete antigo, bacamarte, pistola de rotação; e navais: canhão leve/médio/giratório, balista, barris explosivos, bombas de fumaça/incendiárias.

### 42.4 Trajes e Vestuário
Trapos, roupa de marinheiro, roupa térmica, roupa leve, roupa impermeável, capa de chuva, botas de convés (antiderrapante), luvas de trabalho, chapéu de sol, gorro de lã; trajes de mergulho (máscara, pesos, roupa reforçada, equip. de pressão, armadura abissal); Traje Rubro (endgame). Acessórios: cinto de bolsas, amuleto anti-medo, tampões de cera.

### 42.5 Consumíveis
- **Comida** (ver Seção 43): crua, cozida, conservada, pratos.
- **Bebidas:** água, sopa quente, chá de ervas, rum (comum/corajoso), grog.
- **Remédios:** bandagem, tala, antisséptico, pomada de queimadura, remédio de febre/infecção, antídoto, tônico de energia.
- **Alquímicos:** tintura anti-medo, óleo (lanterna/tratamento), veneno de lâmina, poção de fôlego (mergulho), estimulante de foco.
- **Utilidade:** isca (comum/rara), tocha, sinalizador, corda, prego.

### 42.6 Munição
Pólvora, cartuchos, balas de chumbo/ferro, projéteis de canhão (bala, corrente, incendiário, metralha), virotes de balista, arpões (leve/pesado/abissal), barris explosivos.

### 42.7 Itens de Valor / Troféu / Missão
Pérolas, coral bruto/lapidado, relíquias talassinas (vários tipos), troféus de criatura (dente/escama/óleo/olho), fragmentos de mapa, esquemas/plantas, cartazes coletados, itens de missão (o mapa rasgado, o Mapa de Sangue, a Bússola Rubra, a Voz Cristalizada), moedas (coroas salgadas), itens de contrabando.

### 42.8 Itens Lendários (endgame/finais)
Mapa de Sangue, Bússola Rubra, Sino de Ruptura, Lanterna Anti-Sereia, Coração de Metal Abissal (núcleo de casco), Lágrima da Mãe Vermelha, Voz de Véu Negro, e o(s) artefato(s) do selo da fenda (chave dos finais 5/7/10).

---

## 43. LISTA DE RECEITAS

Amostra representativa por estação (o jogo terá centenas; estas definem o padrão). Formato: **Resultado ← ingredientes @ estação.**

### 43.1 Sobrevivência Básica (à mão / mesa simples)
- Bandagem ← pano @ à mão.
- Isca ← minhoca/peixe pequeno/carne @ à mão.
- Corda ← 3 fibra @ à mão.
- Tábua ← 1 madeira @ mesa simples.
- Tocha ← madeira + pano + óleo @ à mão.
- Cantil reforçado ← couro + cantil + resina @ mesa simples.

### 43.2 Comida (fogão / defumador / forno)
- Peixe grelhado ← peixe + fogo @ fogão.
- Ensopado de peixe ← peixe + água + erva + (batata/raiz) @ fogão (buff: saciedade+calor).
- Sopa marítima ← caranguejo + algas + peixe + água @ fogão (buff: calor forte).
- Carne assada ← carne de javali + fogo @ fogão.
- Carne seca ← carne + sal @ defumador (dura muito).
- Peixe defumado ← peixe + fumaça @ defumador (dura muito).
- Conserva ← comida + sal + pote @ forno/mesa (longa duração).
- Pão ← farinha + água + fogo @ forno.
- Ovos cozidos ← ovos + água @ fogão.
- Prato de taverna "Fartura do Porto" ← peixe fino + carne + legumes + tempero @ fogão (buff: Condição de Capitão).
- Grog ← rum + água + limão-do-mar @ mesa (reduz enjoo/frio, leve embriaguez).

### 43.3 Água (filtro / destilador)
- Água limpa (básica) ← água do mar @ filtro (lento).
- Água pura ← água do mar @ destilador (rápido, mais volume).
- Álcool ← frutas/grãos @ destilador (antisséptico/bebida).
- Óleo refinado ← óleo de peixe @ destilador.

### 43.4 Metal e Vidro (forja / forno)
- Barra de ferro ← minério de ferro + carvão @ forja.
- Prego ← barra de ferro @ forja.
- Peça de casco (metal) ← 2 barras + prego @ forja.
- Vidro ← areia @ forno (luneta, lanterna, frascos).
- Carvão vegetal ← madeira @ forno.
- Lâmina de aço ← ferro + carvão (têmpera) @ forja.
- Metal abissal ← barra de ferro + sangue abissal + cristal marinho @ forja abissal (endgame).

### 43.5 Armas e Munição (bancada de armas / munição)
- Sabre ← lâmina de aço + couro + madeira @ bancada de armas.
- Arpão pesado ← 2 barras + madeira nobre + corda @ bancada de armas.
- Pólvora ← enxofre + carvão + salitre @ bancada de munição.
- Cartucho ← pólvora + pano + bala @ bancada de munição.
- Bala de canhão ← ferro fundido @ forja/munição.
- Barril explosivo ← barril + pólvora + estopim @ bancada de munição.
- Bomba de fumaça ← pote + enxofre + junco + tinta @ bancada de munição.
- Munição abissal ← bala + sangue abissal @ bancada abissal (dano vs. criaturas).

### 43.6 Velas e Tecido (tear)
- Vela pequena ← 4 lona @ tear.
- Vela resistente ← 6 lona + corda @ tear.
- Velas tratadas ← vela resistente + óleo + escama @ tear (Mar de Sangue).
- Roupa térmica ← couro + lã + fibra @ tear.
- Rede de pesca ← corda + fibra @ tear.

### 43.7 Alquimia Marítima (mesa de alquimia)
- Antídoto ← erva-do-sal + água @ alquimia.
- Remédio de infecção ← álcool + erva + óleo @ alquimia.
- Tintura anti-medo ← escama de sereia + rum + erva-calma @ alquimia (reduz Tensão).
- Poção de fôlego ← alga + óleo de peixe + erva @ alquimia (mergulho mais longo).
- Veneno de lâmina ← peixe-pedra/tinta + erva tóxica @ alquimia.
- Óleo anti-corrosão ← óleo refinado + sal + cristal @ alquimia (proteger metal/pólvora).

### 43.8 Módulos e Estruturas (mesa avançada)
- Barril ← tábuas + aros de ferro @ mesa avançada.
- Baú ← tábuas + prego + dobradiça @ mesa simples.
- Bomba d'água ← peças de metal + madeira + couro @ mesa avançada (baldear rombos).
- Guindaste pequeno ← madeira nobre + corda + peças de metal @ mesa avançada.
- Sino de tempestade ← metal + cristal @ forja/mesa (alerta de clima).
- Lanterna abissal ← vidro + cristal marinho + óleo + metal @ mesa avançada.
- Sino de ruptura ← metal abissal + cristal + órgão elétrico @ forja abissal.

### 43.9 Descoberta e Escalonamento
Receitas simples são intuitivas (combinar o óbvio revela); complexas exigem esquema (compra/sucata/lore/tripulação). A "árvore" de receitas mapeia toda a progressão de craft (Seção 8.4) e conecta cada sistema de sobrevivência à sua solução.

---

## 44. LISTA DE UPGRADES

Melhorias que o jogador busca, agrupadas por alvo. (Cruzar com Seções 7, 22, 27, 28.)

### 44.1 Upgrades de Barco (estrutura)
Casco: reforço de tábuas → chapeamento de ferro → casco reforçado → **metal abissal**. Estabilidade: quilha melhorada, lastro, amuradas. Velocidade: mastro maior, velas melhores, casco liso. Autonomia: tanques de água, depósito, hortas de bordo. Defesa: placas laterais, proteções anti-abordagem, revestimento anti-sereia, revestimento contra pressão.

### 44.2 Upgrades de Módulos
Mesa simples → avançada; forja → forja abissal; fogão → cozinha completa; filtro → destilador; lanternas → lanterna abissal; bússola de bordo → bússola rubra; mesa de mapas básica → cartografia avançada; estação de mergulho → sino de mergulho pressurizado.

### 44.3 Upgrades de Armamento
Canhão leve → médio → abissal; adicionar bordadas (mais canhões); balistas; munição avançada; miras/afustes melhores (reduzem penalidade de balanço).

### 44.4 Upgrades Pessoais
Ferramentas (tosca→ferro→aço→abissal), armas (idem + modificadores), bolsas (capacidade), trajes de mergulho (10 tiers), roupas (térmica/impermeável/leve), luneta/bússola, kit de reparo avançado.

### 44.5 Upgrades de Habilidade (skills implícitas)
Pulmão (mergulho), pernas de mar (enjoo), pontaria, força (carga), constituição (frio/doença), liderança (moral da tripulação), coragem (resistência à Tensão). Sobem pelo uso e por itens/treino.

### 44.6 Upgrades de Tripulação/Base
Recrutar especialistas, treinar tripulação (moral/habilidade), melhorar acomodações (moral), estabelecer uma "casa" numa vila aliada (baú de estoque seguro, ponto de respawn, descontos).

### 44.7 A Grande Escada (marcos memoráveis)
Primeiro canhão; primeira cabine; primeiro mergulho profundo; primeiro casco reforçado; primeira lanterna abissal; primeiro pedaço de metal abissal; "A Rubra-Vigília" completa. Cada marco é um momento de orgulho projetado — o jogo celebra (visual/som/comentário de tripulação) essas conquistas.

---
## 45. LISTA DE INIMIGOS (não-chefes)

### 45.1 Humanos
- **Pirata Grumete:** fraco, em número; faca/pistola tosca. Trigo do combate humano.
- **Pirata Abordador:** gancho, cutelo, agressivo no convés.
- **Pirata Artilheiro:** opera canhões inimigos; alvo prioritário.
- **Pirata Arpoador:** prende seu barco; controla o engajamento.
- **Pirata Bombardeiro:** barris/fumaça; caótico.
- **Pirata Atirador:** mosquete/bacamarte à distância.
- **Contrabandista Armado:** defende carga ilegal; luta suja.
- **Fanático do Culto:** desesperado, sem medo (não foge), usa venenos/ritual; mais forte perto de altares.
- **Caçador de Recompensa (contra o jogador):** NPC competente que persegue jogadores procurados; equipamento decente, tática real.
- **Guarda de Vila hostil / Soldado da Marinha:** só inimigos se o jogador for criminoso; disciplinados, em formação.
- **Nativo Hostil (Ilhas Selvagens):** emboscada com lança/arco/veneno; conhece o terreno.

### 45.2 Fauna Terrestre
Javali (investida), lobo (matilha, flanqueia), urso (lento, devastador), cobra (veneno), macaco (ladrão, distração), aves marinhas agressivas (ninhos), insetos/enxames (doença), lagarto grande (ilhas vulcânicas).

### 45.3 Fauna Marinha Hostil (não-chefe)
Ver Bestiário (Seção 24): tubarões, enguias elétricas, moréias, caranguejos gigantes, polvos/lulas, peixe-pedra, água-viva, peixe-cego, predador-que-segue-a-luz, imitador-de-som, tentáculos, sereias comuns (isca/caçadora/corista).

### 45.4 Comportamento de IA (princípios)
Inimigos têm percepção (visão/audição/luz), estados (patrulha→alerta→combate→fuga/rendição), moral (podem fugir/render), coordenação (bandos flanqueiam, frotas manobram), e reação ao ambiente (usam tempestade, escuro, terreno). O objetivo: encontros que parecem inteligentes e situacionais, não bonecos de tiro.

---

## 46. LISTA DE CHEFES (visão geral)

Os chefes são picos de tensão, cada um ensinando/testando um sistema e entregando lore + espólio único. Três famílias: **Piratas** (humanos, combate naval/abordagem), **Marítimos** (criaturas grandes, caça), **Abissais** (horror/endgame). Todos têm: fases, fraqueza telegrafada, arena/contexto, e recompensa memorável.

---

## 47. CHEFES MARÍTIMOS (criaturas)

### 47.1 **Quebra-Casco, o Rei-Caranguejo** (Arquipélago Verde / cavernas costeiras)
Caranguejo colossal que guarda uma caverna-tesouro. Fase 1: pinças e investida (destruir/atordoar as pinças). Fase 2: enfurecido, desmorona a caverna (esquivar quedas). Fraqueza: articulações sob a carapaça após atordoamento. **Espólio:** carapaça-escudo, muita carne, primeira relíquia. Ensina: combate contra grandes, uso do ambiente. Chefe "iniciante", em terra/raso.

### 47.2 **A Mãe-Elétrica** (Mar Cinzento)
Enguia-elétrica gigante num naufrágio inundado. Descarrega o campo (não tocar a água energizada; usar plataformas secas). Fraqueza: órgão elétrico exposto ao descarregar. **Espólio:** órgão elétrico maior, couro, esquema (energizar cristais). Ensina: gestão de posicionamento/ambiente elétrico.

### 47.3 **Náglfar, a Que-Enrola** (Abismo Azul, evento naval)
Serpente-marinha que enrosca e esmaga o casco. Combate naval + convés: cortar os anéis (balista/arpão/machado), evitar a cabeça. Fase final: bote total (recolher velas, manobra). **Espólio:** couro de serpe, dente grande, óleo raro. Ensina: combate naval contra criatura, reparo sob pressão.

### 47.4 **O Roedor-de-Casco** (Fenda Negra; ligado a Kael)
Leviatã-menor que ataca por baixo, mordendo a quilha; some e volta (o pavor do "onde está?"). Iscar com som/luz para prever o bote; arpões pesados o prendem para a janela de dano. Clímax da missão de Kael. **Espólio:** dente/escama/sangue abissal, esquema anti-criatura. Ensina: caça abissal, uso de arpão pesado, nervos.

### 47.5 **Boca-do-Fundo** (Abismo profundo)
Peixe-colossal cuja boca engole barcos pequenos; emerge do breu. Evasão de investidas de boca aberta; atacar o interior/guelras quando "boceja". **Espólio:** material colossal, relíquia engolida, lore. Ensina: escala e evasão, respeito ao abismo.

---

## 48. CHEFES PIRATAS (humanos)

### 48.1 **Barba-de-Ferro, o Saqueador de Docas** (Mar dos Corsários)
Chefe de nível inicial-médio. Chalupa armada + tripulação numerosa; ataca ao amanhecer. Batalha naval → abordagem. Fraqueza: previsível, sem tática de tempestade. **Espólio:** recompensa, esquema de canhão, seu sabre. Ensina: primeira batalha naval de chefe, abordagem.

### 48.2 **Mira das Marés, a Afundadora** (Mar dos Corsários / Enseada da Âncora Partida)
Capitã carismática, galeão veloz, tática real (usa vento, arpões, fumaça). Pode ser **inimiga, aliada ou rota pirata** conforme escolhas. Como chefe: duelo de manobra e canhão, depois duelo pessoal de sabre no convés (ela respeita quem luta bem). **Espólio/desfecho:** aliança (tripulante/rota pirata), ou sua bandeira/navio. Ensina: combate naval avançado, escolha moral, duelo.

### 48.3 **O Açougueiro do Arquipélago Cinzento** (Mar Cinzento)
Pirata brutal que caça na neblina; luta de emboscada em visibilidade zero (áudio-dependente). Terror humano. Fraqueza: o próprio hábito (padrões sonoros previsíveis). **Espólio:** recompensa alta, machado do Açougueiro, fim de um terror regional. Ensina: combate por som, tensão de neblina.

### 48.4 **Almirante Renegado Halsen** (Rota da Marinha / endgame do crime)
Ex-Marinha caído; nau de guerra pesada, tripulação disciplinada, munição especial. A batalha naval mais difícil "humana". Fase final: abordagem contra a elite dele. **Espólio:** navio de guerra (captura), equipamento militar, lore da conspiração. Ensina: domínio pleno do combate naval, ápice do sistema de crime/lei.

### 48.5 **Corsário Dax, o Rival** (aparições múltiplas → confronto opcional)
O rival recorrente; sua embarcação evolui junto com a do jogador (sempre um par à altura). Confronto(s) que podem terminar em morte, aliança ou respeito. **Espólio/desfecho:** varia (aliado no Mar de Sangue, ou seu navio/relíquia). Ensina: espelho competitivo, rivalidade emocional.

---

## 49. CHEFES ABISSAIS (endgame / horror)

### 49.1 **A Sereia de Véu Negro** (Fenda Negra → Mar de Sangue)
Não é um chefe de HP convencional — é um **duelo psicológico e físico**. Fases: (1) o Canto (resistir à Tensão, não seguir a voz, usar lanterna/revestimento anti-sereia); (2) a Ilusão (arena distorcida, alucinações, distinguir real do falso); (3) a Revelação (a forma monstruosa ataca o convés/nadador; arpões abissais + munição abissal + coragem). Ela **fala** durante a luta (manipulação, verdades venenosas). **Espólio:** Voz de Véu Negro (item lendário), escama lendária, e escolhas de final (destruí-la, aprisioná-la, pactuar). Ensina: o sistema anti-sereia, o horror inteligente, a fronteira do endgame.

### 49.2 **O Bloop** (Silêncio Vermelho, Mar de Sangue)
Uma **presença** mais que um inimigo: um leviatã tão vasto que raramente se vê inteiro. Anunciado por um som grave que enche o mundo (o "bloop"). Encontro de sobrevivência: não se "mata" facilmente — evitar, distrair, sobreviver à sua passagem; ferrá-lo o suficiente para que mergulhe. Opcionalmente caçável no ápice (missão dos Caçadores de Leviatãs). **Espólio:** materiais colossais únicos, título "Matador do Bloop", lore. Ensina: escala sublime, terror, humildade.

### 49.3 **O Coro Afogado** (Correntes de Sangue)
Enxame de sereias-coristas + servos do Culto num ritual. Canto amplificado (Tensão máxima); combate de área (defender o convés/tripulação, silenciar as coristas uma a uma, quebrar o ritual). Testa gestão de tripulação sob pânico. **Espólio:** materiais de sereia em quantidade, interromper/avançar plano do Culto (afeta finais). Ensina: combate de horda + moral da tripulação.

### 49.4 **A Coisa que Sangra o Mar / A Mãe Vermelha** (A Fenda que Sangra — CHEFE FINAL)
A entidade antiga. O clímax de tudo. Não é apenas um monstro: é um **evento de múltiplas fases** que reúne todos os sistemas do jogo:
- **Fase 1 — A Aproximação:** navegar até a fenda através de defesas (leviatãs menores, tentáculos, ondas vermelhas, o mar tentando te repelir). Combate naval de sobrevivência com "A Rubra-Vigília".
- **Fase 2 — O Despertar:** a entidade emerge (uma silhueta que redefine "colossal"); atacar pontos vitais expostos (canhões abissais, balistas, arpões) enquanto evita golpes que arrasam seções do barco; reparar sob fogo apocalíptico; manter a tripulação de não amotinar.
- **Fase 3 — O Coração / A Escolha:** dependendo do caminho — descer/adentrar para atacar o "Coração Afogado" (mergulho supremo), ou usar o artefato do selo, ou aceitar o pacto. Aqui os **finais divergem** (Seção 33.6): matar (final 5), selar (final 7), pactuar (final 6), a revelação (final 9), a vigília (final 10), ou ser devorado (final 8).
- **Presença:** ela distorce o mundo (a lore/finais), fala (ou não), e sua "morte" é ambígua por design — o jogo questiona se algo assim pode morrer.
**Espólio/legado:** o final do jogo, o título "Lenda do Mar de Sangue", itens de New Game+ (ver DLC/roadmap), e um lugar permanente na história do Cinturão de Maré (o próximo mapa rasgado pode levar seu nome).

### 49.5 Filosofia dos Chefes Abissais
Menos "barra de HP", mais **experiência**: horror, escala, escolha e a sensação de que o jogador enfrentou algo maior que ele e sobreviveu (ou não). Cada chefe abissal é um momento que o jogador vai descrever para outras pessoas.

---
## 50. ROADMAP DE DESENVOLVIMENTO

Fases de produção pragmáticas, do protótipo ao lançamento e além. Cada fase tem uma **pergunta central** que precisa ser respondida antes de avançar.

### 50.1 Fase 0 — Protótipo / Vertical Slice (pergunta: *"É divertido navegar e sobreviver?"*)
Foco no núcleo sensorial: física de barco (vela/leme/ondas/vento), 1 medidor de sobrevivência (sede) + pesca + coleta com gancho, 1 ilhota, 1 tempestade, câmera híbrida. Se navegar sob uma tempestade não for emocionante aqui, nada mais importa. **Métrica de sucesso:** o "só mais cinco minutos" já aparece.

### 50.2 Fase 1 — MVP (ver Seção 51)
O loop completo em escala mínima (Mar Inicial + primeira vila). Prova o jogo inteiro em miniatura.

### 50.3 Fase 2 — Alpha (ver Seção 52)
Amplitude de sistemas: 3–4 regiões, facções, combate naval, mergulho médio, craft profundo, primeiros chefes. Jogo "feio mas jogável de ponta a ponta" numa fatia grande.

### 50.4 Fase 3 — Beta (ver Seção 53)
Todas as regiões (incluindo Mar de Sangue), história completa, balanceamento, polimento, conteúdo secundário, performance. Content-complete → bug-fixing.

### 50.5 Fase 4 — Lançamento (ver Seção 54)
Polimento final, acessibilidade, localização, otimização, QA, marketing.

### 50.6 Fase 5 — Pós-lançamento (ver Seção 55)
Correções, quality-of-life, multiplayer cooperativo, DLCs/expansões, New Game+.

### 50.7 Princípios de Produção
- **Vertical antes de horizontal:** provar profundidade num pedaço antes de espalhar largura.
- **O núcleo é sagrado:** navegar+sobreviver+construir tem de ser divertido sozinho, antes de qualquer feature.
- **Cortar cedo:** features que não servem um pilar (Seção 4) morrem no papel.
- **Playtest contínuo:** o medidor de Tensão e a curva de horror precisam de teste humano constante.

---

## 51. MVP JOGÁVEL

O Produto Mínimo Viável prova o **loop inteiro em escala pequena**: uma tarde de jogo que contém, em miniatura, tudo o que o jogo completo será.

### 51.1 Escopo do MVP
- **1 barco pequeno navegável** (jangada/bote) com física de vela+remo+leme e dano de casco simples.
- **Coleta de recursos flutuantes** com gancho (madeira, pano, barril).
- **1 ilha pequena explorável** (praia + interior + 1 caverna) com recursos (madeira, pedra, cocos, ervas).
- **Sobrevivência: fome e sede** (2 medidores) com fontes (pesca, cocos, chuva).
- **Pesca simples** (vara/rede) → cozinhar no fogão.
- **Craft básico** (mesa simples + fogão): tábua, bandagem, isca, peixe grelhado, reparo.
- **Chuva enchendo coletor** (o loop clima→água).
- **1 pirata simples no mar** (arquétipo Abutre) — 1 encontro de combate naval/abordagem básico.
- **1 vila pequena** com comércio simples + **1 cartaz de procurado** (aceitar → caçar o pirata → recompensa).
- **Combate básico** corpo a corpo (faca/sabre) + 1 arma de pólvora (pistola).
- **1 mergulho raso** (fôlego nu) com oxigênio + coleta subaquática (pérola/coral) + **1 tubarão** (predador).
- **Sistema de vento simples** (direção + força afetando velocidade).
- **1 upgrade básico de barco** (jangada → bote de pesca) no estaleiro da vila.
- **Ciclo dia/noite** e 1 tempestade scriptada.

### 51.2 O que o MVP Prova
Que o pêndulo tensão/alívio funciona; que construir/melhorar vicia; que o combate e o mergulho são divertidos; que a vila/cartaz dá propósito; que a sobrevivência pressiona sem frustrar. Se o MVP é divertido por 2–3 horas, o jogo completo tem fundação.

### 51.3 Fora do MVP (explicitamente)
Sem estações, sem regiões avançadas, sem Mar de Sangue, sem tripulação, sem facções complexas, sem chefes grandes, sem semiprocedural extenso, sem história completa. (Detalhe em Seção 56.)

---

## 52. VERSÃO ALPHA

**Objetivo:** amplitude de sistemas e uma fatia grande jogável de ponta a ponta (feia, mas funcional).

### 52.1 Conteúdo
- **4 regiões:** Mar Inicial, Arquipélago Verde, Costas Medievais, Mar dos Corsários (o "meio-jogo").
- **Sobrevivência completa:** todos os medidores (incl. temperatura, oxigênio, Tensão básica).
- **Sistema de barco:** até classe 6 (Navio Médio); construção modular plena; dano localizado.
- **Craft profundo:** maioria das estações e ramos (metal, comida, munição, velas, alquimia básica).
- **Combate naval completo:** canhões, balistas, arpões, abordagem, munição especial.
- **Mergulho médio:** tiers 1–6; primeiras ruínas; Mar Cinzento parcial.
- **Facções e reputação:** as principais (Vilas, Marinha, Piratas, Guilda) com reações e Heat.
- **Cartazes e caça-recompensa** funcionais.
- **Clima e estações:** ciclo completo (4 estações) e todos os estados de clima principais.
- **Primeiros chefes:** Quebra-Casco, Barba-de-Ferro, A Mãe-Elétrica.
- **Tripulação:** sistema básico (recrutar, moral, papéis).
- **Eventos dinâmicos:** o catálogo principal.
- **História:** Atos I–II jogáveis.

### 52.2 Foco Técnico
Ferramentas de mundo (geração semiprocedural de ilhas), IA de facções/piratas/criaturas, salvamento/persistência do mundo e do barco, streaming de mundo aberto (performance), pipeline de arte.

### 52.3 Perguntas a Responder
Os sistemas se combinam bem? A economia fecha? A curva de dificuldade regional funciona? A IA parece inteligente? O barco em escala grande ainda é divertido?

---

## 53. VERSÃO BETA

**Objetivo:** content-complete + balanceamento + polimento. O jogo inteiro está lá; agora fica bom.

### 53.1 Conteúdo
- **Todas as 10 regiões**, incluindo Abismo Azul, Fenda Negra e **Mar de Sangue**.
- **História completa** (Atos I–V, todos os finais).
- **Todos os chefes** (marítimos, piratas, abissais, incl. a entidade final).
- **Mergulho completo** (tiers 1–10), todas as ruínas talassinas.
- **Todas as facções** (incl. Culto, Caçadores, Povos Selvagens, Sereias) e o endgame social.
- **Barco até classe 10** ("A Rubra-Vigília") e o sistema anti-sereia/pressão/abissal.
- **Missões secundárias** completas (moldes procedurais + âncoras à mão).
- **Bestiário completo** e sistema de coragem/Tensão pleno.

### 53.2 Foco
- **Balanceamento:** economia, curva de dificuldade, sobrevivência justa, recompensas, ritmo tensão/alívio.
- **Polimento sensorial:** VFX de água/clima/Mar de Sangue, áudio adaptativo, animações, feedback.
- **Estabilidade:** performance em mundo aberto, bugs de física/persistência, memória.
- **Acessibilidade e localização** entram aqui.
- **Playtest amplo** (fechado → aberto) para achar frustrações e "muros".

---

## 54. VERSÃO FINAL (LANÇAMENTO)

**Objetivo:** a melhor primeira impressão possível e um jogo estável, acessível e polido.

### 54.1 Checklist de Lançamento
- Otimização de performance (frame estável em hardware-alvo; mundo aberto sem stutter).
- QA/bug-fixing intensivo (foco em progressão, salvamento, softlocks).
- Acessibilidade completa (Seção 37.3).
- Localização (idiomas principais; PT-BR nativo).
- Onboarding/tutorial refinado (a curva das primeiras 2 horas é decisiva).
- Balanceamento final via dados de beta.
- Áudio/música masterizados; dublagem finalizada.
- Marketing/demo (a demo = uma versão curada do MVP/vertical slice).
- Suporte a controle/teclado; salvamento em nuvem; conquistas.

### 54.2 Definição de "Pronto"
Um jogador novo consegue: sobreviver às primeiras horas sem frustração injusta, entender o loop sozinho, sentir o pêndulo tensão/alívio, chegar ao "só mais cinco minutos", e vislumbrar o vermelho no horizonte como um sonho/pesadelo distante que ele quer alcançar. Um veterano consegue: chegar ao Mar de Sangue, enfrentar a entidade, e alcançar um final que reflita suas escolhas.

---

## 55. DLCs E EXPANSÕES

Ideias de pós-lançamento que estendem os pilares sem trair a identidade.

### 55.1 Expansões Grandes
- **"As Profundezas Congeladas":** uma nova região polar (para além do Mar Cinzento) com biomas de gelo, criaturas árticas (o Kraken-de-gelo), navegação entre icebergs, e uma civilização soterrada no gelo. Novo tier de sobrevivência ao frio.
- **"O Arquipélago Esquecido":** ilhas talassinas emersas por um recuo de maré, com dungeons terrestres, lore profunda dos Talassinos, e um segundo caminho de endgame (selar a fenda "pela raiz").
- **"A Guerra das Bandeiras":** expansão de conflito de facções — o jogador pode fundar/comandar uma frota própria, capturar territórios, e travar uma guerra Marinha × Irmandade × Culto em larga escala.

### 55.2 DLCs Menores / Conteúdo
- Pacotes de customização (velas, pinturas, figuras de proa, bandeiras).
- Novas criaturas/chefes-caçada para os Caçadores de Leviatãs.
- Novos finais/rotas de história.
- Modo "Capitão Fantasma" (roguelike: uma corrida do zero ao Mar de Sangue com permadeath e recompensas meta).
- Instrumentos/canções de taverna colecionáveis (mini-metajogo musical).

### 55.3 New Game+
Recomeçar mantendo conhecimento (receitas/bestiário/mapa) e um item legado do final anterior, com um mundo mais duro e novos segredos (o Mar de Sangue "lembra" de você). Recontextualiza a rejogabilidade.

### 55.4 Modo Cooperativo (ver Seção 60)
Tratado como grande atualização pós-lançamento.

---

## 56. SISTEMAS FORA DO MVP (escopo protegido)

Explicitamente **adiados** para proteger o foco e o cronograma do MVP. Cortá-los cedo é uma decisão de design, não uma falha.

- **Estações do ano** (só no Alpha+).
- **Regiões avançadas** (Cinzento, Abismo, Fenda, Mar de Sangue).
- **Sistema completo de facções/reputação** (MVP tem só reação simples de vila/pirata).
- **Tripulação e moral** (MVP é solo).
- **Combate naval avançado** (balistas, munição especial, frotas) — MVP tem canhão básico/abordagem simples.
- **Mergulho profundo** (tiers 4–10, pressão, ruínas grandes) — MVP tem só fôlego nu raso.
- **Chefes grandes** (MVP tem no máximo o pirata simples e o tubarão).
- **Geração semiprocedural extensa** (MVP usa 1 ilha à mão).
- **História completa/dublagem** (MVP tem só o gancho e o cartaz).
- **Alquimia avançada, culto, sereias, entidade** (todo o horror de endgame).
- **Multiplayer** (grande atualização futura).
- **Economia complexa/rotas comerciais/leilões** (MVP tem compra/venda simples).

**Regra:** qualquer um desses só entra depois que o MVP provar que o núcleo diverte. Escopo é o maior risco de um jogo assim.

---
## 57. RISCOS TÉCNICOS

Os maiores perigos de engenharia e as mitigações. Um jogo de oceano aberto 3D com física, mundo semiprocedural e horror é ambicioso; conhecer os riscos é metade da batalha.

### 57.1 Física de Oceano + Barco (RISCO ALTO)
Ondas dinâmicas + flutuabilidade + barco modular deformável + estabilidade/adernar + mergulho é o coração e o maior risco.
- **Mitigação:** usar simulação de oceano por Gerstner/FFT para visual + um modelo de flutuabilidade simplificado por "pontos de flutuação" no casco (não simular cada tábua fisicamente). Barco modular com física agregada (não corpo mole real). Prototipar cedo (Fase 0). Ter um "modo de mar calmo" de fallback para performance.

### 57.2 Mundo Aberto / Streaming (RISCO ALTO)
Um oceano gigante com ilhas, vilas povoadas, criaturas e persistência exige streaming e LOD agressivos.
- **Mitigação:** mundo em tiles com carregamento assíncrono; o oceano é "barato" (a maior parte é água); ilhas/vilas como "ilhas de detalhe" que carregam por proximidade; níveis de detalhe fortes; culling por névoa/curvatura. A névoa e a curvatura do horizonte (temáticas) ajudam a esconder o streaming.

### 57.3 Água Volumétrica + Mergulho (RISCO MÉDIO-ALTO)
Renderizar acima e abaixo d'água, transição de superfície, luz volumétrica no abismo, e o vermelho do Mar de Sangue.
- **Mitigação:** shaders de água em camadas (superfície, subaquático, profundidade/fog volumétrico); a escuridão do abismo é aliada (menos a renderizar); o Mar de Sangue é um "modo" de pós-processo e fog.

### 57.4 IA em Escala (RISCO MÉDIO)
Facções, frotas piratas, criaturas com ecologia, tripulação, tudo reativo.
- **Mitigação:** IA por níveis de simulação (LOD de IA — entidades distantes simuladas de forma abstrata/estatística, detalhadas só perto); comportamentos por máquina de estados + utility AI; "diretor" de eventos dinâmicos que gerencia densidade.

### 57.5 Persistência / Salvamento (RISCO MÉDIO)
Salvar o mundo (ilhas modificadas, vilas queimadas, reputação, barco modular, tripulação, inventário em 3 camadas).
- **Mitigação:** salvar deltas (só o que mudou do estado semente); serialização robusta do barco modular; testes de save/load contínuos desde o Alpha.

### 57.6 Sincronização Multiplayer (RISCO ALTO — se/quando)
Física de barco compartilhado, mundo persistente, criaturas — netcode difícil.
- **Mitigação:** projetar o núcleo single-player "multiplayer-aware" desde cedo (autoridade clara, estado determinístico onde possível), mas só implementar co-op depois do lançamento; começar com co-op pequeno (2–4) em um barco, não MMO.

### 57.7 Escopo (RISCO MÁXIMO — o de verdade)
O maior risco não é técnico, é **ambição**. A lista de features é enorme.
- **Mitigação:** o MVP e o "fora do MVP" (Seções 51, 56) existem exatamente para isso. Vertical slice primeiro. Cortar sem dó. Um jogo menor e polido > um jogo gigante e quebrado.

### 57.8 Horror que Funciona (RISCO DE DESIGN)
Medo é difícil de acertar e fácil de estragar (previsível, injusto, ou bobo).
- **Mitigação:** playtest de Tensão constante; telegrafia justa; horror por som/ausência mais que por "jump scares"; a curva de sedução→medo é sagrada.

---

## 58. SUGESTÃO DE ENGINE

### 58.1 Recomendação Principal: **Unreal Engine 5**
- **Por quê:** renderização de água/oceano de ponta (o oceano é a estrela), Nanite/Lumen para ilhas e iluminação dramática (vilas ao entardecer, abismo escuro, Mar de Sangue), sistema de física robusto (Chaos), World Partition para mundo aberto/streaming, forte pipeline de arte "realista-estilizado", excelente áudio (MetaSounds para trilha adaptativa e áudio 3D), e Niagara para VFX (chuva, espuma, névoa rubra, bioluminescência).
- **Trade-off:** mais pesado, curva de aprendizado, custo de performance em hardware modesto (mitigável com escalabilidade).

### 58.2 Alternativa: **Unity 6 (HDRP)**
- **Por quê:** mais leve e flexível, ótimo para times menores, grande ecossistema de assets (incl. sistemas de oceano prontos como base), bom para prototipagem rápida do Fase 0.
- **Trade-off:** mais trabalho manual para atingir o mesmo teto visual de água/iluminação; exige mais engenharia própria.

### 58.3 Veredito
**Unreal 5** para a visão completa (o oceano cinematográfico e o horror de iluminação são vendas-chave). **Unity** é válido se o time for pequeno/indie e priorizar velocidade de iteração e controle. A decisão deve considerar o time real; ambos entregam o jogo. Recomendação: prototipar o Fase 0 rápido (onde o time for mais produtivo) e comprometer-se na transição para o MVP.

### 58.4 Ferramentas de Apoio
- **Houdini** (geração procedural de ilhas/terreno/props, oceano).
- **Blender/ZBrush + Substance** (criaturas, barcos, props, materiais artesanais).
- **Wwise/FMOD** (áudio adaptativo, se não usar MetaSounds).
- **Perforce/Git-LFS** (versionamento com assets pesados).
- Ferramentas internas: editor de barco modular, editor de biomas/ilhas, editor de tabelas de recurso/loot, "diretor" de eventos.

---

## 59. ESTRUTURA DE CENAS / PREFABS

Arquitetura de conteúdo modular para produção eficiente. (Termos genéricos; "prefab" = Blueprint/Actor em UE, Prefab em Unity.)

### 59.1 Cenas / Mapas
- **Cena de Mundo (Oceano):** o mundo aberto persistente, dividido em tiles/World Partition por região. Contém o oceano, o sistema de clima/tempo, o "diretor" de eventos, e os pontos de streaming de ilhas/vilas.
- **Cenas de Interior (opcional):** interiores grandes (grandes cavernas, ruínas complexas, porões de navios-chefe) como sub-níveis carregados por proximidade/gatilho, para performance e detalhe.
- **Cena de Menu/Frontend** e **Cena de Boot/Persistência**.

### 59.2 Prefabs-Núcleo
- **Prefab de Barco (modular):** casco-base por classe + slots de grid; cada **Módulo** (canhão, mesa, baú, mastro, vela, etc.) é um prefab encaixável com dados (peso, função, HP, custo). O barco do jogador é uma composição serializável.
- **Prefab de Personagem:** Jogador, Tripulante, NPC, Inimigo — compartilham um núcleo (locomoção, sobrevivência, combate, inventário) com dados/comportamentos plugáveis.
- **Prefab de Criatura:** esqueleto comum (percepção, IA de comportamento, ataque, drop) parametrizado por espécie (do peixinho ao leviatã), via a "ficha de bestiário" (Seção 24.7).
- **Prefab de Ilha (montável):** um **template de bioma** + slots para pontos de interesse (destroço, caverna, acampamento, ruína, vila), populado por tabelas (recurso/fauna) — base da geração semiprocedural.
- **Prefab de Vila:** grid/estradas + prefabs de edifícios (taverna, ferreiro, docas, mercado, mural, casas) + prefabs de NPC de ambiente com rotinas.
- **Prefab de Estação de Craft:** dado + UI + tabela de receitas.
- **Prefab de Item:** dado (peso, empilhamento, perecível, molhável, qualidade) + malha/ícone; usado no mundo, inventário e comércio.
- **Prefab de Evento Dinâmico:** gatilho + condições + spawns + resolução (o "diretor" instancia).

### 59.3 Sistemas (Managers / Subsistemas)
- **Ocean/Weather Manager** (estado do mar, vento, clima, ondas, estações, dia/noite).
- **World/Region Streamer** (carga de tiles, LOD, persistência de deltas).
- **Faction/Reputation System** (medidores, Heat, reações).
- **Event Director** (densidade e disparo de eventos dinâmicos por região/regras).
- **Survival System** (medidores do jogador/tripulação).
- **Crew/Morale System.**
- **Save System** (deltas + serialização do barco/mundo/estado).
- **Tension/Horror System** (medidor + efeitos AV + comportamento de criatura).
- **Economy System** (preços regionais, oferta/procura, sinks).
- **Audio Director** (mixagem adaptativa por região/clima/Tensão/combate).

### 59.4 Filosofia de Dados
**Data-driven ao máximo:** itens, receitas, criaturas, ilhas, loot, preços, eventos definidos em **tabelas/data assets** editáveis por designers sem código. Isso acelera balanceamento (crítico na Beta) e conteúdo. Herança/composição sobre duplicação.

### 59.5 Convenção de Organização
Pastas por domínio (Ocean, Ship, Creatures, Islands, Villages, Items, Factions, UI, Audio, VFX, Story), nomeação consistente (prefixos por tipo), e uma "biblioteca de blocos" reutilizáveis (props de vila, rochas, corais, destroços) para montar mundo rápido e coeso.

---

## 60. MULTIPLAYER OPCIONAL

Tratado como **grande atualização pós-lançamento**, não requisito de MVP (Seção 57.6). A fantasia cooperativa de tripular um navio junto é poderosa e casa com o jogo — mas o single-player vem primeiro.

### 60.1 Visão: Co-op de Tripulação (2–4 jogadores)
Vários jogadores compartilham **um barco** (o barco de um deles é o "host"/base) ou uma pequena frota. A fantasia: um no leme, um nos canhões, um reparando o casco, um mergulhando — a mesma divisão de postos que a tripulação de IA, mas com amigos. Abordagens, tempestades e o Mar de Sangue viram experiências sociais inesquecíveis.

### 60.2 Divisão de Papéis (o cerne do co-op)
Cada jogador pode assumir postos dinamicamente: **Capitão/Leme**, **Artilharia**, **Reparos/Baldeação**, **Velas/Manobra**, **Mergulho/Exploração**, **Vigia (luneta)**. Sob combate ou tempestade, a coordenação vira gameplay puro (gritar "rombo a bombordo!", "recarrega o canhão dois!"). Substitui/coexiste com a tripulação de IA (postos vazios são ocupados por IA).

### 60.3 Modos
- **Co-op de Campanha:** jogar a história/mundo juntos (progresso compartilhado no barco-base).
- **Co-op Livre / Sandbox:** explorar/sobreviver sem foco narrativo.
- **Frota Cooperativa:** cada jogador tem seu barco, navegando juntos (mais difícil tecnicamente).
- **(Futuro/experimental) PvPvE leve:** encontros entre grupos de jogadores no Mar dos Corsários, com opção de pirataria consentida — cuidadoso para não trair o tom.

### 60.4 Desafios e Decisões de Design
- **Netcode de física de barco compartilhado** (autoridade do host no barco; interpolação; ver Seção 57.6).
- **Persistência compartilhada** (de quem é o progresso? — modelo "barco-base do host" ou progresso vinculado à sessão/grupo).
- **Escala do horror em grupo** (o medo dilui em companhia — o Mar de Sangue precisa de ajustes: isolar jogadores, canto que afeta individualmente, eventos que separam o grupo).
- **Balanceamento** (mais mãos = mais poder; escalar dificuldade/inimigos com o tamanho do grupo).
- **Drop-in/drop-out** e amigos entrando/saindo sem quebrar a persistência.

### 60.5 Por que vale a pena (mas depois)
O co-op multiplica a rejogabilidade e o boca-a-boca (clips de tempestades e leviatãs com amigos vendem o jogo). Mas exige uma base single-player sólida e "multiplayer-aware" (Seção 57.6). Fazer certo depois > fazer mal no lançamento.

---
# APÊNDICES

Material complementar de produção: glossário, exemplos de sessão, fichas preenchidas, tabelas de referência, extratos de lore e catálogos expandidos. Servem de referência prática para a equipe de desenvolvimento.

---

## APÊNDICE A — GLOSSÁRIO DO CINTURÃO DE MARÉ

Vocabulário do mundo, para coesão de escrita, dublagem e localização.

### A.1 Geografia e Mundo
- **Cinturão de Maré:** o mundo do jogo; oceano vasto com arquipélagos, sem continente conhecido.
- **Mar de Sangue:** a região lendária e vermelha do endgame; "a Ferida do Mundo".
- **A Fenda que Sangra:** a ferida no fundo por onde a entidade sangra para o mar; coração do endgame.
- **Borda Rubra:** a fronteira/entrada do Mar de Sangue.
- **Águas Livres:** qualquer mar sem lei nem selo; jargão pirata.
- **Ilha-Âncora:** ilha feita à mão (com lore/chefe), oposto das ilhas semiprocedurais.
- **O Fundo:** eufemismo para o abismo e o que vive nele; "ir pro Fundo" = morrer/enlouquecer.

### A.2 Facções e Sociedade
- **Coroa Salgada:** a autoridade marítima; a Marinha é seu braço.
- **Irmandade da Âncora Partida:** a confederação pirata.
- **A Rede das Correntes:** a Guilda dos Mercadores.
- **A Ordem do Arpão:** os Caçadores de Leviatãs.
- **Culto da Maré Rubra / Os Que Sangram pelo Mar:** a seita do horror.
- **Talassinos:** a civilização antiga afogada; "os ouvintes do mar".
- **Coroas Salgadas:** a moeda (sal prensado + metal).

### A.3 Gíria de Marinheiro (para diálogo e sabor)
- **"Pernas de mar":** habilidade de não enjoar; veterania.
- **"Beber do salgado":** morrer afogado.
- **"Ouvir o Fundo":** enlouquecer pela influência da maré/sereia.
- **"Vela no horizonte":** perigo/oportunidade se aproximando.
- **"Cravar a bandeira":** declarar-se (facção) abertamente.
- **"Maré vermelha":** presságio de desgraça; antiga maldição.
- **"Dar de comer à sereia" / "virar papinha de sereia":** morrer no Mar de Sangue despreparado.
- **"Coração de Carvalho":** um barco/marinheiro que aguenta tudo (também nome do Navio Médio).
- **"Barlavento" / "Sotavento":** lados de vento (a favor/contra) — tática naval.
- **"Bordejar":** ziguezaguear contra o vento.

### A.4 Termos de Sistema (para a equipe)
- **Tensão:** o medidor de medo/sanidade marítima (motor do horror).
- **Heat:** o nível de procurado do jogador junto à Marinha.
- **Condição de Capitão:** o buff de bem-estar (alimentado+descansado+aquecido).
- **Ficha de Bestiário:** o template de dados de cada criatura.
- **Diretor:** o subsistema que orquestra eventos dinâmicos.
- **Sino de Ruptura / Anti-Sereia / Bússola Rubra / Mapa de Sangue / Metal Abissal:** o "kit de endgame".

---

## APÊNDICE B — "UM DIA NA VIDA" (sessões de exemplo por fase)

Passeios narrativos que ilustram o jogo em cada estágio, úteis para alinhar visão e para material de marketing/demo.

### B.1 A Primeira Manhã (Mar Inicial — Hora 1)
O jogador acorda na jangada ao raiar do sol. O medidor de sede pisca. Não há vento; ele rema até uma tábua flutuante e a puxa com o gancho. Uma gaivota grita. Ele avista a Ilhota do Coco Torto. Rema até lá, escorrega na areia molhada, encontra um coco (bebe — a sede alivia, um pequeno alívio quase emocionante), colhe fibra e madeira. Um caranguejo o belisca; ele o mata com a faca enferrujada e o grelha numa fogueirinha na praia. Nuvens se juntam. Ele volta correndo à jangada e, sob a primeira garoa, posiciona um barril improvisado para coletar água. A garoa vira chuva. Ele se abriga sob um pano, tremendo (temperatura caindo), assistindo o barril encher — sobrevivência é isso: pequenas vitórias contra um mar imenso. **Emoção-alvo: vulnerabilidade e ternura.**

### B.2 O Primeiro Porto (Costas Medievais — Hora 8)
Agora num bote de pesca com uma vela de verdade, o jogador chega a Porto Maré-Mansa ao entardecer. Lanternas quentes acendem nas docas. Ele atraca, vende peixe defumado no mercado, compra pregos e uma corda no ferreiro. Na taverna, música e risos; um marinheiro bêbado conta que "o Barba-de-Ferro anda saqueando ao amanhecer". No mural, um cartaz: o rosto envelhecido de Barba-de-Ferro, recompensa em coroas salgadas. O jogador arranca o cartaz, guarda no Diário. Conhece Alaric, o cartógrafo, que empalidece ao ver o mapa rasgado do jogador. "Onde você conseguiu isso?" **Emoção-alvo: pertencimento e mistério.**

### B.3 A Primeira Tempestade de Verdade (Mar Cinzento — Hora 25)
Escuna pequena, primeira cabine. O céu ao norte é uma parede negra; o sino de tempestade badala. O jogador recolhe metade da vela, amarra os barris, segura o leme. Ondas grandes erguem e jogam o barco; a chuva mascara os sons; um raio ilumina — velas piratas! O Açougueiro caça na neblina. O jogador escolhe fugir a favor do vento, baldeando um rombo, o coração na garganta. Um vulto passa sob o casco. Ele não olha. Só rema o leme e reza ao Mar Provedor. **Emoção-alvo: adrenalina e terror gerenciável.**

### B.4 A Descida (Abismo Azul — Hora 45)
Caravela de exploração ancorada sobre uma ruína talassina. O jogador equipa o traje de pressão e a lanterna abissal, respira fundo, e desce pela corrente do sino de mergulho. A luz solar some aos poucos; o azul vira breu; a respiração ecoa. Colunas de pedra pálida surgem — uma cidade afogada. Bioluminescência roxa. Um som grave, distante, enorme. Ele apaga a lanterna por um instante (o predador-que-segue-a-luz ronda) e avança no escuro pela memória, tateando até um cofre talassino: uma relíquia e um fragmento de mapa. A Tensão está alta; ele vê um vulto que talvez não exista. O ar acaba. Ele sobe, e a silhueta da caravela contra a superfície nunca pareceu tão acolhedora. **Emoção-alvo: assombro e horror sublime.**

### B.5 A Vigília (limiar do Mar de Sangue — Hora 80+)
"A Rubra-Vigília" está pronta: casco de metal abissal, velas tratadas, lanternas anti-sereia acesas, canhões abissais carregados, tripulação de elite em seus postos, a Bússola Rubra apontando para o vermelho. Nerin, a sobrevivente, sussurra no cais: "Você vai ouvir a sua mãe chamar. Não é ela." O jogador crava a bandeira, aponta a proa para a névoa escarlate. As primeiras notas de um canto distante chegam com o vento. A tripulação silencia. O horizonte sangra. **Emoção-alvo: coragem no limiar do abismo.**

---

## APÊNDICE C — FICHAS DE BESTIÁRIO PREENCHIDAS (exemplos-modelo)

Exemplos completos do template da Seção 24.7, para guiar a produção do bestiário inteiro.

### C.1 Ficha: **Tubarão-cinza (Corta-maré)**
- **Zona:** média profundidade (superfície de águas médias).
- **Comportamento:** predador; caça por sangue/agitação; testa antes de investir.
- **Percepção:** sangue (forte), vibração/agitação (média), visão (média).
- **Ataque:** investida com mordida; circula a presa; ataca nadadores e reboque baixo.
- **Fraqueza:** focinho (atordoa ao golpear); perde interesse se a presa fica imóvel e não sangra.
- **Espólio:** couro de tubarão (roupas/trajes), 3–5 dentes (armas/troféu/isca), óleo (lanterna/combustível), barbatana (comida rara/comércio).
- **Valor de Troféu:** médio.
- **Tensão que provoca:** média (a barbatana cortando a superfície é um clássico do medo).
- **Lore do Diário:** *"O primeiro predador que ensina o mergulhador a temer a própria água. Onde há um, há sangue; onde há sangue, há muitos."*

### C.2 Ficha: **Predador-que-segue-a-luz (Faminto-pálido)**
- **Zona:** profundidade escura / Fenda Negra.
- **Comportamento:** predador emboscador; persegue obstinadamente qualquer fonte de luz.
- **Percepção:** luz (extrema — cego para o resto), som (baixa), vibração (média).
- **Ataque:** bote silencioso do escuro em direção à luz; agarra e arrasta.
- **Fraqueza:** a própria fixação — apagar toda a luz o desorienta e ele perde a presa; vulnerável quando confuso no escuro (mas então você também está cego).
- **Espólio:** olho fosforescente (lanterna abissal/alquimia), pele translúcida (camuflagem/alquimia), sangue abissal (pouco).
- **Valor de Troféu:** alto (difícil de caçar sem luz).
- **Tensão que provoca:** muito alta (obriga a mergulhar no breu voluntariamente).
- **Lore do Diário:** *"Ele não quer você. Quer a sua luz. E você precisa da luz para viver aqui embaixo. Escolha."*

### C.3 Ficha: **Sereia de Véu Negro** (quase-chefe/NPC)
- **Zona:** Fenda Negra → Mar de Sangue.
- **Comportamento:** manipuladora predadora; inteligente; usa canto e ilusão; foge se sobrepujada (retorna transformada).
- **Percepção:** som/voz (ela ouve seus pensamentos, na lore), Tensão do jogador (se alimenta do medo), luz (evita a anti-sereia).
- **Ataque:** Canto (dispara Tensão, atrai o barco/nadador), Ilusão (distorce a arena, planta falsas imagens), e a Revelação (forma monstruosa: mandíbulas duplas, garras, investida no convés).
- **Fraqueza:** lanterna/revestimento anti-sereia (quebram o canto), tintura anti-medo (protege a mente), silêncio (não escutar — recolher velas, remo, cera), munição/arpão abissal (na forma revelada).
- **Espólio:** Voz de Véu Negro (item lendário/final), escama de sereia lendária, lágrima abissal.
- **Valor de Troféu:** lendário.
- **Tensão que provoca:** máxima.
- **Lore do Diário:** *"Ela sabe o nome de quem você perdeu. Vai usá-lo. Não é ela. Não é ela. Não é ela."*

### C.4 Ficha: **Baleia-do-Cinzento (Grão-Cantora)**
- **Zona:** Mar Cinzento (superfície/média).
- **Comportamento:** passiva/majestosa; migra; canta (som ambiente belo, não hostil).
- **Percepção:** som (alta), presença (evita barcos agressivos).
- **Ataque:** nenhum (só perigo acidental pelo tamanho/cauda se acuada).
- **Espólio (se caçada — escolha moral):** muito óleo (o mais valioso), muita carne, osso (material/estrutura), âmbar-do-mar (raro). Caçá-la afeta reputação com Caçadores (+) e alguns Povos (−).
- **Valor de Troféu:** alto (e moralmente pesado).
- **Tensão que provoca:** nenhuma (na verdade, reduz — é um momento de paz/assombro).
- **Lore do Diário:** *"Ela cantava antes de nós e cantará depois. Matá-la enche o porão e esvazia algo dentro de você."*

---
## APÊNDICE D — TABELAS DE REFERÊNCIA E BALANCEAMENTO (valores-semente)

Valores **iniciais de referência** para a equipe começar o balanceamento (tudo ajustável via dados — Seção 59.4). Unidades in-game.

### D.1 Medidores de Sobrevivência (drenagem base, em pontos/minuto de jogo, escala 0–100)
| Medidor | Drenagem parada | Em esforço | Modificadores fortes |
|---|---|---|---|
| Fome | 0,4 | 0,8 | frio (+50%), cura ativa (+) |
| Sede | 0,6 | 1,2 | calor (+80%), esforço/sol (+) |
| Stamina | regenera parada | esvazia em ~8s de corrida | fome/sede baixam o teto |
| Fadiga | +0,3 | +0,5 | noite acordado (+), só zera dormindo |
| Temperatura | tende ao ambiente | — | roupa, fogo, umidade, região |
| Oxigênio | — | ~60–90s de fôlego nu | pulmão/tanque/poção estendem |
| Tensão | tende a cair devagar | sobe por gatilho | luz/companhia (−), abismo/canto (+) |

**Faixas de dano:** cada medidor crítico (<10) causa perda de HP de ~0,5–1,5/min, escalando com a região. Nunca instantâneo (exceto afogamento e pressão sem equipamento, que são rápidos e telegrafados).

### D.2 Progressão de Barco (custo relativo aproximado — em "coroas + recursos-chave")
| Classe | Custo relativo | Recurso-gate | Desbloqueia |
|---|---|---|---|
| 1. Jangada | inicial | — | remo, 1 slot |
| 2. Bote | baixo | madeira | vela, 3 slots, rede |
| 3. Veleiro Leve | baixo-médio | madeira nobre | velocidade, forja pequena |
| 4. Escuna | médio | ferro | cabine, estabilidade |
| 5. Chalupa Armada | médio | ferro + pólvora | 1º canhão, amuradas |
| 6. Navio Médio | médio-alto | aço + carvalho-do-mar | casa completa, tripulação |
| 7. Caravela | alto | cristal marinho | mergulho, casco reforçado |
| 8. Galeão de Guerra | alto | muito ferro/aço | bordadas múltiplas |
| 9. Nau Abissal | muito alto | metal abissal (parcial) | pressão, sino de ruptura |
| 10. Rubra-Vigília | ápice | metal abissal pleno + relíquias | anti-sereia, Mar de Sangue |

### D.3 Zonas de Profundidade (pressão × equipamento)
| Camada | Prof. relativa | Equip. mínimo | Ameaça |
|---|---|---|---|
| Recife raso | 0–15m | fôlego nu | leve |
| Média | 15–40m | máscara + tanque primitivo | tubarões, moréias |
| Escuro inicial | 40–80m | roupa reforçada | peixe-cego, lula |
| Abismo Azul | 80–200m | equip. de pressão + lanterna | predador-da-luz, leviatã-menor |
| Fenda Negra | 200–400m | armadura abissal | horror, tentáculos |
| Fundo da Fenda | 400m+ | traje rubro | entidade, colossos |

### D.4 Economia (preços-semente por região, item comum "peixe defumado x1")
- Vila pesqueira (oferta alta): venda baixa / compra barata.
- Ilha vulcânica (sem pesca): venda alta / compra cara.
- Porto grande: preço médio + variação por evento (festival/escassez).
- Regra: **spread de ~2–4×** entre regiões extremas para viabilizar rotas comerciais lucrativas mas trabalhosas.

### D.5 Curva de Recompensa de Cartazes
| Perigo | Recompensa relativa | Região típica |
|---|---|---|
| ★ | 1× | Mar Inicial/Verde |
| ★★ | 3× | Costas/Corsários |
| ★★★ | 8× | Cinzento |
| ★★★★ | 20× | Abismo/Fenda |
| ★★★★★ | 50×+ (únicos) | endgame/lendários |

### D.6 Diretrizes de Ritmo (o "metrônomo" tensão/alívio)
- Nenhum trecho de tensão máxima deve durar > ~5–8 min sem uma janela de alívio/escolha.
- Nenhum trecho de calmaria total deve durar > ~10 min sem um novo gancho (evento, descoberta, objetivo).
- A cada nova região, 1 "momento-postal" de assombro e 1 "momento-susto" de horror nos primeiros minutos, para fixar o tom.

---

## APÊNDICE E — EXTRATOS DE LORE (documentos in-game)

Textos encontráveis no mundo (garrafas, ruínas, diários de náufragos, tábuas talassinas). Servem de lore ambiental e de referência de tom para os escritores. São **diegéticos** — o jogador os lê no Diário.

### E.1 Do Diário do Explorador Anterior (dono original do mapa)
> *"Dia 61. Alaric me avisou. Eu ri dele. Hoje não rio. A água ficou morna e depois vermelha, e a bússola começou a girar procurando um norte que não existe mais. Ouvi minha irmã me chamar do mar. Ela morreu há dez anos. Tapei os ouvidos e remei. Rasguei o mapa no ponto onde ela apareceu e escrevi a única palavra honesta que me restava: Não."*

### E.2 Tábua Talassina (traduzida pelo Cartógrafo)
> *"Nós ouvimos o Coração no Fundo e pensamos que ouvir era conhecer, e conhecer era comandar. Abrimos a porta para provar que éramos donos da casa. A casa nos engoliu. Que estas pedras afogadas digam ao próximo tolo: o mar não tem dono. O mar tem fome."*

### E.3 Ordem Selada da Coroa Salgada (documento roubável)
> *"Por decreto do Almirantado: toda menção à Maré Rubra é sedição. Nenhum sobrevivente da Fronteira Vermelha deve falar. Nenhum mapa da Fenda deve circular. O povo teme o que compreende; que temam apenas os piratas, e não o Fundo. Queimem os cartazes da Sereia. Enterrem os relatos. A ordem se mantém sobre o silêncio."* — Selo do Almirante [ilegível]

### E.4 Panfleto do Culto da Maré Rubra
> *"O mundo velho apodrece. A Mãe Vermelha não é o fim — é o parto. Ela sangra para que o mar renasça limpo. Não tema a maré: ofereça-se a ela, e seja o primeiro do novo mundo. Os que se afogam por medo perecem; os que se afogam por amor, acordam."*

### E.5 Canção de Taverna: "A Última Vela" (shanty, com lore escondida)
> *"Ó, içai a última vela, rapazes, / que o cinza vira breu; / lá embaixo canta a dama / do véu que Deus perdeu. / Não responda ao nome, filho, / não olhe pro vermelho a arder — / que o mar que te deu o berço / é o mesmo que quer te comer."*

### E.6 Bilhete de Nerin (a sobrevivente)
> *"Se você está lendo isto, você tem o mapa. Então já é tarde para eu te convencer a queimá-lo. Só te peço três coisas: leve gente que você ama e mantenha-os vivos, porque a moral é o seu casco de verdade. Não confie na voz mais bonita. E marque o caminho de volta antes de entrar — porque lá dentro, o vermelho apaga a memória de que existe um lado de fora."*

### E.7 Inscrição na Proa de um Destroço Antigo
> *"Aqui jaz o 'Sempre-Voltarei'. Voltou nove vezes. Na décima, a maré ficou vermelha."*

---

## APÊNDICE F — CATÁLOGO EXPANDIDO DE ILHAS NOMEADAS

Referência de conteúdo à mão, para dar textura ao mundo (complementa a Seção 11.3).

### F.1 Mar Inicial / Arquipélago Verde
- **Ilhota do Coco Torto:** tutorial suave; palmeira icônica dobrada; náufrago amigável (o pescador que te resgatou), primeiro cartaz.
- **Praia dos Cacos:** cheia de destroços simples; boa para sucata inicial; caranguejos.
- **Ilha das Mil Gaivotas:** penhascos com ninhos (ovos raros), farol antigo apagável/acendível (marco de navegação), vista da região.
- **Enseada da Fruta-Doce:** mangueiras e água farta; vila minúscula amigável; ervas de cura básicas.
- **Recife Coralino:** primeiro grande ponto de mergulho raso (pérolas, coral, tubarão-jovem).

### F.2 Costas Medievais / Rota da Marinha
- **Porto Maré-Mansa:** o primeiro grande hub; docas, taverna "A Âncora Rachada", ferreiro, Alaric o cartógrafo.
- **Forte Sal-e-Ferro:** QG regional da Marinha; entrega de recompensas, inspeção, Capitã Vale.
- **Vila Rede-Cheia:** economia pesqueira (peixe barato); festival de pesca sazonal.
- **Aldeia Pedra-Torta:** vila de pedra num penhasco; estaleiro que faz cascos reforçados; mercado de esquemas.

### F.3 Mar dos Corsários / Ilhas Selvagens
- **Enseada da Âncora Partida:** covil pirata, base de Mira das Marés; mercado negro; hostil/negociável por reputação.
- **Ilha Facão:** ilha de floresta densa; madeira nobre, ursos, ervas raras; ruína menor; tribo isolada dos "Filhos do Facão".
- **Caldeira Negra:** ilha vulcânica; obsidiana, enxofre, forja natural; Brünn, a ferreira; calor extremo.
- **Baía dos Enforcados:** ilha pirata sombria; forca no cais; contrabando pesado; Jonas Sem-Bandeira aparece aqui.

### F.4 Mar Cinzento / Abismo Azul
- **Sussurros:** vila amaldiçoada/desaparecida na névoa; mistério central do horror inicial; o Açougueiro ronda.
- **Ilha Quebra-Gelo:** fria, focas, lobos, madeira de coníferas; abrigo no inverno; naufrágios encalhados.
- **O Altar Afogado:** ilha com ruínas talassinas + entrada para a cidade submersa; presença do Culto; lore central.
- **Ponto Cego:** ilhota-farol sobre o Abismo Azul; base de mergulho profundo; onde Kael, o Arpoador, monta guarda.

### F.5 Fenda Negra / Mar de Sangue
- **A Boca:** fenda geográfica na superfície que "respira"; entrada para a Fenda Negra; sons colossais.
- **Recife dos Ossos:** ilhota de coral e ossos no limiar rubro; Nerin, a sobrevivente, é encontrada por perto.
- **Coração Rubro:** a "ilha" orgânica pulsante no fundo do Mar de Sangue; guarida da entidade final; recursos abissais únicos.
- **As Velas Petrificadas:** cemitério de frotas inteiras cristalizadas em vermelho; labirinto de destroços antigos; espólio lendário e perigo máximo.

---

## APÊNDICE G — FAQ DE DESIGN (perguntas de pitch e produção)

Antecipa dúvidas de investidores, publishers e da própria equipe, alinhando a visão.

**P: O que torna este jogo diferente dos outros de sobrevivência oceânica?**
R: Três coisas que ninguém combina: (1) um barco que é veleiro de verdade com física de vento/ondas E base modular construível; (2) uma progressão de horror vertical que culmina numa zona lendária temática (o Mar de Sangue vermelho); (3) um mundo político-pirata vivo com facções, cartazes e Marinha reativa. É Raft + Subnautica + a fantasia de um mundo pirata, forjados numa identidade própria e sombria.

**P: O horror não afasta o público casual da sobrevivência?**
R: Não, porque o horror é **gradual e opcional em ritmo**. As primeiras horas são belas, calmas e acolhedoras. O jogador só encontra o terror quando escolhe ir mais fundo, e sempre com aviso. Há também um "modo história" que suaviza a sobrevivência para focar na aventura.

**P: Como evitar que a sobrevivência vire uma planilha chata?**
R: Pilar 1 e Apêndice D: pressão constante, punição justa, preparo sempre possível. Medidores telegrafados, soluções craftáveis para todo perigo, e um buff de recompensa (Condição de Capitão) por jogar bem. A sobrevivência serve à tensão, nunca ao tédio.

**P: Qual é o gancho de venda de 10 segundos (o trailer)?**
R: Um barquinho frágil ao pôr do sol → o jogador constrói, luta, mergulha, cresce → e no clímax, aponta um navio de guerra blindado para um horizonte que sangra vermelho, enquanto um canto de sereia sobe na trilha. "Construa o navio dos seus sonhos para navegar até o pesadelo que quer te engolir."

**P: Single-player ou multiplayer?**
R: Single-player robusto primeiro (o jogo é completo e ótimo sozinho, com tripulação de IA). Co-op de tripulação vem como grande atualização pós-lançamento (Seção 60), construído sobre uma base "multiplayer-aware".

**P: Qual o maior risco do projeto?**
R: Escopo (Seção 57.7), não tecnologia. A mitigação é institucional: vertical slice → MVP → cortar sem dó o que não serve os pilares. Um jogo menor e polido vence um jogo gigante e quebrado.

**P: Por que o jogador vai voltar depois de terminar?**
R: Múltiplos finais (10) que refletem escolhas, New Game+, rejogar por outra facção/reputação, caçar todos os chefes/bestiário, co-op com amigos, e DLCs que expandem o mundo. E porque o Mar de Sangue é o tipo de lugar que o jogador quer revisitar melhor preparado.

**P: Qual é o coração emocional, em uma frase?**
R: O amor por um barco frágil que você transformou em lar, e a coragem de apontá-lo para o abismo mesmo sabendo o que há lá.

---

## FECHAMENTO

*Maré Rubra: Sobreviventes do Abismo* é, em sua essência, sobre a relação entre a fragilidade humana e a imensidão viva do oceano. Começa com um remo velho e uma faca enferrujada; termina com um capitão diante de uma entidade antiga, cercado por uma tripulação que ama, sobre um navio que construiu prego a prego. Entre esses dois pontos está tudo o que este documento descreve: a sede e a chuva, o vento e a vela, o comércio e a pilhagem, a lei e o crime, a luz da lanterna e o breu do abismo, a beleza de um mar espelhado e o horror de um mar vermelho.

Se cada capítulo deste GDD serviu a um dos dez pilares, e se cada sistema respondeu à pergunta *"isto faz o jogador se sentir frágil, livre e ousado?"*, então o documento cumpriu seu papel. O resto é construir — vertical slice primeiro, cortar sem dó, playtest sem trégua, e nunca esquecer que, no fim, o jogador precisa sentir o balanço do barco sob os pés, o medo de mergulhar fundo, e a tentação irresistível daquele ponto vermelho no mapa rasgado, onde alguém, um dia, escreveu apenas: **"Não."**

## APÊNDICE H — MATRIZ DE INTERAÇÃO DE SISTEMAS

O que faz *Maré Rubra* sentir-se vivo é que os sistemas **conversam entre si**. Esta matriz documenta as interações-chave, para que a equipe preserve essa teia durante a implementação (e não construa sistemas em silos).

### H.1 Clima × Tudo
- **Clima × Sobrevivência:** chuva enche água e baixa temperatura; sol acelera sede; frio pede fogo/roupa.
- **Clima × Barco:** vento move a vela; tempestade danifica casco/velas/derruba itens; raio incendeia o mastro.
- **Clima × Combate:** tempestade piora mira de canhão/pólvora; neblina esconde emboscadas; convés molhado causa escorregões.
- **Clima × Criaturas:** tempestade agita predadores; o monstro-de-tempestade só emerge sob raios.
- **Clima × Pirataria:** o Oportunista de Tempestade ataca a vítima sobrecarregada.
- **Clima × Mergulho:** mar agitado torna a entrada/saída perigosa.

### H.2 Luz × Horror
- Lanterna revela o fundo, mas **atrai** o predador-da-luz e assusta menos criaturas tímidas.
- Apagar a luz esconde do predador, mas cega o jogador e **dispara a Tensão**.
- A lanterna anti-sereia quebra o canto mas gasta recurso.
- Vilas iluminadas à noite = alívio de Tensão; abismo escuro = Tensão máxima.

### H.3 Som × Percepção
- Motor/canhão/tiro/batida atraem criaturas e patrulhas.
- Silêncio (vela recolhida, remo, âncora) esconde — mas o silêncio no abismo é aterrorizante.
- O imitador-de-som usa vozes conhecidas; o canto de sereia mascara perigo real.

### H.4 Reputação × Mundo
- Fama define preços, missões disponíveis, quem ataca/ajuda, se a vila abre o portão ou toca o alarme.
- Crime gera Heat → cartaz do jogador → caçadores de recompensa → hostilidade da Marinha.
- Aliança com uma facção fecha portas em outra (não dá para agradar todos).

### H.5 Tripulação × Sobrevivência × Horror
- Tripulantes têm fome/sede/moral/medo; cuidar deles é sobrevivência social.
- Moral alta melhora combate/reparo; moral baixa → pânico → motim.
- No Mar de Sangue, a moral é o "casco de verdade" (Nerin): tripulação fraca desmorona sob o canto.

### H.6 Barco × Peso × Física
- Carga comercial pesa → mais lento/instável, mas mais lucro; risco de pilhagem.
- Módulos altos/pesados sobem o centro de gravidade → risco de adernar em ondas.
- Dano localizado cria decisões táticas (reparar rombo vs. recarregar canhão).

### H.7 Estações × Economia × Ecologia
- Inverno: comida cara/escassa, mar cruel, predadores famintos, baleias no frio.
- Verão: comida estraga rápido, piratas ativos, mergulho ótimo.
- Preços e fauna mudam com a estação, criando janelas de oportunidade/risco.

### H.8 O Princípio Emergente
Nenhum sistema é uma ilha. O melhor momento de *Maré Rubra* é aquele que **nenhum designer roteirizou**: uma tempestade que atrai piratas enquanto um leviatã passa por baixo e a tripulação começa a entrar em pânico e o rombo no casco pede reparo e a lanterna anti-sereia está sem óleo. Projetar para a emergência é projetar as interações, não só os sistemas.

---

## APÊNDICE I — CHECKLIST DE PRODUÇÃO DE CONTEÚDO

Guia prático de "quanto conteúdo" para dimensionar a equipe e o cronograma (metas de referência para a versão final, ajustáveis).

### I.1 Metas de Volume (referência)
- **Regiões:** 10 (com transições sangrando entre si).
- **Ilhas-âncora à mão:** ~25–35 (nomeadas, com lore/POI/às vezes chefe).
- **Templates de ilha semiprocedural:** ~8–12 biomas × variações.
- **Vilas à mão:** ~10–15 (por facção/região).
- **Criaturas (bestiário):** ~50–70 espécies (do peixinho ao colosso).
- **Chefes:** ~15 (marítimos, piratas, abissais) + 1 final multifásico.
- **NPCs nomeados com arco:** ~12–15.
- **Missões principais:** 15 (5 atos × 3).
- **Moldes de missão secundária:** ~18 tipos + ~30–50 missões-âncora à mão.
- **Itens:** ~200–300 (recursos, ferramentas, armas, trajes, consumíveis, valor).
- **Receitas:** ~150–250.
- **Módulos de barco:** ~40–60.
- **Documentos de lore (extratos):** ~60–100 espalhados pelo mundo.
- **Canções de taverna/shanties:** ~8–12.

### I.2 Pipeline por Tipo de Conteúdo
- **Criatura:** conceito → ficha de bestiário (dados) → modelo/anim → IA (comportamento/percepção/ataque) → drops/lore → playtest de Tensão.
- **Ilha à mão:** design (lore/POI/recursos) → blockout → arte → povoamento (fauna/NPC/loot) → paisagem sonora → microclima → playtest.
- **Missão:** premissa → objetivos → gatilhos/estados → recompensa/reputação → diálogo → teste de mundo aberto (fazer fora de ordem não deve quebrar).
- **Item/Receita:** dado (tabela) → malha/ícone → integração em craft/economia/loot → balanceamento.

### I.3 Prioridade de Produção (o que fazer primeiro)
1. Núcleo sensorial (Fase 0): barco+oceano+clima.
2. Loop de sobrevivência/craft/coleta.
3. Uma região completa e polida (Mar Inicial) como "padrão-ouro" de qualidade.
4. Replicar o padrão para as demais regiões, com a curva de horror crescente.
5. Endgame (Mar de Sangue) por último — é o clímax e exige todos os outros sistemas prontos.

### I.4 Definição de Qualidade por Peça
Toda peça de conteúdo deve passar no teste: **serve a um pilar? tem identidade (nome/lore/sensação própria)? interage com outros sistemas? é telegrafada e justa? o jogador vai lembrar dela?** Se não, corta ou melhora. Quantidade nunca supera identidade — o Pilar 3 (identidade própria) vale para cada peça, não só para as ilhas.

### I.5 Riscos de Conteúdo
- **Enchimento genérico:** o maior inimigo do tom. Toda ilha/criatura/missão precisa de um "gancho" único.
- **Inconsistência de tom:** a curva sedução→horror precisa de curadoria central (um "guardião do tom").
- **Balanceamento de mundo aberto:** conteúdo feito fora de ordem — testar rotas de progressão não-lineares desde o Alpha.

---

## APÊNDICE J — RESUMO EXECUTIVO (uma página)

**Título:** *Maré Rubra: Sobreviventes do Abismo.*
**Gênero:** Sobrevivência 3D oceânica + exploração submarina + pirataria medieval-fantástica + horror de profundidade.
**Perspectiva:** Híbrida (1ª pessoa em convés/mergulho/combate; 3ª pessoa em navegação).
**Inspiração de sensação (não cópia):** a construção-de-lar sobre a água, a descida aterrorizante ao abismo, e o mundo pirata de mares crescentes — fundidos numa identidade própria e sombria.
**Fantasia:** frágil, livre, ousado — o amor por um barco construído prego a prego e a coragem de apontá-lo para o abismo.
**Núcleo:** navegar (vento/ondas/vela) + sobreviver (fome/sede/frio/oxigênio/medo) + construir (barco modular + craft profundo) + explorar (10 regiões, superfície e fundo) + o mundo político (facções/cartazes/Marinha/reputação).
**Progressão:** da jangada frágil à fortaleza "Rubra-Vigília"; do fôlego nu no recife raso à armadura abissal na Fenda Negra; do náufrago anônimo à "Lenda do Mar de Sangue".
**Endgame:** o Mar de Sangue — uma região lendária vermelha, com sereias monstruosas, leviatãs e uma entidade antiga; 10 finais que refletem as escolhas do jogador.
**Diferenciais:** veleiro real + base modular; horror vertical temático; mundo pirata reativo; emergência entre sistemas; um oceano que é personagem e antagonista.
**Pilares:** sobrevivência justa; o barco como personagem; ilhas com identidade; pirataria; clima determinante; exploração vertical; horror gradual; facções vivas; craft profundo; o Mar de Sangue como ápice.
**Engine sugerida:** Unreal Engine 5 (oceano/iluminação/áudio de ponta); Unity 6 como alternativa para times menores.
**Maior risco:** escopo — mitigado por vertical slice → MVP → cortes disciplinados.
**Gancho de venda:** *"Construa o navio dos seus sonhos para navegar até o pesadelo que quer te engolir."*

---

## APÊNDICE K — FICHAS DE TRIPULAÇÃO (exemplos-modelo)

Modelos preenchidos do sistema de tripulação (Seção 32.6), para guiar a escrita e a implementação. Cada tripulante tem: papel, atributos, história, gatilho de lealdade, reação ao Mar de Sangue e diálogo de assinatura.

### K.1 **Doran, o Cozinheiro Manco**
- **Papel:** Cozinheiro (comida/moral). Bônus: pratos rendem mais saciedade e um leve +moral à tripulação.
- **Atributos:** habilidade alta (cozinha), combate baixo, lealdade média (cresce se bem tratado), medo médio.
- **História:** ex-cozinheiro da Marinha que perdeu a perna e a fé numa batalha encoberta; sabe demais sobre a conspiração da Fronteira Vermelha.
- **Gatilho de lealdade:** trazê-lo ingredientes raros; ouvir sua história sem julgá-lo.
- **Reação ao Mar de Sangue:** relativamente firme (já viu o horror antes), mas cozinha em silêncio, o que assusta os outros.
- **Diálogo:** *"Coma, capitão. Um homem faminto ouve a sereia mais alto. Barriga cheia, cabeça no lugar."*

### K.2 **Sable, a Ex-Pirata**
- **Papel:** Ex-Pirata (combate/mercado negro). Bônus: melhores preços no mercado negro, forte em abordagem.
- **Atributos:** combate alto, habilidade média, lealdade **baixa e volátil** (testa o capitão), medo baixo.
- **História:** desertou do bando de Mira das Marés; procurada pela Irmandade e pela Coroa; leal só a quem respeita força e palavra.
- **Gatilho de lealdade:** manter promessas; não entregá-la à Marinha; deixá-la escolher lutar.
- **Reação ao Mar de Sangue:** bravata na entrada, quebra perigosamente perto da entidade (pode ser a primeira a amotinar se a moral despencar).
- **Diálogo:** *"Já traí capitães melhores que você por menos. Me dê um motivo pra não fazer de novo — e talvez eu fique."*

### K.3 **Irmã Wren, a Sacerdotisa do Mar**
- **Papel:** Sacerdote do Mar (moral/anti-medo). Bônus: reduz a Tensão da tripulação; rituais que dão pequenos buffs de coragem.
- **Atributos:** habilidade (fé/cura) alta, combate baixo, lealdade alta, medo baixo (fé como armadura).
- **História:** devota do Mar Provedor que teme a Mãe Vermelha; acredita que o jogador pode selar a fenda; sua fé é testada no vermelho.
- **Gatilho de lealdade:** salvar vilas; destruir altares do Culto; não pactuar com o abismo.
- **Reação ao Mar de Sangue:** a âncora moral da tripulação — reza, canta contra o canto, segura a moral. Se ela cair, todos caem.
- **Diálogo:** *"O mar deu e o mar toma. Mas hoje, capitão, o mar não vai tomar você. Não enquanto eu cantar."*

### K.4 Diretrizes de Sistema de Tripulação
- **Recrutamento:** tavernas, resgates, missões; cada um com custo (ouro/favor) e condições.
- **Manutenção:** comida, água, moral, salários; negligência → deserção/motim.
- **Postos em combate:** IA ocupa canhões/reparo/velas/mergulho; o jogador dá ordens rápidas.
- **Vínculo emergente:** os melhores momentos são a tripulação comentando o mundo, reagindo a vitórias/perdas, e a tensão de mantê-los vivos e sãos no vermelho.
- **Permadeath opcional (modo difícil):** tripulantes podem morrer de vez, dando peso real a cada decisão.

---

*Fim do Documento Mestre de Design — v1.0. Total: 60 seções + 11 apêndices. O oceano espera.*

