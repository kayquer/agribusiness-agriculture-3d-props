# Agribusiness & Agriculture 3D Props: 82 low poly Brazilian farm models (glTF/GLB, CC0)

🇬🇧 **English** · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 [Español](README.es.md)

![Low poly Brazilian farm diorama: sugarcane field with the harvester, soybean field with the combine unloading, coffee rows, grain warehouse, corral, pond and the soil layers on the sides](docs/cover.jpg)

**Agribusiness & Agriculture 3D Props** is a free pack of 82 low poly 3D models of Brazilian agribusiness and agriculture, at real-world scale, ready for games, simulations, visualization and teaching material. It covers sugarcane and ethanol (5), grain and soybean (13), cotton (2), beef cattle (13), dairy, poultry and fish (3), smallholding (7), coffee (6), fruit and cocoa (2), forestry (5), seedlings and greenhouse (2), machinery (7), irrigation and energy (4), agricultural aviation (2) and farmstead and roadside (9), plus two dioramas built from the pack's own models (a farm and a soybean harvest front). Generic designs with no manufacturer branding, text or logos; signs are blank.

⬇️ **[Download the zip from the pack page](https://kkyqr.itch.io/agribusiness-agriculture-3d-props)** (free, optional donation)

![Mosaic with the 82 models in the pack](docs/all-models.jpg)

## At a glance

| | |
|---|---|
| Models | 82: sugarcane and ethanol (5) · grain and soybean (13) · cotton (2) · beef cattle (13) · dairy, poultry and fish (3) · smallholding (7) · coffee (6) · fruit and cocoa (2) · forestry (5) · seedlings and greenhouse (2) · machinery (7) · irrigation and energy (4) · agricultural aviation (2) · farmstead and roadside (9) · diorama (2) |
| Format | binary glTF 2.0 (`.glb`), one model per file, textures embedded (also as PNG in `textures/`) |
| Triangles | 104 to 73,560 per model |
| File size | 17.6 to 9,611.2 KB |
| Materials | vertex colors with baked shading and grayscale 64 × 64 px textures (sheet metal, metal, wood, canvas, tire, stone, thatch) |
| Scale and axes | meters, Y up, front facing +Z, origin on the ground at the center of the model |
| Catalog | [`catalog.json`](catalog.json): name, section, description, file, triangles and size of every model, in English and Portuguese |
| Author | Kayque Rotondo |
| License | public domain, [CC0 1.0](LICENSE) |

## How to use

- Colors live in the vertex colors: turn vertex colors on in the material if your program does not do it by itself.
- Buildings have a foundation that goes up to 1.9 m below ground, so they sit well on uneven terrain; ground level is y = 0.
- Field plots (soybean, corn, coffee, orange, eucalyptus) are blocks of about 20 × 20 m that tile side by side to make a whole plantation.
- The center pivot is a single span; for a full field, repeat the span and drive tower along +X.
- The dioramas rest their base at y = 0 (like on a table); the surface sits 12 m above it on the farm and 6 m above it on the soybean harvest.

## Sugarcane and ethanol

![Sugarcane and ethanol](docs/sugarcane-and-ethanol.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/sugarcane_mill.png" width="120" alt="Sugarcane mill"> | **Sugarcane mill**<br>[`sugarcane_mill.glb`](models/sugarcane_mill.glb) | Sugar and ethanol mill: long crushing hall, boiler house with two brick chimneys, distillery tanks and columns, bagasse pile with its conveyor and a cane trailer at the feed table | 5,428 | 59.1 × 44.6 × 38.1 m | 717.7 KB |
| <img src="previews/sugarcane_road_train.png" width="120" alt="Sugarcane road train"> | **Sugarcane road train**<br>[`sugarcane_road_train.glb`](models/sugarcane_road_train.glb) | Truck tractor with two cage trailers loaded with chopped cane, assembled as one model (26 m) | 8,364 | 3.0 × 4.1 × 25.9 m | 1,093.8 KB |
| <img src="previews/sugarcane_harvester.png" width="120" alt="Sugarcane harvester"> | **Sugarcane harvester**<br>[`sugarcane_harvester.glb`](models/sugarcane_harvester.glb) | Tracked harvester with spiral crop dividers, topper, cab at the front, trash extractor and the unloading elevator to the right | 1,046 | 4.8 × 5.5 × 11.0 m | 144.6 KB |
| <img src="previews/sugarcane_haul_out_wagon.png" width="120" alt="Cane haul-out wagon"> | **Cane haul-out wagon**<br>[`sugarcane_haul_out_wagon.glb`](models/sugarcane_haul_out_wagon.glb) | Tractor pulling the tall tipping wagon full of cane that runs beside the harvester | 3,046 | 3.2 × 3.4 × 9.9 m | 408.3 KB |
| <img src="previews/vinasse_tanker_truck.png" width="120" alt="Vinasse tanker truck"> | **Vinasse tanker truck**<br>[`vinasse_tanker_truck.glb`](models/vinasse_tanker_truck.glb) | Truck tractor and steel tanker for sugarcane fertigation, with a catwalk, ladder, three access hatches and a hose connected to the rear valve | 6,892 | 3.1 × 4.4 × 15.2 m | 900.6 KB |

## Grain and soybean

![Grain and soybean](docs/grain-and-soybean.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/combine_harvester.png" width="120" alt="Combine harvester"> | **Combine harvester**<br>[`combine_harvester.glb`](models/combine_harvester.glb) | Combine with a 9.2 m header and reel, grain tank on top and the unloading auger folded along the side | 1,604 | 9.3 × 5.0 × 9.5 m | 216.5 KB |
| <img src="previews/combine_harvester_unloading.png" width="120" alt="Combine harvester unloading"> | **Combine harvester unloading**<br>[`combine_harvester_unloading.glb`](models/combine_harvester_unloading.glb) | The same combine with the unloading auger swung out to the left | 1,604 | 10.3 × 5.0 × 9.5 m | 216.6 KB |
| <img src="previews/tractor_with_grain_cart.png" width="120" alt="Tractor with grain cart"> | **Tractor with grain cart**<br>[`tractor_with_grain_cart.glb`](models/tractor_with_grain_cart.glb) | Tractor pulling a grain cart with the unloading auger and the cover | 2,406 | 3.7 × 4.0 × 10.5 m | 325.8 KB |
| <img src="previews/grain_warehouse.png" width="120" alt="Grain warehouse"> | **Grain warehouse**<br>[`grain_warehouse.glb`](models/grain_warehouse.glb) | 20 × 12 m galvanized sheet warehouse with a gable roof, sliding doors, roof fans, covered intake pit at the front and a conveyor up the side | 1,792 | 21.4 × 12.0 × 14.9 m | 242.0 KB |
| <img src="previews/grain_dryer.png" width="120" alt="Grain dryer"> | **Grain dryer**<br>[`grain_dryer.glb`](models/grain_dryer.glb) | Dryer column with bands and hood, bucket elevator with spouts, a holding silo and the wood-fired furnace with its chimney | 740 | 10.5 × 18.4 × 6.7 m | 106.7 KB |
| <img src="previews/silo_bag.png" width="120" alt="Silo bag"> | **Silo bag**<br>[`silo_bag.glb`](models/silo_bag.glb) | Long white plastic grain bag lying on the ground, with fold marks and soil along the base | 780 | 26.3 × 2.7 × 3.0 m | 105.4 KB |
| <img src="previews/grain_train.png" width="120" alt="Grain train"> | **Grain train**<br>[`grain_train.glb`](models/grain_train.glb) | Long-hood diesel locomotive and three hopper wagons loaded with grain, on 1.6 m gauge (59 m) | 1,852 | 3.1 × 4.5 × 59.3 m | 247.3 KB |
| <img src="previews/grain_silo_battery.png" width="120" alt="Grain silo battery"> | **Grain silo battery**<br>[`grain_silo_battery.glb`](models/grain_silo_battery.glb) | Four corrugated steel grain bins (9.2 m across, 14 m to the peak) with stiffeners, cone roofs and aeration fans; bucket elevator in a 29 m lattice tower, distribution spouts down to each bin, catwalk across the tops, caged ladders, discharge conveyor and a covered intake pit (44 × 21 m) | 5,850 | 43.4 × 33.5 × 20.6 m | 761.8 KB |
| <img src="previews/grain_road_train.png" width="120" alt="Grain road train (B-double truck)"> | **Grain road train (B-double truck)**<br>[`grain_road_train.glb`](models/grain_road_train.glb) | Generic cab-over 6x4 truck tractor with two high-sided grain semi-trailers with stakes and a tied-down blue tarp, 9 axles, 26 m long | 7,980 | 3.2 × 4.0 × 26.1 m | 1,046.1 KB |
| <img src="previews/truck_tipper_grain_intake.png" width="120" alt="Truck tipper at a grain intake"> | **Truck tipper at a grain intake**<br>[`truck_tipper_grain_intake.glb`](models/truck_tipper_grain_intake.glb) | 12.8 m tipping platform raised by two telescopic rams, with a grain truck tilted back and pouring soybeans through its tailgate onto the intake pit grate; concrete base with ramp, hydraulic unit, operator booth, outgoing conveyor and a 10.6 m steel roof | 4,544 | 16.8 × 12.0 × 25.0 m | 603.5 KB |
| <img src="previews/soybean_field_plot.png" width="120" alt="Soybean field plot"> | **Soybean field plot**<br>[`soybean_field_plot.glb`](models/soybean_field_plot.glb) | 20 × 20 m piece of crop field on red soil with no-till straw, 40 soybean rows 0.5 m apart and 0.6 m tall, and the dirt farm track with tire ruts and grass along the edge | 5,842 | 23.3 × 0.9 × 23.2 m | 758.0 KB |
| <img src="previews/corn_field_plot.png" width="120" alt="Corn field plot"> | **Corn field plot**<br>[`corn_field_plot.glb`](models/corn_field_plot.glb) | 16 × 16 m piece of crop field with 18 corn rows 0.9 m apart and 2.4 m tall, tassels on top, whole plants with ears and leaves at the edge, straw and the dirt farm track | 5,960 | 19.6 × 3.1 × 19.2 m | 773.2 KB |
| <img src="previews/truck_scale_with_booth.png" width="120" alt="Truck scale with booth"> | **Truck scale with booth**<br>[`truck_scale_with_booth.glb`](models/truck_scale_with_booth.glb) | Loaded grain truck on an 18 m concrete weighbridge with approach ramps, a weigh station booth, a display and a traffic light | 6,964 | 9.7 × 4.6 × 28.0 m | 917.9 KB |

## Cotton

![Cotton](docs/cotton.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/cotton_picker_round_module.png" width="120" alt="Cotton picker with round module builder"> | **Cotton picker with round module builder**<br>[`cotton_picker_round_module.glb`](models/cotton_picker_round_module.glb) | Generic cotton picker with six row units at the front, air ducts up to the accumulator basket, cab, 1.9 m dual front wheels, the round module chamber at the back and a wrapped module on the handler (12 m) | 4,422 | 6.0 × 5.3 × 12.4 m | 585.7 KB |
| <img src="previews/cotton_round_modules.png" width="120" alt="Cotton modules"> | **Cotton modules**<br>[`cotton_round_modules.glb`](models/cotton_round_modules.glb) | Five round cotton modules (2.3 m) wrapped in plain plastic, four in a row and one set apart, and an 11 m rectangular module of pressed seed cotton under a tarp tied with ropes and sandbags | 3,516 | 12.0 × 2.8 × 9.6 m | 458.2 KB |

## Beef cattle

![Beef cattle](docs/beef-cattle.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/cattle_corral.png" width="120" alt="Cattle corral"> | **Cattle corral**<br>[`cattle_corral.glb`](models/cattle_corral.glb) | 16 × 12 m board corral with a divider, open gate, covered squeeze chute, loading ramp, salt trough and round water trough | 1,880 | 20.9 × 3.6 × 14.8 m | 253.7 KB |
| <img src="previews/cattle_truck.png" width="120" alt="Cattle truck"> | **Cattle truck**<br>[`cattle_truck.glb`](models/cattle_truck.glb) | Truck with a slatted board body and rear doors | 4,056 | 3.0 × 4.1 × 13.8 m | 537.8 KB |
| <img src="previews/salt_trough.png" width="120" alt="Salt trough"> | **Salt trough**<br>[`salt_trough.glb`](models/salt_trough.glb) | Covered wooden trough for cattle salt | 116 | 3.4 × 2.0 × 1.6 m | 21.0 KB |
| <img src="previews/farm_gate.png" width="120" alt="Farm gate"> | **Farm gate**<br>[`farm_gate.glb`](models/farm_gate.glb) | Five-board gate with the Z brace, swung open, posts and the start of the wire fences | 236 | 5.6 × 2.2 × 4.1 m | 34.8 KB |
| <img src="previews/cattle_scale.png" width="120" alt="Cattle scale"> | **Cattle scale**<br>[`cattle_scale.glb`](models/cattle_scale.glb) | Tube cage on a weighing platform, guillotine gates at both ends, sheet roof, the scale keeper's booth with a blank dial and the start of the alleys | 1,132 | 5.2 × 3.8 × 8.6 m | 156.4 KB |
| <img src="previews/bunker_silo.png" width="120" alt="Bunker silo"> | **Bunker silo**<br>[`bunker_silo.glb`](models/bunker_silo.glb) | Sloped concrete walls with buttresses, silage covered with a tarp held down by old tires, open front showing the cut face | 1,856 | 8.6 × 3.1 × 19.0 m | 245.9 KB |
| <img src="previews/hay_bales.png" width="120" alt="Hay bales"> | **Hay bales**<br>[`hay_bales.glb`](models/hay_bales.glb) | Pyramid of round hay bales, a stack of small square bales with their twine and two wrapped silage bales | 3,312 | 8.0 × 4.1 × 4.5 m | 439.4 KB |
| <img src="previews/cattle_grid.png" width="120" alt="Cattle grid"> | **Cattle grid**<br>[`cattle_grid.glb`](models/cattle_grid.glb) | Pit with rails laid across, concrete beams and white wing posts | 420 | 5.4 × 1.5 × 3.0 m | 57.7 KB |
| <img src="previews/nelore_cattle_herd.png" width="120" alt="Nelore cattle herd"> | **Nelore cattle herd**<br>[`nelore_cattle_herd.glb`](models/nelore_cattle_herd.glb) | Nelore cattle, the white zebu with hump, dewlap and droopy ears: a bull with a tall hump and grey forequarters, three cows (one grazing) and a cream calf, with grass tufts (~7 × 6 m) | 2,014 | 6.6 × 1.8 × 6.3 m | 261.2 KB |
| <img src="previews/cattle_feedlot.png" width="120" alt="Cattle feedlot"> | **Cattle feedlot**<br>[`cattle_feedlot.glb`](models/cattle_feedlot.glb) | 26 × 16 m feedlot: two dirt-floor pens with pipe fences, a long covered concrete feed bunk with the neck rail and feed, concrete apron, feed alley, a water trough on the divider, a shade cloth in each pen and nine Nelore steers | 5,862 | 26.0 × 3.7 × 16.2 m | 764.5 KB |
| <img src="previews/horses_at_hitching_rail.png" width="120" alt="Horses at a hitching rail"> | **Horses at a hitching rail**<br>[`horses_at_hitching_rail.glb`](models/horses_at_hitching_rail.glb) | Two horses tied by the halter to a wooden hitching rail: a dun with black mane and lower legs wearing a plain leather saddle and a bare grey, plus a board trough with corn (~6 × 5 m) | 1,326 | 6.2 × 2.0 × 4.8 m | 178.8 KB |
| <img src="previews/windmill_water_pump.png" width="120" alt="Windmill water pump"> | **Windmill water pump**<br>[`windmill_water_pump.glb`](models/windmill_water_pump.glb) | 11 m farm windmill: galvanized lattice tower with a ladder, 3.2 m wheel with 18 blades, tail vane, pump rod and pump at the base, a round concrete water reservoir and a cattle water trough with a Nelore cow drinking | 2,160 | 12.6 × 10.8 × 6.7 m | 290.0 KB |
| <img src="previews/tractor_with_feed_mixer_wagon.png" width="120" alt="Tractor with feed mixer wagon"> | **Tractor with feed mixer wagon**<br>[`tractor_with_feed_mixer_wagon.glb`](models/tractor_with_feed_mixer_wagon.glb) | Tractor towing a feed mixer with a flared tub, tapered vertical auger, side discharge chute and scale display on the drawbar | 3,338 | 3.5 × 3.0 × 9.0 m | 442.6 KB |

## Dairy, poultry and fish

![Dairy, poultry and fish](docs/dairy-poultry-and-fish.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/poultry_house_broiler_barn.png" width="120" alt="Poultry house (broiler barn)"> | **Poultry house (broiler barn)**<br>[`poultry_house_broiler_barn.glb`](models/poultry_house_broiler_barn.glb) | 60 × 12 m broiler house: low wall, pillars, plain yellow side curtains, fiber cement gable roof, seven exhaust fans at one end, evaporative cooling pads at the other, two feed bins with their augers and a fiberglass water tank on a tower | 5,188 | 61.2 × 6.0 × 17.4 m | 680.4 KB |
| <img src="previews/dairy_milking_parlor.png" width="120" alt="Herringbone milking parlor"> | **Herringbone milking parlor**<br>[`dairy_milking_parlor.glb`](models/dairy_milking_parlor.glb) | Herringbone milking parlor under a 12 × 9 m open roof: concrete platforms with ramps on both sides of the pit, stainless rails and milk line, seven Holstein cows with milking units, a masonry milk room and the stainless bulk milk cooling tank with its condensing unit | 5,690 | 18.0 × 5.3 × 10.5 m | 741.7 KB |
| <img src="previews/fish_farm_pond.png" width="120" alt="Fish farm pond"> | **Fish farm pond**<br>[`fish_farm_pond.glb`](models/fish_farm_pond.glb) | Dug fish pond with an 18 × 11 m water surface and grassy earth dikes (32 × 20 m overall), cattails in the corners, two floating paddlewheel aerators with foam, a wooden pier, a floating feeding ring, power poles and the small feed shed with sacks | 3,164 | 31.6 × 3.2 × 20.4 m | 419.5 KB |

## Smallholding

![Smallholding](docs/smallholding.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/chicken_coop.png" width="120" alt="Chicken coop"> | **Chicken coop**<br>[`chicken_coop.glb`](models/chicken_coop.glb) | Board coop on legs with a lean-to roof, slatted ramp, nest boxes on the side, wire-mesh run with a small gate, feeder, waterer and seven chickens | 1,650 | 4.0 × 3.0 × 7.1 m | 220.8 KB |
| <img src="previews/pigsty.png" width="120" alt="Pigsty"> | **Pigsty**<br>[`pigsty.glb`](models/pigsty.glb) | Three pens with plastered low walls, lean-to roof over the back, concrete troughs, board gates and the pigs, including a sow with three piglets | 3,174 | 8.9 × 2.6 × 5.7 m | 420.8 KB |
| <img src="previews/monjolo_water_pounder.png" width="120" alt="Monjolo (water-powered pounder)"> | **Monjolo (water-powered pounder)**<br>[`monjolo_water_pounder.glb`](models/monjolo_water_pounder.glb) | Long beam pivoting between two posts, the trough at the back that fills from the water chute, the pestle in the mortar and a small thatched shelter | 480 | 2.5 × 3.5 × 10.2 m | 73.8 KB |
| <img src="previews/water_wheel_mill.png" width="120" alt="Water wheel"> | **Water wheel**<br>[`water_wheel_mill.glb`](models/water_wheel_mill.glb) | 5.6 m wooden overshot wheel with buckets, the elevated chute on trestles, a stone channel and the small cornmeal mill house | 1,662 | 6.1 × 6.5 × 11.0 m | 226.8 KB |
| <img src="previews/cassava_flour_house.png" width="120" alt="Cassava flour house"> | **Cassava flour house**<br>[`cassava_flour_house.glb`](models/cassava_flour_house.glb) | Open thatched shed with a brick oven and wide roasting pan, grating wheel with the grater, screw press, piled cassava roots and flour sacks | 1,496 | 9.6 × 4.6 × 10.0 m | 210.2 KB |
| <img src="previews/ox_cart.png" width="120" alt="Ox cart"> | **Ox cart**<br>[`ox_cart.glb`](models/ox_cart.glb) | Solid wooden wheels with crescent cutouts, board deck with side stakes, a load of firewood, the pole resting on a forked stick and the yoke at its tip | 996 | 2.0 × 1.9 × 7.2 m | 134.8 KB |
| <img src="previews/apiary_beehives.png" width="120" alt="Apiary with beehives"> | **Apiary with beehives**<br>[`apiary_beehives.glb`](models/apiary_beehives.glb) | Apiary with six standard beehives in a row on stands (brood box, honey supers with hand holds, metal lid and a brick), a smoker, stacked empty supers, a wire fence with a small gate, flowering shrubs and grass (~11 × 6 m) | 3,784 | 11.4 × 1.4 × 6.0 m | 495.9 KB |

## Coffee

![Coffee](docs/coffee.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/coffee_drying_yard.png" width="120" alt="Coffee drying yard"> | **Coffee drying yard**<br>[`coffee_drying_yard.glb`](models/coffee_drying_yard.glb) | Concrete yard with coffee drying in strips and windrows, a folded black tarp and a wooden rake | 688 | 22.0 × 3.5 × 14.0 m | 99.4 KB |
| <img src="previews/empty_drying_yard.png" width="120" alt="Empty drying yard"> | **Empty drying yard**<br>[`empty_drying_yard.glb`](models/empty_drying_yard.glb) | The same yard without coffee (rainy season): concrete, rake and folded tarp | 532 | 22.0 × 3.5 × 14.0 m | 76.6 KB |
| <img src="previews/coffee_dryer.png" width="120" alt="Coffee dryer"> | **Coffee dryer**<br>[`coffee_dryer.glb`](models/coffee_dryer.glb) | Rotary sheet-metal drum on a stand under a gable shed, brick furnace with chimney, loading hopper and coffee sacks | 1,036 | 9.0 × 5.5 × 7.1 m | 145.0 KB |
| <img src="previews/coffee_storehouse.png" width="120" alt="Coffee storehouse"> | **Coffee storehouse**<br>[`coffee_storehouse.glb`](models/coffee_storehouse.glb) | Two-storey coffee storehouse: stone basement, board upper floor, outside stairs and stacked sacks | 1,548 | 9.8 × 9.6 × 10.3 m | 212.3 KB |
| <img src="previews/coffee_harvester_straddle.png" width="120" alt="Straddle coffee harvester"> | **Straddle coffee harvester**<br>[`coffee_harvester_straddle.glb`](models/coffee_harvester_straddle.glb) | Self-propelled coffee harvester that straddles the row: 4 m high inverted-U frame on four wheels, cab up top on the left, two vibrating rod drums inside the tunnel, catching scales at the bottom, cleaning fan and the elevator with the unloading spout out to the right | 3,254 | 5.6 × 5.7 × 4.6 m | 431.7 KB |
| <img src="previews/coffee_plantation_rows.png" width="120" alt="Coffee plantation rows"> | **Coffee plantation rows**<br>[`coffee_plantation_rows.glb`](models/coffee_plantation_rows.glb) | 20 × 20 m coffee field on red soil: six rows of 2 to 2.5 m coffee shrubs with red and yellow cherries showing, 3.5 m dirt alleys, a farm track at the front with tire ruts and a harvest tarp spread under the shrubs with fallen cherries, a sieve and a sack | 5,660 | 20.0 × 2.4 × 20.3 m | 737.3 KB |

## Fruit and cocoa

![Fruit and cocoa](docs/fruit-and-cocoa.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/orange_orchard_harvest.png" width="120" alt="Orange orchard at harvest"> | **Orange orchard at harvest**<br>[`orange_orchard_harvest.glb`](models/orange_orchard_harvest.glb) | 21 × 20 m orchard with three rows of round dark green orange trees full of fruit, grass alleys and bare soil under the canopies, three raffia bulk bags in the alley (two full, one half full), a picking ladder leaning into a tree and the picker's bag | 4,994 | 21.0 × 4.3 × 23.0 m | 650.8 KB |
| <img src="previews/cocoa_drying_barge.png" width="120" alt="Cocoa drying barge"> | **Cocoa drying barge**<br>[`cocoa_drying_barge.glb`](models/cocoa_drying_barge.glb) | Cocoa drying platform from southern Bahia: masonry storeroom below, 6 × 10 m plank deck 2.4 m off the ground with cocoa beans drying in the sun and raked ridges, rails running on into trestles at the back and the sliding zinc roof, half open; three cocoa trees with the pods growing on the trunk | 3,098 | 13.6 × 5.0 × 20.0 m | 411.0 KB |

## Forestry

![Forestry](docs/forestry.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/eucalyptus_seedling_plot.png" width="120" alt="Seedling plot"> | **Seedling plot**<br>[`eucalyptus_seedling_plot.glb`](models/eucalyptus_seedling_plot.glb) | Prepared soil with rows of freshly planted eucalyptus seedlings on the contour | 880 | 24.0 × 1.1 × 18.0 m | 118.4 KB |
| <img src="previews/eucalyptus_plantation.png" width="120" alt="Eucalyptus plantation"> | **Eucalyptus plantation**<br>[`eucalyptus_plantation.glb`](models/eucalyptus_plantation.glb) | 20 × 20 m planted eucalyptus stand: seven rows of ten trees (3 × 2 m spacing), 17 to 20 m tall, straight pale trunks with old bark at the base, tall narrow grey-green crowns and leaf litter on the ground | 5,752 | 20.7 × 20.0 × 20.6 m | 746.5 KB |
| <img src="previews/forestry_harvester.png" width="120" alt="Forestry harvester"> | **Forestry harvester**<br>[`forestry_harvester.glb`](models/forestry_harvester.glb) | Tracked harvester: swing platform with engine and counterweight, cab with guard grilles on the front and side, boom and stick with hydraulic cylinders and the harvester head (feed rollers, delimbing knives and saw bar) holding a 5 m eucalyptus log | 1,972 | 6.7 × 5.3 × 10.1 m | 269.2 KB |
| <img src="previews/forwarder_with_logs.png" width="120" alt="Forwarder with logs"> | **Forwarder with logs**<br>[`forwarder_with_logs.glb`](models/forwarder_with_logs.glb) | Articulated 8-wheel forwarder on bogies: engine and cab at the front, rear frame with stakes and the headboard, a load of 27 five-metre eucalyptus logs and the folded crane with the grapple resting on the load | 5,776 | 3.1 × 5.1 × 10.7 m | 759.6 KB |
| <img src="previews/charcoal_kilns.png" width="120" alt="Charcoal kilns"> | **Charcoal kilns**<br>[`charcoal_kilns.glb`](models/charcoal_kilns.glb) | Battery of five brick beehive charcoal kilns (3.2 m domes) on sooty ground: arched doors open or sealed with clay, draught holes around the base, light smoke from the two kilns that are burning, a stack of eucalyptus firewood between posts and a charcoal heap with raffia sacks | 4,726 | 18.6 × 3.6 × 8.6 m | 620.2 KB |

## Seedlings and greenhouse

![Seedlings and greenhouse](docs/seedlings-and-greenhouse.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/seedling_nursery.png" width="120" alt="Seedling nursery"> | **Seedling nursery**<br>[`seedling_nursery.glb`](models/seedling_nursery.glb) | Shade-cloth nursery on a wooden frame, raised beds of seedling tubes and a fiberglass water tank on a tower | 3,428 | 22.5 × 5.5 × 9.9 m | 449.6 KB |
| <img src="previews/greenhouse.png" width="120" alt="Greenhouse"> | **Greenhouse**<br>[`greenhouse.glb`](models/greenhouse.glb) | 8 × 18 m arched greenhouse: galvanized tubes, plastic film on the roof and ends, rolled-up side curtains and three vegetable beds inside | 3,548 | 8.3 × 4.4 × 18.1 m | 464.2 KB |

## Machinery

![Machinery](docs/machinery.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/tractor_with_planter.png" width="120" alt="Tractor with planter"> | **Tractor with planter**<br>[`tractor_with_planter.glb`](models/tractor_with_planter.glb) | Wheeled tractor pulling the planter folded for transport (3.4 m) | 2,994 | 3.4 × 2.9 × 8.7 m | 398.1 KB |
| <img src="previews/tractor_with_open_planter.png" width="120" alt="Tractor with open planter"> | **Tractor with open planter**<br>[`tractor_with_open_planter.glb`](models/tractor_with_open_planter.glb) | The same tractor with the planter unfolded: 9 rows over 9 m, fertilizer hopper and gauge wheels | 3,730 | 9.0 × 2.9 × 8.7 m | 493.0 KB |
| <img src="previews/tractor_with_disc_harrow.png" width="120" alt="Tractor with disc harrow"> | **Tractor with disc harrow**<br>[`tractor_with_disc_harrow.glb`](models/tractor_with_disc_harrow.glb) | Wheeled tractor pulling an offset disc harrow: V frame, two crossed gangs of ten discs and transport wheels | 3,332 | 3.8 × 2.9 × 8.5 m | 441.7 KB |
| <img src="previews/tractor_with_round_baler.png" width="120" alt="Tractor with round baler"> | **Tractor with round baler**<br>[`tractor_with_round_baler.glb`](models/tractor_with_round_baler.glb) | Tractor pulling a round baler (pickup at the front, rounded chamber) with a freshly dropped hay bale behind | 2,704 | 2.9 × 2.9 × 10.7 m | 364.2 KB |
| <img src="previews/self_propelled_sprayer.png" width="120" alt="Self-propelled sprayer"> | **Self-propelled sprayer**<br>[`self_propelled_sprayer.glb`](models/self_propelled_sprayer.glb) | High-clearance sprayer with the cab at the front, white tank and the boom folded along the sides | 1,640 | 3.3 × 4.0 × 6.1 m | 220.0 KB |
| <img src="previews/sprayer_with_open_boom.png" width="120" alt="Sprayer with open boom"> | **Sprayer with open boom**<br>[`sprayer_with_open_boom.glb`](models/sprayer_with_open_boom.glb) | The same sprayer with the truss boom open (30 m) | 1,764 | 30.0 × 4.0 × 6.0 m | 236.0 KB |
| <img src="previews/tractor_with_lime_spreader.png" width="120" alt="Tractor with lime spreader"> | **Tractor with lime spreader**<br>[`tractor_with_lime_spreader.glb`](models/tractor_with_lime_spreader.glb) | Tractor towing a tandem-axle agricultural lime spreader with a V-shaped hopper, slat conveyor and twin rear spinner discs with vanes | 4,246 | 3.1 × 3.0 × 11.8 m | 559.6 KB |

## Irrigation and energy

![Irrigation and energy](docs/irrigation-and-energy.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/center_pivot_irrigation.png" width="120" alt="Center pivot (one span)"> | **Center pivot (one span)**<br>[`center_pivot_irrigation.glb`](models/center_pivot_irrigation.glb) | Pivot point tower, a 50 m span with truss and hanging sprinklers, a two-wheel drive tower and the 12 m overhang (the arm runs along +X) | 692 | 63.5 × 4.6 × 4.8 m | 94.1 KB |
| <img src="previews/rural_solar_power_plant.png" width="120" alt="Rural solar power plant"> | **Rural solar power plant**<br>[`rural_solar_power_plant.glb`](models/rural_solar_power_plant.glb) | Ground-mounted solar farm: three rows of 28 tilted modules on posts and rails, string inverters at the row ends, a concrete equipment cabin, a pole with the transformer and a chain-link fence with barbed wire and a double gate (25 × 20 m) | 5,176 | 25.6 × 9.0 × 21.3 m | 679.2 KB |
| <img src="previews/biogas_digester.png" width="120" alt="Biogas digester"> | **Biogas digester**<br>[`biogas_digester.glb`](models/biogas_digester.glb) | Covered lagoon digester: grassy embankment, black liner anchored along the edge and the inflated biogas dome (14 × 8 m), inlet and outlet boxes, gas pipe with filter and blower, a lit flare and the block shelter with the gas generator set | 2,802 | 28.7 × 6.6 × 15.3 m | 373.7 KB |
| <img src="previews/hose_reel_irrigator.png" width="120" alt="Hose reel irrigator"> | **Hose reel irrigator**<br>[`hose_reel_irrigator.glb`](models/hose_reel_irrigator.glb) | Two-wheel travelling hose reel with a 3.5 m spoked drum and the PE hose wound on it, hose guide, turbine drive, drawbar and the hydrant inlet; the hose laid out on the ground to the cart carrying the big sprinkler gun | 3,532 | 5.4 × 4.2 × 16.3 m | 460.7 KB |

## Agricultural aviation

![Agricultural aviation](docs/agricultural-aviation.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/crop_duster_plane.png" width="120" alt="Crop duster plane"> | **Crop duster plane**<br>[`crop_duster_plane.glb`](models/crop_duster_plane.glb) | Low-wing 13 m single-seat spray plane, hopper ahead of the cockpit, spray boom on the trailing edge, fixed landing gear and a two-blade propeller with yellow tips | 772 | 13.3 × 3.6 × 9.5 m | 101.0 KB |
| <img src="previews/spraying_drone.png" width="120" alt="Spraying drone"> | **Spraying drone**<br>[`spraying_drone.glb`](models/spraying_drone.glb) | Six-rotor drone with two-blade propellers, tank, spray bar and landing legs | 844 | 2.7 × 0.9 × 3.0 m | 110.3 KB |

## Farmstead and roadside

![Farmstead and roadside](docs/farmstead-and-roadside.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/roadside_shop.png" width="120" alt="Roadside shop"> | **Roadside shop**<br>[`roadside_shop.glb`](models/roadside_shop.glb) | Small shop with a covered porch, open counter, blank sign, cane juice press, cane bundle, bench and drums | 1,092 | 8.1 × 6.6 × 9.1 m | 152.1 KB |
| <img src="previews/rural_chapel.png" width="120" alt="Chapel"> | **Chapel**<br>[`rural_chapel.glb`](models/rural_chapel.glb) | Rural chapel with bell tower, arched door, cross and a wayside cross in the churchyard | 1,068 | 6.9 × 13.1 × 12.2 m | 149.0 KB |
| <img src="previews/rural_school.png" width="120" alt="Rural school"> | **Rural school**<br>[`rural_school.glb`](models/rural_school.glb) | One-room school with porch, windows, flagpole and yard gate | 1,468 | 14.8 × 9.0 × 13.3 m | 200.7 KB |
| <img src="previews/tire_repair_shop.png" width="120" alt="Tire repair shop"> | **Tire repair shop**<br>[`tire_repair_shop.glb`](models/tire_repair_shop.glb) | Open masonry shed with a sheet roof, tire stacks, compressor, drum and a painted tire sign | 3,900 | 8.3 × 5.8 × 7.2 m | 513.1 KB |
| <img src="previews/farm_sign.png" width="120" alt="Farm sign"> | **Farm sign**<br>[`farm_sign.glb`](models/farm_sign.glb) | Blank farm entrance sign on two posts | 104 | 3.8 × 3.2 × 0.4 m | 17.6 KB |
| <img src="previews/farmhouse_with_veranda.png" width="120" alt="Farmhouse with veranda"> | **Farmhouse with veranda**<br>[`farmhouse_with_veranda.glb`](models/farmhouse_with_veranda.glb) | Single-storey whitewashed 13 × 8.5 m house on a stone base, wraparound veranda with columns, low wall and red floor, hip roof of clay tiles, windows and doors with blue shutters, front steps, wood-stove chimney, hammock, bench, flower beds, two royal palms and a mango tree | 5,964 | 27.7 × 11.3 × 21.9 m | 781.1 KB |
| <img src="previews/machinery_shed_workshop.png" width="120" alt="Machinery shed with workshop"> | **Machinery shed with workshop**<br>[`machinery_shed_workshop.glb`](models/machinery_shed_workshop.glb) | Open 14 × 12 m shed with steel columns, arched roof on curved trusses and a sheet-metal back wall; block workshop in the corner with a roll-up door, windows, workbench and tool board; inside, a tractor, drums, tires, fuel cans and a pallet of fertilizer | 5,996 | 15.2 × 7.4 × 13.4 m | 793.2 KB |
| <img src="previews/farm_fuel_station.png" width="120" alt="Farm fuel station"> | **Farm fuel station**<br>[`farm_fuel_station.glb`](models/farm_fuel_station.glb) | Horizontal above-ground diesel tank (4.6 m) on concrete saddles inside a containment basin, with ladder, walkway, manhole and vent; pipe to the pump on its island with hose and nozzle, gable canopy, fire extinguishers and an oil drum | 2,626 | 10.0 × 5.3 × 8.5 m | 346.4 KB |
| <img src="previews/rural_water_tower.png" width="120" alt="Rural water tower"> | **Rural water tower**<br>[`rural_water_tower.glb`](models/rural_water_tower.glb) | Whitewashed cylindrical tank with a conical lid on a four-column concrete tower with tie beams (13 m), railing, caged ladder, supply and outlet pipes with a valve, a well with a centrifugal pump under a small roof and the control box on a pole | 2,254 | 8.5 × 13.6 × 7.2 m | 296.0 KB |

## Diorama

![Diorama](docs/diorama.jpg)

| Preview | Model | Description | Triangles | Size (W × H × D) | File |
|---|---|---|---|---|---|
| <img src="previews/brazilian_farm_diorama.png" width="120" alt="Brazilian farm diorama"> | **Brazilian farm diorama**<br>[`brazilian_farm_diorama.glb`](models/brazilian_farm_diorama.glb) | Farm diorama on a block of land with the soil layers showing on the sides: farmhouse, corral, grain warehouse and silos, soybean, sugarcane and coffee fields, center pivot, pond, dirt road and the machines at work | 73,560 | 161.7 × 45.5 × 121.3 m | 9,611.2 KB |
| <img src="previews/soybean_harvest_front.png" width="120" alt="Soybean harvest diorama"> | **Soybean harvest diorama**<br>[`soybean_harvest_front.glb`](models/soybean_harvest_front.glb) | An 80 × 60 m cutaway of a soybean field at harvest, with standing soybeans, stubble, a combine unloading into a grain cart, a silo bag and a grain road train waiting on the dirt road | 34,326 | 80.4 × 13.1 × 60.4 m | 4,463.0 KB |

## FAQ

### Can I use these models in a commercial game or app?

Yes. The pack is public domain (CC0 1.0): use, modify and redistribute it, including in commercial projects, without asking permission or giving credit.

### Which programs open the files?

Any 3D editor, game engine or web 3D library that reads glTF 2.0 binary (.glb). Turn on vertex colors in the material if the colors look gray.

### Are the models to scale?

Yes. One unit is one meter, Y is up and the front of every model faces +Z.

### Is there anything Brazilian-specific in the pack?

Yes: sugarcane mills and road trains, Nelore zebu cattle, coffee drying yards and the coffee harvester, cocoa drying barges, cassava flour houses, monjolo pounders, eucalyptus plantations and charcoal kilns, among others.

## License

Public domain ([CC0 1.0](LICENSE)): use, modify and redistribute, including in commercial projects, without asking permission or giving credit. Credit to Kayque Rotondo is welcome.
