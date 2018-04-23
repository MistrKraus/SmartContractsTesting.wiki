# Prerequisities:
* nainstalovaný plugin MetaMask

Plugin MetaMask (nebo prohlížeč Mist) umožní přístup k JavaScriptovému rozhraní Web3.js. <br>
# Konstrukce pro vytvoření instance web3: <br>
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
 <br>
 <br>
 <br>
# Metoda pro získání adresy účtu z MetaMasku: <br>
```
web3.eth.getAccounts(function(error, accounts) {
    ...
    	console.log(accounts[0]);
    	update_current_account(accounts[0]);
});
```
Místo ... doplníme tělo callback metody. Proměnná accounts je pole adres a na indexu accounts[0] se nachází řetězec právě vybrané adresy v MetaMasku.
