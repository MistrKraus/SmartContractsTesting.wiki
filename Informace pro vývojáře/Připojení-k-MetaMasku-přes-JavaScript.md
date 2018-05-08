## Předpoklady:
* nainstalovaný plugin MetaMask

Plugin MetaMask (nebo prohlížeč Mist) umožní přístup k JavaScriptovému rozhraní Web3.js a to nám umožní manipulovat s kontrakty atd. <br>
## Konstrukce pro vytvoření instance web3: <br>
```javascript
    window.addEventListener('load', function() {

        if(typeof web3 !== 'undefined') {
            web3 = new Web3(web3.currentProvider);  //kontroluje, jestli uz metamask nastavil providera
    
        } else {
            web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));
        }
        if(!web3.isConnected()) {
            console.error("Not connected");
        }
    })
```


## Funkce pro získání adresy účtu z MetaMasku: <br>
Voláním asynchronní funkce `web3.eth.getAccounts` získáme přístup k uloženým adresám v MetaMasku a v callbacku této funkce někam právě zvolenou adresu uložíme.
```javascript
web3.eth.getAccounts(function(error, accounts) {
    ...
});
```
Místo ```...``` doplníme tělo callback metody. Proměnná accounts je pole adres a na indexu `accounts[0]` se nachází řetězec právě vybrané adresy v MetaMasku.


