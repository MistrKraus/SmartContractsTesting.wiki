Prerequisities:
* Máme napsaný smart kontrakt v jazyce Solidity
Kroky pro vyslání kontraktu jsou:
1. Vytvoření smart kontraktu <br>
1.1. Získání ABI (Application binary interface) a bytecode kontraktu<br>
* Otevřeme stránku https://remix.ethereum.org/ - oficiální stránka Etherea pro vyvíjení, testování a vysílání smart kontraktů. Nabízí přístup jak k oficiálnímu blockchainu Etherea, tak k několika blockchainům určeným k testování. 
* Importujeme svůj smart kontrakt a klikneme vpravo pod záložkou Compile na tlačítko Start to compile.
* Klikneme na Details a otevře se okno s informacemi o kontraktu. Nás zajímají části ABI a v BYTECODE dlouhý řetězec pod klíčem "object". V sekci WEB3DEPLOY je ukázkový kód pro vyslání vašeho konkrétního smart kontraktu

1.2. Vytvoření kontraktu v JavaScriptu
* Nejdříve vytvoříme kontrakt pomocí web3.eth.contract: <br>
```var myContract = web3.eth.contract(abi);```
abi kontraktu jsme získali z remix.ethereum.org a dosadíme ho do funkce jako parametr

2. Vyslání smart kontraktu<br>
Nyní máme nahraný a uložený kontrakt a můžeme vyslat jeho instanci na Ethereum pomocí myContract.new.
myContract.new
