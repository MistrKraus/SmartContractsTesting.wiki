## Předpoklady:
V naší aplikaci máme napsaný Smart kontrakt (viz [zde](https://github.com/MistrKraus/SmartContractsTesting/wiki/Smart-kontrakt)) a funkce v JavaScriptu, které umí vytvářet kontrakty a volat metody kontraktu (viz [zde](https://github.com/MistrKraus/SmartContractsTesting/wiki/P%C5%99%C3%ADstup-k-vyslan%C3%A9mu-smart-kontraktu)) s přístupem k adrese v MetaMasku (viz [zde](https://github.com/MistrKraus/SmartContractsTesting/wiki/P%C5%99ipojen%C3%AD-k-MetaMasku-p%C5%99es-JavaScript))

## Vytvoření kontraktu

1. Z MetaMasku získáme **adresu** účtu.
2. Získáme potřebné parametry pro konstruktor kontraktu.
3. Voláme funkci z JavaScriptu, která vyšle kontrakt (zavolá konstruktor).
4. V MetaMasku se objeví informace o transakci a je potřeba transakci potvrdit stiskem tlačítka **SUBMIT**.
5. Z účtu se odebere požadovaná částka a vloží se do Smart kontraktu.
6. Nyní je kontrakt vyslán na blockchain Etherea a čekáme na vytěžení kontraktu.

## Volání metod kontraktu
1. Z MetaMasku získáme **adresu** účtu.
2. Voláme funkci z JavaScriptu, která zavolá metodu kontraktu.
3. V MetaMasku se objeví informace o transakci a je potřeba transakci potvrdit stiskem tlačítka **SUBMIT**.
4. Z účtu se odebere částka nutná pro vytěžení metody kontraktu.
5. Nyní čekáme na vytěžení dané metody. Po vytěžení budou provedeny požadované změny (převod peněz).



