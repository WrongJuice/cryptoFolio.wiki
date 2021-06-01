#### **Functional Context**

Binance spot portfolio management application. This application allows you to view the balance of your Binance spot portfolio in real time on the application but also on an Android widget.

#### **Developper**

*Alfred Gaillard* ([contact@alfred-gaillard.fr](mailto:contact@alfred-gaillard.fr)).

#### **Standards**

* **Languages used** : English for everything except for project management.
* **Naming Convention** : https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html && https://source.android.com/setup/contribute/code-style#follow-field-naming-conventions.
* **Git** : Commit on master and use branches if necessary.
* **Devices** : Android smartphones.
* **Api used** : Api 23 -> 30 to get more than 80% of devices.

#### **Libs used**

* **Volley** : I used Volley lib to construct the client request for nomics api. I will soon use it for my new Binance client.

* **Binance Java api client** : I used this client to communicate with the Binance rest api.
It was a mistake, this client has no documentation, cause problems (see known bugs part) and his very ilogical in his way to "work" (you get the double result in String, you can't get the price of your balances directly in BTC, EUR or USD, the request are synchronous...).
The Maven repository hasn't been created ever so I compiled myself the lib and it will be outdated when a new update will come.
The lib is linked with gradle like this :  
`implementation files('./libs/binance-api-client-1.0.1.jar')`  
Client github link : https://github.com/binance-exchange/binance-java-api

Future solution : I will recode a Binance client with all the queries I might need from the rest api.

#### **APIs used**

* Binance api : Indirectly, I used Binance api by using his client to get the balances of my different currencies.
* Nomics api : I used this api to get the current price of each currencies I own and informations about them. Thank to this api, I can now convert my total binance wallet into any common currencies very easly. Since I can get many informations with that api, there will be many improvements soon.

#### **Get Started**

* First of all, clone the project into a directory of your choice :  
`git clone https://forge.iut-larochelle.fr/agaill01/cryptowallet/-/wikis/Project-overview/edit`  
or  
`git clone git@forge.iut-larochelle.fr:agaill01/cryptowallet.git` if you have registred ssh key.

* Then load the project into Android Studio, and run it on an emulator or directly on your own phone.

#### **Known bugs**
- Binance client can cause unknown host exception about the binance api himself...
I will recode myself the binance api client as soon as possible.

#### **Devices used for testing**

##### **Emulators :**

* Pixel 3a XL api 23 & 30 (400Dp)
* Pixel a3 api 23 & 30 (440Dp)
* Pixel XL api 23 & 30 (560Dp)
* Nexus 5X api 23 & 30 (420Dp)

##### **Real device**

* OnePlus 7T 256GB with Android 10 and 411dp screen