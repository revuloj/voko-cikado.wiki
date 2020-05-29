Ni serĉas laŭ pluraj manieroj en la tekstaro. La predikatoj por serĉado estas en la dosiero [`ekzfnt.pl`](https://github.com/revuloj/voko-cikado/blob/master/pro/ekzfnt.pl). La tekstoj, tra kiuj ni serĉas estas preparitaj kiel faktoj `cit(Vrk:Dos,Lok,Txt)`, kiuj enhavas po unu frazon kune kun la loko (ekz. ĉapitro), dosiero kaj verko, en kiu ili aperas.

## Ekzakta serĉo

`find(contains,...)` trovas frazojn, kiuj enhavas la serĉtekston. Se jes ili listiĝas en la listo de trovoj kun simileco 1.

## Serĉo per `isub`

`find(isub,...)` elkalkulas per la predikato [`isub`](https://www.swi-prolog.org/pldoc/man?section=isub) de SWI-Prologo la similecon inter la serĉata kaj la kandidata frazo per longeco de komunaj sub-tekstoj.

## Serĉo per n-gramoj

`find(ngram,...)` dishakas kaj la serĉfrazon kaj la kandidatan frazon en samlongajn pecojn de `n` signoj (pro tio la nomo n-gramo). Konkrete ni uzas pecojn de po 4 signoj. Kaj nombras kiom da tiaj pecoj ambaŭ havas komune. El tio kalkuliĝas la simileco inter ambaŭ.

Surbaze de tiuj tri metodoj ni realigis du serĉojn: `findbest` uzas serĉon per metodoj `contains` kaj `isub` kaj `findsmart` uzas la metodon `ngram`.

El la trovaĵoj la plej bonaj estas elektitaj, duoblaĵoj forigitaj kaj ordigitaj kun malkreskanta simileco. La serĉo okazas paralele en la listo de verkoj per `concurrent_maplist`. La nombro de paralelaj serĉfadenoj dependas de la uzeblaj procesoro-kernoj.

