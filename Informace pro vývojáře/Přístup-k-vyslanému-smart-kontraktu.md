Pro přístup k již vyslanému smart kontraktu budeme potřebovat **adresu**, na které se nachází. Nejdříve potřebujeme vytvořit obraz kontraktu, podobně jako když jsme ho vysílali.<br>
### Vytvoření obrazu kontraktu:
```javascript
contract = web3.eth.contract(abi)
``` 
### Instance kontraktu na zadané adrese:

```javascript
var myContract = contract.at(address)
```
Návratovou hodnotou je **instance** kontraktu na dané adrese.<br>
Pokud máme konkrétní instanci kontraktu, můžeme volat jeho metody.<br>
### Volání metody myMethod kontraktu:
```javascript
myContract.myMethod({from: sender_address}, function(error, result){
        ...
});
```
Tím se asynchonně zavolá metoda kontraktu. Za ```...``` dosaďte, co chcete provést s chybou ```error``` a výsledkem ```result```.