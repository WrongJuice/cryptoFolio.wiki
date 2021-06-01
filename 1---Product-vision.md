# Manage your wallet without latency from your Android (apple devices soon) smartphone.

### The problem we solve :

Keeping an eye on your investments everywhere is a necessity if you care at all. In the world of cryptocurrencies, the volatility is so high that you'll spend more time monitoring prices on your phone than on a pc computer.

There are a multitude of applications that already allow you to check the extent of your spot balance, but none of them are fast enough.
It only takes a second for everything to go wrong, how could you trust an application that takes 10 to 30 seconds to tell you the value of your investments ?

### With our application, you can get your wallet balances in less than a second :

* Every app which permit you to manage your portfolio are web app, this decreases the user experience because the stability is not optimal, and the data recovery is too slow.

* Our solution : We have therefore chosen to develop a native application that uses the official Android graphics components.
Finally the language used (Java) allows better performance than a web application.

### With this application, you can get your wallet balances in less than a second :

With our application, you can monitor your investments with widgets directly from the home screen.
This is something that most of the crypto portfolio management applications strangely do not allow.

### We care about the security of your portfolio :

In the current development version of our application, trading functionality is not yet implemented, so you only have to allow "reading" on your trading service api keys.
For this reason we do not require authentication and "trust" the google secure storage system to store your reading api keys.
It is important to know that if your phone is rooted, and you allow a malicious application to get the root permissions, it will potentially be able to recover your keys and read your wallet.
If you are suspicious, you can delete the read key and create a new one.
In any case, the intruder will not be able to withdraw your money with reading keys.

WHEN we decide to implement the functionality to move funds, we will add an authentication method to securely retrieve your keys.