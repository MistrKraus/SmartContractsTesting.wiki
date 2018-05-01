## Předpoklady:
V naší aplikaci máme napsaný Smart kontrakt (viz [zde](https://github.com/MistrKraus/SmartContractsTesting/wiki/Smart-kontrakt)) a funkce v JavaScriptu, které umí vytvářet kontrakty a volat metody kontraktu (viz [zde](https://github.com/MistrKraus/SmartContractsTesting/wiki/P%C5%99%C3%ADstup-k-vyslan%C3%A9mu-smart-kontraktu)) s přístupem k adrese v MetaMasku (viz [zde](https://github.com/MistrKraus/SmartContractsTesting/wiki/P%C5%99ipojen%C3%AD-k-MetaMasku-p%C5%99es-JavaScript))

## Vytvoření kontraktu

* Z MetaMasku získáme **adresu** účtu.
* Získáme potřebné parametry pro konstruktor kontraktu.
* Voláme funkci z JavaScriptu, která vyšle kontrakt (zavolá konstruktor).
* V MetaMasku se objeví informace o transakci a je potřeba transakci potvrdit stiskem tlačítka **SUBMIT**.
* Z účtu se odebere požadovaná částka a vloží se do Smart kontraktu.
* Nyní je kontrakt vyslán na blockchain Etherea a čekáme na vytěžení kontraktu.

## Volání metod kontraktu
* Z MetaMasku získáme **adresu** účtu.
* Voláme funkci z JavaScriptu, která zavolá metodu kontraktu.
* V MetaMasku se objeví informace o transakci a je potřeba transakci potvrdit stiskem tlačítka **SUBMIT**.
* Z účtu se odebere částka nutná pro vytěžení metody kontraktu.
* Nyní čekáme na vytěžení dané metody. Po vytěžení budou provedeny požadované změny (převod peněz).



