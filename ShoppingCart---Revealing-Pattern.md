shoppingCart.js - Variante A (vereinfacht)
```
const ShoppingCart = () => {
	const validate = (creditCard, callback) => { ... };
	const processPayment = (creditCard, callback) => { ... };
	const notifySalesTeam = callback => { ... };
	const checkout = (creditCard, callback) => { ... });

    return checkout;
};

module.exports = new ShoppingCart();
```

shoppingCart.js - Variante B (vereinfacht)
```
const ShoppingCart = () => {
	const validate = (creditCard, callback) => { ... };
	const processPayment = (creditCard, callback) => { ... };
	const notifySalesTeam = callback => { ... };
	const checkout = (creditCard, callback) => { ... });
	
    return { checkout: checkout };
};

module.exports = new ShoppingCart();
```

demoshopping.js
```
const shoppingCart = require('./shoppingCart');
const log = require('bylog').create('logger', {
	stdout: true,
});

shoppingCart.checkout('1234-1234-1234-1234', result => {
	log.info(result);
});
```

In zeile 1 von demoshopping.js

```
const shoppingCart = require('./shoppingCart');
```

wird in beiden varianten der Konstructor der am Ende von shoppingCart.js steht aufgerufen.

In Variante A liefert der Konstruktor nur die function checkout retour.

```
return checkout;
```

folglich wird der variable shoppingCart in demoshopping.js diese function zugewiesen.
Der faelschliche Versuch checkout von shoppingCart in demoshopping.js Zeile 6 aufzurufen schlaegt daher fehl.

```
shoppingCart.checkout('1234-1234-1234-1234', result => {
    log.info(result);
});
```

Dies wuerde funktionieren wenn man den Aufruf entsprechend aendert.
```
shoppingCart('1234-1234-1234-1234', result => {
    log.info(result);
});
```

Klarerweise waehre der Variablenname shoppingCart jetzt unguenstig gewaehlt, das es sich nicht mehr einfach um das shoppingCart handelt sondern nur um die function checkout. Also sollte die Variable shoppingCart in checkout umbenannt werden.

In Variante B liefert der Konstruktor ein neues Objekt retour. Dieses Objekt hat eine Property checkout die auf die methode checkout von ShoppingCart verweist.

```
return { checkout: checkout };
```

Jetzt kann der Aufruf von checkout der Variable shoppingCart in demoshopping.js korrekt ausgefuehrt werden, da shoppingCart in Zeile 1 von demoshopping.js jetzt keine einfache function mehr zurueckgeliefert bekommt sondern ein Objekt mit einer Property checkout die eine function ist (bzw. auf eine function verweist).