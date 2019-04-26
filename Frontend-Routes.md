# Frontend Routes
### Our components are organized as follows: <br/> 
* `Root` <br/> 
  * `App`<br/>
    * `Header`<br/>
    * (main component goes here)<br/>
    * `Footer`<br/>
    * `SessionPanel`<br/>
    * `CartPanel`<br/>
    * `ShipPanel`<br/>
### The following routes, defined in App, will render components between Header and Footer.<br/>
* `/products`<br/>
  * `ProductsIndexContainer`<br/>
* `/product/:productTitle`<br/>
  * `ProductShowContainer`<br/>
* `/checkout/cart`<br/>
  * `Cart`<br/>
* `/search`<br/>
  * `ProductSearchContainer`<br/>
* `/category/:categoryName`<br/>
  * `CategoryContainer`<br/>
* `/orders`<br/>
  * `OrderHistoryContainer`<br/>
* `/account`<br/>
  * `AccountInformations`<br/>
* `/wishes`<br/>
  * `Wishes`<br/>
* `/product/:productTitle/review`<br/>
  * `ReviewForm`<br/>
* `/construction`<br/>
  * `UnderConstruction`<br/>
* `/`<br/>
  * `ProductsIndexContainer`<br/>