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
  * `ProductsIndex`<br/>
* `/product/:productTitle`<br/>
  * `ProductShow`<br/>
* `/checkout/cart`<br/>
  * `Cart`<br/>
* `/search`<br/>
  * `ProductSearch`<br/>
* `/category/:categoryName`<br/>
  * `Category`<br/>
* `/orders`<br/>
  * `OrderHistory`<br/>
* `/account`<br/>
  * `AccountInformations`<br/>
* `/wishes`<br/>
  * `Wishes`<br/>
* `/product/:productTitle/review`<br/>
  * `ReviewForm`<br/>
* `/construction`<br/>
  * `UnderConstruction`<br/>
* `/`<br/>
  * `ProductsIndex`<br/>