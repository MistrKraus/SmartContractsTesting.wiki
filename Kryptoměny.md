Kryptoměny jsou decentralizované a neregulované _( - většinou )_ virtuální měny, založené na technologii **blockchain**. Tato technologie veškeré transakce ověřuje a díky tomu je nelze odcizit. Stejně jako pro **fiat měny** _( klasické centralizované měny jako je €, $, Czk apod.)_ je pro uložení kryptoměn potřeba **peněženka**. Narozdíl od fiat měn je však jejich hodnota **velmi volatilní** _( kolísá )_ a většinou _( Existují výjimky - např. **Tether** )_ **není regulovaná** _( hodnotu určuje volný trh )_.

# Blockchain
Distribuovaná decentralizovaná peer-to-peer databáze, která uchovává záznamy, které nelze neoprávněně ovlivnit vnější stranou ani samotnými uzly sítě. Neoprávněné upravování databáze je zajištěno pomocí asymetrického šifrování.

# Peněženka pro kryptoměny
Peněženky slouží pro uchování kryptoměn, kontrolu zůstatku a jejich odesílání. Fungují spíše jako učetní kniha, než jako peněženka - Jsou v ní uloženy všechny záznamy o platbách a přijetí měn. Peněženka má tři důležité řetězce: **Privátní klíč**, **Veřejný klíč** a **Adresu**. Privátní klíč umožňuje manipulaci s obsahem peněženky, proto ho **nikdy s nikým nesdílejte**, dále vytváří digitální podpis, veřejný klíč potvrzuje, že je podpis skutečně Váš ( patří ke konkrétnímu privátnímu klíči ). Veřejný klíč je od privátního matematicky odvozen, kdokoli do něj může něco zašifrovat, ale obsah lze prohlížet pouze s klíčem privátním. Adresa je hash veřejného klíče, slouží k jednorázovému přijmutí měny - Pokud chceme od někoho přijmout kryptoměnu, peněženka Vám vygeneruje adresu, kterou protistraně poskytneme. Peněženek existuje velké množství a typů, ty se ale dělí do pár základních skupin:
1. Online / Offline
1. Softwarové / Hardwarové
1. Desktopové / Mobilní / Papírové
1. Pro jednu měnu / Více měn
1. Deterministické / Diskrétní

Za nejbezpečnější je označována **offline hardwarová** peněženka, jako je například _česká peněženka_ zvaná **Tretor**, dále existuje například **Ledeger**. 

# Odesílání & přijímání kryptoměn
K odeslání kryptoměny je potřeba samozřejmě přístup do peněženky, poté už jen adresa peněženky, kam obnos chcete odeslat. Každá transakce je realizována takzvanými **těžaři** - počítače, které poskytují svůj výpočetní výkon, k zápisu těchto transakcí. V transakci je veřejný klíč znám až poté, co je měna "utracena" - validována. Validace je prováděna porovnáním digitálního otisku s veřejným klíčem, těžaři potvrzují, že privátní klíč skutečně udělal digitální otisk pro tuto transakci, poté zkontrolují zda má veřejný klíč stejný hash jako výstupní transakce. Až poté je transakce validována a měna utracena.