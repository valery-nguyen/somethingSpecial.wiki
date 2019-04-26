# Frontend Routes
### Our components are organized as follows: <br/> 
* `Root` <br/> 
  * `App`<br/>
    * `Header`<br/>
    * (main component goes here)<br/>
    * `Header`<br/>
    * `Header`<br/>
    * `Header`<br/>
    * `NavBar`<br/>
    * (main component goes here)<br/>
    * `Footer`<br/>
### The following routes, defined in App, will render components between NavBar and Footer.<br/>
* `/`<br/>
  * `Splash`<br/>
* `/login`<br/>
  * `SessionForm`<br/>
* `/signup`<br/>
  * `SessionForm`<br/>
* `/home`<br/>
  * `ProductIndex`<br/>
    * `ProductIndexItem`<br/>
* `/users/:userId`<br/>
  * `ProfileComponent`<br/>
  * `CartIndex`<br/>
    * `ProductIndexItem`<br/>
* `/products/new`<br/>
  * `ProductForm`<br/>
* `/products/:productId`<br/>
  * `ProductShow`<br/>
* `/products/:productId/edit`<br/>
  * `ProductForm`<br/>