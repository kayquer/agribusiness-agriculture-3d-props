# Agribusiness & Agriculture 3D Props: 82 modelos low poly do agronegócio brasileiro (glTF/GLB, CC0)

🇬🇧 [English](README.md) · 🇧🇷 **Português** · 🇪🇸 [Español](README.es.md)

![Maquete de fazenda brasileira low poly: canavial com a colhedora, soja com a colhedora descarregando, cafezal, armazém, curral, açude e as camadas do solo nos lados](docs/cover.jpg)

**Agribusiness & Agriculture 3D Props** é um pacote gratuito de 82 modelos 3D low poly do agronegócio brasileiro, em escala real, prontos para jogos, simulações, visualização e material didático. Cobre cana-de-açúcar (5), grãos (13), algodão (2), pecuária (13), leite, aves e peixes (3), sítio (7), café (6), frutas e cacau (2), florestas (5), mudas e estufa (2), máquinas (7), irrigação e energia (4), aviação agrícola (2) e sede e beira de estrada (9), além de duas maquetes montadas com os próprios modelos (uma fazenda e uma frente de colheita de soja). Desenhos genéricos, sem marca de fabricante, texto ou logo; placas em branco.

⬇️ **[Baixe o zip na página do pacote](https://kkyqr.itch.io/agribusiness-agriculture-3d-props)** (grátis, doação opcional)

![Mosaico com os 82 modelos do pacote](docs/all-models.jpg)

## Resumo

| | |
|---|---|
| Modelos | 82: cana-de-açúcar (5) · grãos (13) · algodão (2) · pecuária (13) · leite, aves e peixes (3) · sítio (7) · café (6) · frutas e cacau (2) · florestas (5) · mudas e estufa (2) · máquinas (7) · irrigação e energia (4) · aviação agrícola (2) · sede e beira de estrada (9) · maquete (2) |
| Formato | glTF 2.0 binário (`.glb`), um modelo por arquivo, texturas embutidas (também em PNG em `textures/`) |
| Triângulos | 104 a 73.560 por modelo |
| Tamanho | 17,6 a 9.611,2 KB por arquivo |
| Materiais | cor por vértice com sombreado assado e texturas cinza de 64 × 64 px (chapa, metal, madeira, lona, pneu, pedra, palha) |
| Escala e eixos | metros, Y para cima, frente em +Z, origem no chão no centro do modelo |
| Catálogo | [`catalog.json`](catalog.json): nome, seção, descrição, arquivo, triângulos e medidas de cada modelo, em inglês e português |
| Autor | Kayque Rotondo |
| Licença | domínio público, [CC0 1.0](LICENSE) |

## Como usar

- As cores estão na cor por vértice: ligue a cor por vértice no material se o seu programa não ligar sozinho.
- As construções têm uma fundação que desce até 1,9 m abaixo do chão, para assentar em terreno irregular; o chão fica em y = 0.
- Os talhões de lavoura (soja, milho, café, laranja, eucalipto) são blocos de uns 20 × 20 m que se repetem lado a lado para formar a plantação.
- O pivô central é um lance só; no campo, repita o lance e a torre móvel ao longo de +X.
- As maquetes apoiam a base em y = 0 (como numa mesa); a superfície fica 12 m acima na fazenda e 6 m acima na colheita de soja.

## Cana-de-açúcar

![Cana-de-açúcar](docs/sugarcane-and-ethanol.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/sugarcane_mill.png" width="120" alt="Usina de cana"> | **Usina de cana**<br>[`sugarcane_mill.glb`](models/sugarcane_mill.glb) | Usina de açúcar e etanol: moenda em galpão comprido, caldeira com duas chaminés de tijolo, destilaria com tanques e colunas, pilha de bagaço com a esteira e um reboque de cana na mesa alimentadora | 5.428 | 59,1 × 44,6 × 38,1 m | 717,7 KB |
| <img src="previews/sugarcane_road_train.png" width="120" alt="Caminhão canavieiro (treminhão)"> | **Caminhão canavieiro (treminhão)**<br>[`sugarcane_road_train.glb`](models/sugarcane_road_train.glb) | Cavalo mecânico com dois reboques de gaiola carregados de cana picada, montado inteiro (26 m) | 8.364 | 3,0 × 4,1 × 25,9 m | 1.093,8 KB |
| <img src="previews/sugarcane_harvester.png" width="120" alt="Colhedora de cana"> | **Colhedora de cana**<br>[`sugarcane_harvester.glb`](models/sugarcane_harvester.glb) | Colhedora de esteiras com divisores de linha em espiral, cortador de pontas, cabine na frente, extrator de palha e o elevador de descarga para o lado direito | 1.046 | 4,8 × 5,5 × 11,0 m | 144,6 KB |
| <img src="previews/sugarcane_haul_out_wagon.png" width="120" alt="Transbordo de cana"> | **Transbordo de cana**<br>[`sugarcane_haul_out_wagon.glb`](models/sugarcane_haul_out_wagon.glb) | Trator puxando o carrinho alto de caçamba basculante cheio de cana, que acompanha a colhedora | 3.046 | 3,2 × 3,4 × 9,9 m | 408,3 KB |
| <img src="previews/vinasse_tanker_truck.png" width="120" alt="Caminhão-tanque de vinhaça"> | **Caminhão-tanque de vinhaça**<br>[`vinasse_tanker_truck.glb`](models/vinasse_tanker_truck.glb) | Cavalo mecânico e tanque de aço para fertirrigação com vinhaça, com passarela, escada, três bocas de visita e mangueira ligada à válvula traseira | 6.892 | 3,1 × 4,4 × 15,2 m | 900,6 KB |

## Grãos

![Grãos](docs/grain-and-soybean.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/combine_harvester.png" width="120" alt="Colhedora de grãos"> | **Colhedora de grãos**<br>[`combine_harvester.glb`](models/combine_harvester.glb) | Colhedora com plataforma de 9,2 m e molinete na frente, tanque de grãos em cima e o tubo descarregador dobrado no lado | 1.604 | 9,3 × 5,0 × 9,5 m | 216,5 KB |
| <img src="previews/combine_harvester_unloading.png" width="120" alt="Colhedora de grãos descarregando"> | **Colhedora de grãos descarregando**<br>[`combine_harvester_unloading.glb`](models/combine_harvester_unloading.glb) | A mesma colhedora com o tubo descarregador aberto para a esquerda | 1.604 | 10,3 × 5,0 × 9,5 m | 216,6 KB |
| <img src="previews/tractor_with_grain_cart.png" width="120" alt="Trator com carreta graneleira"> | **Trator com carreta graneleira**<br>[`tractor_with_grain_cart.glb`](models/tractor_with_grain_cart.glb) | Trator puxando a carreta graneleira de transbordo, com a rosca de descarga e a lona | 2.406 | 3,7 × 4,0 × 10,5 m | 325,8 KB |
| <img src="previews/grain_warehouse.png" width="120" alt="Armazém graneleiro"> | **Armazém graneleiro**<br>[`grain_warehouse.glb`](models/grain_warehouse.glb) | Armazém de chapa galvanizada de 20 × 12 m com telhado de duas águas, portões de correr, ventiladores no alto, moega coberta na frente e a correia subindo pelo lado | 1.792 | 21,4 × 12,0 × 14,9 m | 242,0 KB |
| <img src="previews/grain_dryer.png" width="120" alt="Secador de grãos"> | **Secador de grãos**<br>[`grain_dryer.glb`](models/grain_dryer.glb) | Coluna do secador com faixas e coifa, elevador de canecas com as bicas, silo-pulmão ao lado e a fornalha de lenha com a chaminé | 740 | 10,5 × 18,4 × 6,7 m | 106,7 KB |
| <img src="previews/silo_bag.png" width="120" alt="Silo-bolsa"> | **Silo-bolsa**<br>[`silo_bag.glb`](models/silo_bag.glb) | Bolsa de plástico branco comprida, deitada no chão, com as marcas da dobra e a terra encostada | 780 | 26,3 × 2,7 × 3,0 m | 105,4 KB |
| <img src="previews/grain_train.png" width="120" alt="Trem graneleiro"> | **Trem graneleiro**<br>[`grain_train.glb`](models/grain_train.glb) | Locomotiva diesel de capô comprido e três vagões hopper com a carga de grão, sobre bitola de 1,6 m (59 m) | 1.852 | 3,1 × 4,5 × 59,3 m | 247,3 KB |
| <img src="previews/grain_silo_battery.png" width="120" alt="Bateria de silos metálicos"> | **Bateria de silos metálicos**<br>[`grain_silo_battery.glb`](models/grain_silo_battery.glb) | Quatro silos de chapa ondulada (9,2 m de diâmetro, 14 m até o pico) com montantes, teto cônico e aerador; elevador de canecas na torre treliçada de 29 m, bicas descendo para cada silo, passarela no alto, escadas com gaiola, correia de descarga e moega coberta (44 × 21 m) | 5.850 | 43,4 × 33,5 × 20,6 m | 761,8 KB |
| <img src="previews/grain_road_train.png" width="120" alt="Bitrem graneleiro"> | **Bitrem graneleiro**<br>[`grain_road_train.glb`](models/grain_road_train.glb) | Cavalo mecânico 6x4 de cabine genérica com dois semirreboques graneleiros de laterais altas e fueiros, lona azul amarrada por cima, 9 eixos e 26 m de comprimento | 7.980 | 3,2 × 4,0 × 26,1 m | 1.046,1 KB |
| <img src="previews/truck_tipper_grain_intake.png" width="120" alt="Tombador de caminhão na moega"> | **Tombador de caminhão na moega**<br>[`truck_tipper_grain_intake.glb`](models/truck_tipper_grain_intake.glb) | Plataforma basculante de 12,8 m erguida por dois pistões telescópicos, com um caminhão graneleiro inclinado despejando soja pela tampa traseira na grelha da moega; base de concreto com rampa, unidade hidráulica, guarita do operador, correia de saída e cobertura metálica de 10,6 m | 4.544 | 16,8 × 12,0 × 25,0 m | 603,5 KB |
| <img src="previews/soybean_field_plot.png" width="120" alt="Talhão de soja"> | **Talhão de soja**<br>[`soybean_field_plot.glb`](models/soybean_field_plot.glb) | Pedaço de lavoura de 20 × 20 m em terra roxa com palhada de plantio direto, 40 linhas de soja a 0,5 m com 0,6 m de altura e o carreador batido com marcas de pneu e capim na beira | 5.842 | 23,3 × 0,9 × 23,2 m | 758,0 KB |
| <img src="previews/corn_field_plot.png" width="120" alt="Talhão de milho"> | **Talhão de milho**<br>[`corn_field_plot.glb`](models/corn_field_plot.glb) | Pedaço de lavoura de 16 × 16 m com 18 linhas de milho a 0,9 m e 2,4 m de altura, pendões por cima, pés inteiros com espiga e folhas na beira, palhada e o carreador | 5.960 | 19,6 × 3,1 × 19,2 m | 773,2 KB |
| <img src="previews/truck_scale_with_booth.png" width="120" alt="Balança rodoviária com guarita"> | **Balança rodoviária com guarita**<br>[`truck_scale_with_booth.glb`](models/truck_scale_with_booth.glb) | Carreta graneleira em pesagem na plataforma de concreto de 18 m, com duas rampas, guarita do balanceiro, visor e semáforo | 6.964 | 9,7 × 4,6 × 28,0 m | 917,9 KB |

## Algodão

![Algodão](docs/cotton.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/cotton_picker_round_module.png" width="120" alt="Colhedora de algodão de módulo redondo"> | **Colhedora de algodão de módulo redondo**<br>[`cotton_picker_round_module.glb`](models/cotton_picker_round_module.glb) | Colhedora de algodão genérica com seis unidades de colheita na frente, dutos de ar até o cesto acumulador, cabine, rodas duplas de 1,9 m, câmara do módulo redondo atrás e um módulo embrulhado no berço de descarga (12 m) | 4.422 | 6,0 × 5,3 × 12,4 m | 585,7 KB |
| <img src="previews/cotton_round_modules.png" width="120" alt="Módulos de algodão"> | **Módulos de algodão**<br>[`cotton_round_modules.glb`](models/cotton_round_modules.glb) | Cinco módulos redondos de algodão (2,3 m) embrulhados em plástico liso, quatro em fila e um largado de lado, e o fardão de 11 m de algodão prensado com a lona amarrada por cordas e sacos de areia | 3.516 | 12,0 × 2,8 × 9,6 m | 458,2 KB |

## Pecuária

![Pecuária](docs/beef-cattle.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/cattle_corral.png" width="120" alt="Curral"> | **Curral**<br>[`cattle_corral.glb`](models/cattle_corral.glb) | Curral de tábuas de 16 × 12 m com divisão, porteira aberta, brete com tronco coberto, embarcadouro, cocho de sal e bebedouro | 1.880 | 20,9 × 3,6 × 14,8 m | 253,7 KB |
| <img src="previews/cattle_truck.png" width="120" alt="Caminhão boiadeiro"> | **Caminhão boiadeiro**<br>[`cattle_truck.glb`](models/cattle_truck.glb) | Caminhão de carroceria de grades de tábuas com as portas de trás | 4.056 | 3,0 × 4,1 × 13,8 m | 537,8 KB |
| <img src="previews/salt_trough.png" width="120" alt="Cocho de sal"> | **Cocho de sal**<br>[`salt_trough.glb`](models/salt_trough.glb) | Cocho de madeira coberto para o sal do gado | 116 | 3,4 × 2,0 × 1,6 m | 21,0 KB |
| <img src="previews/farm_gate.png" width="120" alt="Porteira de fazenda"> | **Porteira de fazenda**<br>[`farm_gate.glb`](models/farm_gate.glb) | Porteira de cinco tábuas com o Z, aberta para fora, mourões e o começo das cercas de arame | 236 | 5,6 × 2,2 × 4,1 m | 34,8 KB |
| <img src="previews/cattle_scale.png" width="120" alt="Balança de gado"> | **Balança de gado**<br>[`cattle_scale.glb`](models/cattle_scale.glb) | Gaiola de tubos sobre a plataforma, porteiras de guilhotina nas duas pontas, cobertura de chapa, casinha do balanceiro com o mostrador e o começo dos corredores | 1.132 | 5,2 × 3,8 × 8,6 m | 156,4 KB |
| <img src="previews/bunker_silo.png" width="120" alt="Silo trincheira"> | **Silo trincheira**<br>[`bunker_silo.glb`](models/bunker_silo.glb) | Paredes de concreto inclinadas com contrafortes, a silagem coberta de lona branca com pneus velhos por cima e a frente cortada | 1.856 | 8,6 × 3,1 × 19,0 m | 245,9 KB |
| <img src="previews/hay_bales.png" width="120" alt="Fardos de feno"> | **Fardos de feno**<br>[`hay_bales.glb`](models/hay_bales.glb) | Pirâmide de rolos de feno, fardinhos quadrados empilhados com os barbantes e dois rolos de silagem embrulhados | 3.312 | 8,0 × 4,1 × 4,5 m | 439,4 KB |
| <img src="previews/cattle_grid.png" width="120" alt="Mata-burro"> | **Mata-burro**<br>[`cattle_grid.glb`](models/cattle_grid.glb) | Fosso com trilhos atravessados, vigas de concreto e as alas brancas | 420 | 5,4 × 1,5 × 3,0 m | 57,7 KB |
| <img src="previews/nelore_cattle_herd.png" width="120" alt="Rebanho de gado nelore"> | **Rebanho de gado nelore**<br>[`nelore_cattle_herd.glb`](models/nelore_cattle_herd.glb) | Gado nelore, os zebuínos brancos com cupim, barbela e orelhas caídas: um touro de cupim alto e frente cinza, três vacas (uma pastando) e um bezerro creme, com tufos de capim (~7 × 6 m) | 2.014 | 6,6 × 1,8 × 6,3 m | 261,2 KB |
| <img src="previews/cattle_feedlot.png" width="120" alt="Confinamento de gado"> | **Confinamento de gado**<br>[`cattle_feedlot.glb`](models/cattle_feedlot.glb) | Confinamento de 26 × 16 m: duas baias de chão de terra com cerca de tubos, cocho de concreto comprido coberto com o canzil e o trato, pavimento de concreto, corredor de trato, bebedouro na divisa, sombrite em cada baia e nove bois nelore | 5.862 | 26,0 × 3,7 × 16,2 m | 764,5 KB |
| <img src="previews/horses_at_hitching_rail.png" width="120" alt="Cavalos no palanque"> | **Cavalos no palanque**<br>[`horses_at_hitching_rail.glb`](models/horses_at_hitching_rail.glb) | Dois cavalos amarrados pelo cabresto no palanque de madeira: um baio de crina e canelas pretas com arreio simples de couro e um tordilho em pelo, mais o cocho de tábuas com milho (~6 × 5 m) | 1.326 | 6,2 × 2,0 × 4,8 m | 178,8 KB |
| <img src="previews/windmill_water_pump.png" width="120" alt="Cata-vento de bombeamento"> | **Cata-vento de bombeamento**<br>[`windmill_water_pump.glb`](models/windmill_water_pump.glb) | Cata-vento de 11 m: torre treliçada galvanizada com escada, roda de 18 pás de 3,2 m, leme, haste e bomba na base, reservatório redondo de concreto com a água e o bebedouro do gado com uma vaca nelore bebendo | 2.160 | 12,6 × 10,8 × 6,7 m | 290,0 KB |
| <img src="previews/tractor_with_feed_mixer_wagon.png" width="120" alt="Trator com vagão misturador de ração"> | **Trator com vagão misturador de ração**<br>[`tractor_with_feed_mixer_wagon.glb`](models/tractor_with_feed_mixer_wagon.glb) | Trator puxando um vagão de caixa trapezoidal com rosca vertical cônica, bica lateral de descarga e painel da balança na lança | 3.338 | 3,5 × 3,0 × 9,0 m | 442,6 KB |

## Leite, aves e peixes

![Leite, aves e peixes](docs/dairy-poultry-and-fish.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/poultry_house_broiler_barn.png" width="120" alt="Aviário de frango de corte"> | **Aviário de frango de corte**<br>[`poultry_house_broiler_barn.glb`](models/poultry_house_broiler_barn.glb) | Galpão de frango de corte de 60 × 12 m: mureta, pilares, cortinas laterais amarelas lisas, telhado de duas águas de fibrocimento, sete exaustores numa ponta, placas evaporativas na outra, dois silos de ração com as roscas e a caixa d'água de fibra na torre | 5.188 | 61,2 × 6,0 × 17,4 m | 680,4 KB |
| <img src="previews/dairy_milking_parlor.png" width="120" alt="Sala de ordenha espinha de peixe"> | **Sala de ordenha espinha de peixe**<br>[`dairy_milking_parlor.glb`](models/dairy_milking_parlor.glb) | Ordenha espinha de peixe sob telhado aberto de 12 × 9 m: plataformas de concreto com rampas dos dois lados do fosso, grades e linha de leite de inox, sete vacas holandesas com as teteiras, sala de leite de alvenaria e o tanque resfriador de inox com a unidade de frio | 5.690 | 18,0 × 5,3 × 10,5 m | 741,7 KB |
| <img src="previews/fish_farm_pond.png" width="120" alt="Viveiro de piscicultura"> | **Viveiro de piscicultura**<br>[`fish_farm_pond.glb`](models/fish_farm_pond.glb) | Viveiro escavado de 18 × 11 m de lâmina d'água com diques de terra gramados (32 × 20 m no total), taboas nos cantos, dois aeradores de pás flutuantes com a espuma, trapiche de madeira, comedouro flutuante, postes de energia e o galpãozinho de ração com os sacos | 3.164 | 31,6 × 3,2 × 20,4 m | 419,5 KB |

## Sítio

![Sítio](docs/smallholding.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/chicken_coop.png" width="120" alt="Galinheiro"> | **Galinheiro**<br>[`chicken_coop.glb`](models/chicken_coop.glb) | Galinheiro de tábuas sobre pés, telhado de uma água, rampa de ripas, ninhos do lado, cercado de tela com o portãozinho, comedouro, bebedouro e sete galinhas | 1.650 | 4,0 × 3,0 × 7,1 m | 220,8 KB |
| <img src="previews/pigsty.png" width="120" alt="Chiqueiro"> | **Chiqueiro**<br>[`pigsty.glb`](models/pigsty.glb) | Três baias de muretas rebocadas, telhado de uma água no fundo, cochos de cimento, portinholas de tábuas e os porcos, com uma porca e três leitões | 3.174 | 8,9 × 2,6 × 5,7 m | 420,8 KB |
| <img src="previews/monjolo_water_pounder.png" width="120" alt="Monjolo"> | **Monjolo**<br>[`monjolo_water_pounder.glb`](models/monjolo_water_pounder.glb) | Haste comprida no eixo entre dois esteios, o cocho que enche com a água da bica, a mão de pilão no pilão e o ranchinho de palha | 480 | 2,5 × 3,5 × 10,2 m | 73,8 KB |
| <img src="previews/water_wheel_mill.png" width="120" alt="Roda d'água"> | **Roda d'água**<br>[`water_wheel_mill.glb`](models/water_wheel_mill.glb) | Roda de madeira de 5,6 m com as caçambas, a bica por cima em cavaletes, o canal de pedra e a casinha do moinho de fubá | 1.662 | 6,1 × 6,5 × 11,0 m | 226,8 KB |
| <img src="previews/cassava_flour_house.png" width="120" alt="Casa de farinha"> | **Casa de farinha**<br>[`cassava_flour_house.glb`](models/cassava_flour_house.glb) | Barracão aberto de palha com o forno de tijolo e o tacho, roda de ralar com o caititu, prensa de fuso, mandioca amontoada e sacos de farinha | 1.496 | 9,6 × 4,6 × 10,0 m | 210,2 KB |
| <img src="previews/ox_cart.png" width="120" alt="Carro de boi"> | **Carro de boi**<br>[`ox_cart.glb`](models/ox_cart.glb) | Rodas maciças com as cambotas, mesa de tábuas com os fueiros, carga de lenha, cabeçalho apoiado na forquilha e a canga deitada na ponta | 996 | 2,0 × 1,9 × 7,2 m | 134,8 KB |
| <img src="previews/apiary_beehives.png" width="120" alt="Apiário"> | **Apiário**<br>[`apiary_beehives.glb`](models/apiary_beehives.glb) | Apiário com seis colmeias padrão em fileira sobre cavaletes (ninho, melgueiras com as alças, tampa de chapa e tijolo), fumegador, melgueiras vazias empilhadas, cerca de arame com a porteirinha, moitas floridas e capim (~11 × 6 m) | 3.784 | 11,4 × 1,4 × 6,0 m | 495,9 KB |

## Café

![Café](docs/coffee.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/coffee_drying_yard.png" width="120" alt="Terreiro de café"> | **Terreiro de café**<br>[`coffee_drying_yard.glb`](models/coffee_drying_yard.glb) | Terreiro de cimento com o café secando em faixas e leiras, lona preta dobrada e rodo de madeira | 688 | 22,0 × 3,5 × 14,0 m | 99,4 KB |
| <img src="previews/empty_drying_yard.png" width="120" alt="Terreiro vazio"> | **Terreiro vazio**<br>[`empty_drying_yard.glb`](models/empty_drying_yard.glb) | O mesmo terreiro sem café (época das águas): o cimento, o rodo e a lona dobrada | 532 | 22,0 × 3,5 × 14,0 m | 76,6 KB |
| <img src="previews/coffee_dryer.png" width="120" alt="Secador de café"> | **Secador de café**<br>[`coffee_dryer.glb`](models/coffee_dryer.glb) | Secador rotativo de chapa no cavalete sob telheiro de duas águas, fornalha de tijolo com chaminé, moega de carga e sacos de café | 1.036 | 9,0 × 5,5 × 7,1 m | 145,0 KB |
| <img src="previews/coffee_storehouse.png" width="120" alt="Tulha"> | **Tulha**<br>[`coffee_storehouse.glb`](models/coffee_storehouse.glb) | Tulha de café com porão de pedra, andar de tábuas, escada de fora e sacos empilhados | 1.548 | 9,8 × 9,6 × 10,3 m | 212,3 KB |
| <img src="previews/coffee_harvester_straddle.png" width="120" alt="Colhedora de café automotriz"> | **Colhedora de café automotriz**<br>[`coffee_harvester_straddle.glb`](models/coffee_harvester_straddle.glb) | Colhedora de café que passa por cima da linha: pórtico em U invertido de 4 m de altura sobre quatro rodas, cabine no alto à esquerda, dois cilindros de varetas vibratórias dentro do túnel, escamas recolhedoras embaixo, ventilador de limpeza e o elevador com a bica de descarga saindo para a direita | 3.254 | 5,6 × 5,7 × 4,6 m | 431,7 KB |
| <img src="previews/coffee_plantation_rows.png" width="120" alt="Cafezal em linhas"> | **Cafezal em linhas**<br>[`coffee_plantation_rows.glb`](models/coffee_plantation_rows.glb) | Talhão de café de 20 × 20 m em terra roxa: seis linhas de cafeeiros de 2 a 2,5 m com as cerejas vermelhas e amarelas aparecendo, ruas de terra de 3,5 m, carreador na frente com os sulcos dos pneus e um pano de derriça estendido com café caído, peneira e saco | 5.660 | 20,0 × 2,4 × 20,3 m | 737,3 KB |

## Frutas e cacau

![Frutas e cacau](docs/fruit-and-cocoa.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/orange_orchard_harvest.png" width="120" alt="Pomar de laranja na colheita"> | **Pomar de laranja na colheita**<br>[`orange_orchard_harvest.glb`](models/orange_orchard_harvest.glb) | Pomar de 21 × 20 m com três linhas de laranjeiras de copa redonda verde-escura cheias de laranjas, rua de grama e terra debaixo das copas, três big bags de ráfia na rua (dois cheios e um pela metade), escada de colheita encostada numa árvore e a sacola do colhedor | 4.994 | 21,0 × 4,3 × 23,0 m | 650,8 KB |
| <img src="previews/cocoa_drying_barge.png" width="120" alt="Barcaça de cacau"> | **Barcaça de cacau**<br>[`cocoa_drying_barge.glb`](models/cocoa_drying_barge.glb) | Barcaça de secar cacau do sul da Bahia: depósito de alvenaria embaixo, plataforma de tábuas de 6 × 10 m a 2,4 m do chão com as amêndoas secando ao sol e as leiras do rodo, trilhos que continuam em cavaletes atrás e o telhado de zinco de correr, meio aberto; três cacaueiros com os frutos presos no tronco | 3.098 | 13,6 × 5,0 × 20,0 m | 411,0 KB |

## Florestas

![Florestas](docs/forestry.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/eucalyptus_seedling_plot.png" width="120" alt="Talhão de mudas"> | **Talhão de mudas**<br>[`eucalyptus_seedling_plot.glb`](models/eucalyptus_seedling_plot.glb) | Solo preparado com as linhas de mudas de eucalipto recém-plantadas em nível | 880 | 24,0 × 1,1 × 18,0 m | 118,4 KB |
| <img src="previews/eucalyptus_plantation.png" width="120" alt="Talhão de eucalipto"> | **Talhão de eucalipto**<br>[`eucalyptus_plantation.glb`](models/eucalyptus_plantation.glb) | Talhão de eucalipto plantado de 20 × 20 m: sete linhas de dez árvores (espaçamento 3 × 2 m) de 17 a 20 m, troncos retos e claros com a casca velha na base, copas altas e estreitas verde-acinzentadas, serrapilheira no chão | 5.752 | 20,7 × 20,0 × 20,6 m | 746,5 KB |
| <img src="previews/forestry_harvester.png" width="120" alt="Harvester florestal"> | **Harvester florestal**<br>[`forestry_harvester.glb`](models/forestry_harvester.glb) | Harvester de esteiras: plataforma giratória com motor e contrapeso, cabine com grade de proteção na frente e no lado, lança e braço com os cilindros hidráulicos e o cabeçote (rolos de tração, facas de desgalhar e sabre) segurando uma tora de eucalipto de 5 m | 1.972 | 6,7 × 5,3 × 10,1 m | 269,2 KB |
| <img src="previews/forwarder_with_logs.png" width="120" alt="Forwarder com toras"> | **Forwarder com toras**<br>[`forwarder_with_logs.glb`](models/forwarder_with_logs.glb) | Forwarder articulado de 8 rodas em boggies: motor e cabine na frente, chassi de trás com fueiros e a grade de proteção, carga de 27 toras de eucalipto de 5 m e a grua dobrada com a garra pousada na carga | 5.776 | 3,1 × 5,1 × 10,7 m | 759,6 KB |
| <img src="previews/charcoal_kilns.png" width="120" alt="Fornos de carvão rabo-quente"> | **Fornos de carvão rabo-quente**<br>[`charcoal_kilns.glb`](models/charcoal_kilns.glb) | Bateria de cinco fornos rabo-quente de tijolo (cúpulas de 3,2 m) sobre o terreiro de fuligem: bocas em arco abertas ou barreadas, furos de tiragem na base, fumaça leve de dois fornos queimando, pilha de lenha de eucalipto entre mourões e o monte de carvão com os sacos de ráfia | 4.726 | 18,6 × 3,6 × 8,6 m | 620,2 KB |

## Mudas e estufa

![Mudas e estufa](docs/seedlings-and-greenhouse.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/seedling_nursery.png" width="120" alt="Viveiro de mudas"> | **Viveiro de mudas**<br>[`seedling_nursery.glb`](models/seedling_nursery.glb) | Viveiro de sombrite com estrutura de madeira, canteiros suspensos de tubetes com mudas e caixa d'água de fibra na torre | 3.428 | 22,5 × 5,5 × 9,9 m | 449,6 KB |
| <img src="previews/greenhouse.png" width="120" alt="Estufa agrícola"> | **Estufa agrícola**<br>[`greenhouse.glb`](models/greenhouse.glb) | Estufa em arco de 8 × 18 m: tubos galvanizados, filme plástico no teto e nas pontas, cortinas laterais enroladas e três canteiros de hortaliças | 3.548 | 8,3 × 4,4 × 18,1 m | 464,2 KB |

## Máquinas

![Máquinas](docs/machinery.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/tractor_with_planter.png" width="120" alt="Trator com plantadeira"> | **Trator com plantadeira**<br>[`tractor_with_planter.glb`](models/tractor_with_planter.glb) | Trator de rodas puxando a plantadeira dobrada para o transporte (3,4 m) | 2.994 | 3,4 × 2,9 × 8,7 m | 398,1 KB |
| <img src="previews/tractor_with_open_planter.png" width="120" alt="Trator com plantadeira aberta"> | **Trator com plantadeira aberta**<br>[`tractor_with_open_planter.glb`](models/tractor_with_open_planter.glb) | O mesmo trator com a plantadeira aberta para o plantio: 9 linhas em 9 m, caixa de adubo e rodas de apoio | 3.730 | 9,0 × 2,9 × 8,7 m | 493,0 KB |
| <img src="previews/tractor_with_disc_harrow.png" width="120" alt="Trator com grade aradora"> | **Trator com grade aradora**<br>[`tractor_with_disc_harrow.glb`](models/tractor_with_disc_harrow.glb) | Trator de rodas puxando a grade aradora em V: duas gangas de dez discos cruzadas e as rodas de transporte | 3.332 | 3,8 × 2,9 × 8,5 m | 441,7 KB |
| <img src="previews/tractor_with_round_baler.png" width="120" alt="Trator com enfardadeira"> | **Trator com enfardadeira**<br>[`tractor_with_round_baler.glb`](models/tractor_with_round_baler.glb) | Trator puxando a enfardadeira de rolos (recolhedor na frente, câmara arredondada) e um rolo de feno recém-largado atrás | 2.704 | 2,9 × 2,9 × 10,7 m | 364,2 KB |
| <img src="previews/self_propelled_sprayer.png" width="120" alt="Pulverizador autopropelido"> | **Pulverizador autopropelido**<br>[`self_propelled_sprayer.glb`](models/self_propelled_sprayer.glb) | Pulverizador de rodas altas com cabine na frente, tanque branco e a barra dobrada nos lados | 1.640 | 3,3 × 4,0 × 6,1 m | 220,0 KB |
| <img src="previews/sprayer_with_open_boom.png" width="120" alt="Pulverizador com a barra aberta"> | **Pulverizador com a barra aberta**<br>[`sprayer_with_open_boom.glb`](models/sprayer_with_open_boom.glb) | O mesmo pulverizador com a barra treliçada aberta (30 m) | 1.764 | 30,0 × 4,0 × 6,0 m | 236,0 KB |
| <img src="previews/tractor_with_lime_spreader.png" width="120" alt="Trator com distribuidor de calcário"> | **Trator com distribuidor de calcário**<br>[`tractor_with_lime_spreader.glb`](models/tractor_with_lime_spreader.glb) | Trator com carreta de dois eixos para distribuição de calcário, tremonha em V, esteira de travessas e dois discos traseiros com palhetas | 4.246 | 3,1 × 3,0 × 11,8 m | 559,6 KB |

## Irrigação e energia

![Irrigação e energia](docs/irrigation-and-energy.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/center_pivot_irrigation.png" width="120" alt="Pivô central (um lance)"> | **Pivô central (um lance)**<br>[`center_pivot_irrigation.glb`](models/center_pivot_irrigation.glb) | Torre central, um lance de 50 m com a treliça e os aspersores pendurados, torre móvel de duas rodas e o balanço de 12 m (o braço corre em +X) | 692 | 63,5 × 4,6 × 4,8 m | 94,1 KB |
| <img src="previews/rural_solar_power_plant.png" width="120" alt="Usina solar rural"> | **Usina solar rural**<br>[`rural_solar_power_plant.glb`](models/rural_solar_power_plant.glb) | Usina solar em solo: três fileiras de 28 módulos inclinados sobre estacas e longarinas, inversores de string na ponta das fileiras, cabine de concreto, poste com transformador e a cerca de alambrado com arame farpado e portão duplo (25 × 20 m) | 5.176 | 25,6 × 9,0 × 21,3 m | 679,2 KB |
| <img src="previews/biogas_digester.png" width="120" alt="Biodigestor"> | **Biodigestor**<br>[`biogas_digester.glb`](models/biogas_digester.glb) | Biodigestor de lagoa coberta: talude gramado, lona preta ancorada na borda e o domo inflado de biogás (14 × 8 m), caixas de entrada e de saída, tubo de gás com filtro e soprador, queimador (flare) aceso e o abrigo de alvenaria com o motogerador | 2.802 | 28,7 × 6,6 × 15,3 m | 373,7 KB |
| <img src="previews/hose_reel_irrigator.png" width="120" alt="Carretel enrolador de irrigação"> | **Carretel enrolador de irrigação**<br>[`hose_reel_irrigator.glb`](models/hose_reel_irrigator.glb) | Carretel autopropelido de duas rodas com o tambor de 3,5 m de flanges raiadas e a mangueira de PE enrolada, guia da mangueira, turbina e redução, cabeçalho e a entrada do hidrante; a mangueira estendida no chão até o carrinho com o canhão aspersor | 3.532 | 5,4 × 4,2 × 16,3 m | 460,7 KB |

## Aviação agrícola

![Aviação agrícola](docs/agricultural-aviation.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/crop_duster_plane.png" width="120" alt="Avião agrícola"> | **Avião agrícola**<br>[`crop_duster_plane.glb`](models/crop_duster_plane.glb) | Avião de pulverização de asa baixa de 13 m, um assento, tanque na frente da cabine, barra de bicos no bordo de fuga, trem de pouso fixo e hélice de duas pás com as pontas amarelas | 772 | 13,3 × 3,6 × 9,5 m | 101,0 KB |
| <img src="previews/spraying_drone.png" width="120" alt="Drone de pulverização"> | **Drone de pulverização**<br>[`spraying_drone.glb`](models/spraying_drone.glb) | Drone de seis rotores de duas pás com tanque, barra de bicos e pernas de pouso | 844 | 2,7 × 0,9 × 3,0 m | 110,3 KB |

## Sede e beira de estrada

![Sede e beira de estrada](docs/farmstead-and-roadside.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/roadside_shop.png" width="120" alt="Venda de beira de estrada"> | **Venda de beira de estrada**<br>[`roadside_shop.glb`](models/roadside_shop.glb) | Venda com varanda coberta, balcão aberto, placa lisa, moenda de caldo de cana, feixe de cana, banco e tambores | 1.092 | 8,1 × 6,6 × 9,1 m | 152,1 KB |
| <img src="previews/rural_chapel.png" width="120" alt="Capela"> | **Capela**<br>[`rural_chapel.glb`](models/rural_chapel.glb) | Capela rural com torre do sino, porta em arco, cruz e o cruzeiro no adro | 1.068 | 6,9 × 13,1 × 12,2 m | 149,0 KB |
| <img src="previews/rural_school.png" width="120" alt="Escola rural"> | **Escola rural**<br>[`rural_school.glb`](models/rural_school.glb) | Escola de uma sala com varanda, janelas, mastro e portão do pátio | 1.468 | 14,8 × 9,0 × 13,3 m | 200,7 KB |
| <img src="previews/tire_repair_shop.png" width="120" alt="Borracharia"> | **Borracharia**<br>[`tire_repair_shop.glb`](models/tire_repair_shop.glb) | Galpão aberto de alvenaria com cobertura de chapa, pilhas de pneus, compressor, tambor e placa de pneu pintado | 3.900 | 8,3 × 5,8 × 7,2 m | 513,1 KB |
| <img src="previews/farm_sign.png" width="120" alt="Placa de fazenda"> | **Placa de fazenda**<br>[`farm_sign.glb`](models/farm_sign.glb) | Placa de entrada de fazenda em branco, sobre dois mourões | 104 | 3,8 × 3,2 × 0,4 m | 17,6 KB |
| <img src="previews/farmhouse_with_veranda.png" width="120" alt="Sede de fazenda com varanda"> | **Sede de fazenda com varanda**<br>[`farmhouse_with_veranda.glb`](models/farmhouse_with_veranda.glb) | Casa térrea caiada de 13 × 8,5 m sobre embasamento de pedra, varanda alpendrada em volta com colunas, mureta e piso vermelho, telhado de telha de quatro águas, janelas e portas com folhas azuis, escadinha, chaminé do fogão a lenha, rede, banco, canteiros floridos, duas palmeiras-imperiais e uma mangueira | 5.964 | 27,7 × 11,3 × 21,9 m | 781,1 KB |
| <img src="previews/machinery_shed_workshop.png" width="120" alt="Galpão de máquinas com oficina"> | **Galpão de máquinas com oficina**<br>[`machinery_shed_workshop.glb`](models/machinery_shed_workshop.glb) | Galpão aberto de 14 × 12 m com pilares de aço, cobertura em arco sobre tesouras treliçadas e fundo de chapa; oficina de blocos no canto com porta de enrolar, janelas, bancada e painel de ferramentas; dentro, um trator, tambores, pneus, galões e um pallet de adubo | 5.996 | 15,2 × 7,4 × 13,4 m | 793,2 KB |
| <img src="previews/farm_fuel_station.png" width="120" alt="Posto de combustível da fazenda"> | **Posto de combustível da fazenda**<br>[`farm_fuel_station.glb`](models/farm_fuel_station.glb) | Tanque aéreo horizontal de diesel (4,6 m) sobre berços de concreto dentro da bacia de contenção, com escada, passarela, boca de visita e respiro; tubo até a bomba na ilha com a mangueira e o bico, cobertura de duas águas, extintores e tambor de óleo | 2.626 | 10,0 × 5,3 × 8,5 m | 346,4 KB |
| <img src="previews/rural_water_tower.png" width="120" alt="Caixa d'água em torre de concreto"> | **Caixa d'água em torre de concreto**<br>[`rural_water_tower.glb`](models/rural_water_tower.glb) | Reservatório cilíndrico caiado com tampa cônica sobre torre de concreto de quatro pilares e cintas (13 m), guarda-corpo, escada marinheiro com gaiola, tubos de subida e descida com registro, poço com bomba centrífuga sob telheiro e o quadro de comando no poste | 2.254 | 8,5 × 13,6 × 7,2 m | 296,0 KB |

## Maquete

![Maquete](docs/diorama.jpg)

| Prévia | Modelo | Descrição | Triângulos | Tamanho (L × A × P) | Arquivo |
|---|---|---|---|---|---|
| <img src="previews/brazilian_farm_diorama.png" width="120" alt="Maquete de fazenda brasileira"> | **Maquete de fazenda brasileira**<br>[`brazilian_farm_diorama.glb`](models/brazilian_farm_diorama.glb) | Maquete de fazenda em um bloco de terra com as camadas do solo à mostra: sede, curral, armazém e silos, lavouras de soja, cana e café, pivô, açude, estrada de terra e as máquinas trabalhando | 73.560 | 161,7 × 45,5 × 121,3 m | 9.611,2 KB |
| <img src="previews/soybean_harvest_front.png" width="120" alt="Frente de colheita de soja"> | **Frente de colheita de soja**<br>[`soybean_harvest_front.glb`](models/soybean_harvest_front.glb) | Maquete de 80 × 60 m com as camadas do solo à mostra, soja madura e palhada, colhedora descarregando na carreta graneleira, silo-bolsa e bitrem na estrada de terra | 34.326 | 80,4 × 13,1 × 60,4 m | 4.463,0 KB |

## Perguntas frequentes

### Posso usar os modelos num jogo ou aplicativo comercial?

Sim. O pacote está em domínio público (CC0 1.0): use, modifique e redistribua, inclusive em projetos comerciais, sem pedir licença nem dar crédito.

### Que programas abrem os arquivos?

Qualquer editor 3D, motor de jogo ou biblioteca 3D da web que leia glTF 2.0 binário (.glb). Ligue a cor por vértice no material se as cores aparecerem cinza.

### Os modelos estão em escala?

Sim. Uma unidade é um metro, Y para cima e a frente de todo modelo para +Z.

### O que tem de brasileiro no pacote?

Usina e treminhão de cana, gado nelore, terreiro e colhedora de café, barcaça de cacau, casa de farinha, monjolo, eucaliptal e fornos de carvão, entre outros.

## Licença

Domínio público ([CC0 1.0](LICENSE)): use, modifique e redistribua, inclusive em projetos comerciais, sem pedir licença nem dar crédito. O crédito a Kayque Rotondo é bem-vindo.
