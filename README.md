Partint d'una o diverses capes d'afeccions i una capa parcel·laria, aquest complement genera un plànol individualitzat de les afeccions contingudes dins de cada geometria de la capa capa parcel·laria.

És condició prèvia que les geometries de les capes d'afeccions estiguin "tallades" per la capa parcel·laria.

En els panells corresponents s'han de seleccionar les capes d'afeccions i la capa parcel·laria (de tipus vectorial). Opcionalment també es disposa d'un panell per seleccionar una capa de tipus ràster que actui com a capa de fons. Es necessari, usant el botó habilitat, per a tal fi, seleccionar un geopackage de sortida on es guardaran algunes de les noves capes seleccionades.

L'algoritme actua generant:
1- Una copia (un clone) de les capes d'afeccions.
2- Una copia (un clone) de la capa parcel·laria amb una simbologia especifica que interactua amb l'atlas.
3- Una capa anomenada "cobertura_atlas" per ser usada com a cobertura de l'atlas.
4- Opcionalment, si els chekbox corresponent està marcat, les capes dels vèrtex de les afeccions, amb els valors de les coordenades X i Y en la taula d'atributs.
5- Un grup de capes anomenat "Atlas_layers", que agrupa totes les capes generades.
6- Es configura un tema de mapa anomenat "Atlas_map_theme" amb una visualització dissenyada per controlar la visualització del mapa de la composició d'impressió.
7- Finalment, es carrega una composició d'impressió, anomenada "Plànols actes", preparada per configurar-hi un atlas a partir de la capa "cobertura_atlas". Mitjançant el botó habilitat es pot canviar la composició generada escollint una plantilla (fitxer .qpt) personalitzada per l'usuari. En cas de no seleccionar cap fitxer es carregarà una plantilla predeterminada.