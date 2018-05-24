Nyní máme napsaný smart kontrakt v jazyce Solidity a chceme ho vyslat na blockchain.<br><br>
**Kroky pro vyslání kontraktu jsou:**<br>
*  Vytvoření smart kontraktu <br>
    *  Získání **ABI** (Application binary interface) a **bytecode** kontraktu<br>
        *  Otevřeme stránku https://remix.ethereum.org/ - oficiální stránka Etherea pro vyvíjení, testování a vysílání smart kontraktů. Nabízí přístup jak k oficiálnímu blockchainu Etherea, tak k několika blockchainům určeným k testování. <br>
        *  Importujeme svůj smart kontrakt a klikneme vpravo pod záložkou **Compile** na tlačítko **Start to compile**.<br>
        *  Klikneme na **Details** a otevře se okno s informacemi o kontraktu. Nás zajímají části **ABI** a v BYTECODE dlouhý řetězec pod klíčem "**object**", tak si je někam uložíme. V sekci WEB3DEPLOY je ukázkový kód pro vyslání vašeho konkrétního smart kontraktu.<br>
    *  Vytvoření kontraktu v JavaScriptu.  <br>
        *  Nejdříve vytvoříme kontrakt pomocí: <br>
``` var myContract = web3.eth.contract(abi);```<br>
abi kontraktu jsme získali z remix.ethereum.org a dosadíme ho do funkce jako parametr<br>

*  Vyslání smart kontraktu<br>
Nyní máme nahraný a uložený kontrakt a můžeme vyslat jeho instanci na Ethereum pomocí myContract.new.<br>
```JavaScript

myContract.new(p1,...,pn,
		{
			from: sender_address, 
			data: bytecode, 
			gas: '4200000',
			value: value_in_wei
		}, function (e, contract){
			console.log(e, contract);
			if (typeof contract.address !== 'undefined') {
				console.log('Contract mined! address: ' + contract.address + ' transactionHash: ' + contract.transactionHash);
			}
		});
```
<br>

* Konstrukce ```p1,...,pn``` značí parametry pro konstruktor kontraktu. <br>
* Místo ```sender_address``` doplníme adresu , která je právě v MetaMasku.  <br>
* Za ```bytecode``` dosadíme velmi dlouhý řetězec, který jsme získali v 1.1.3. (BYTECODE->"object"). <br>
* ```value_in_wei``` představuje množství peněz, které vložíme do kontraktu v jednotkách wei (1 eth = 1000000000000000000 wei = 10<sup>18</sup> wei). <br>
* Po úspěšném či neúspěšném vyslání kontraktu tento kód vypíše do konzole informace o kontraktu nebo o chybě, pokud nastala.
* ```gas``` představuje limit paliva (peníze), které může kontrakt při běhu spotřebovat. Většinou se nastavuje na  velkou částku, aby nepřestal v průběhu pracovat.
