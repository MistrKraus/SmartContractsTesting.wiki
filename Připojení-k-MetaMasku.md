Plugin MetaMask nebo prohlížeč Mist umožní používat Web3.js funkce v JavaScriptu. <br>
Vytvoření proměnné web3: <br>
`var Web3 = require('web3');` <br>
`var web3 = new Web3();` <br>
Proměnná pro získání právě vybraného účtu v MetaMasku: <br>
`web3.eth.accounts[0]` <br>
Účet, který je zrovna v MetaMasku vybraný je vždy na pozici [0]