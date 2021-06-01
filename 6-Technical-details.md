In order, to make the request you first need to use 

## Using the Binance api java client 
* Once the client is successfully linked to your project, you need to create an instance of it :  
`BinanceApiClientFactory factory = BinanceApiClientFactory.newInstance("API-KEY", "SECRET");
BinanceApiRestClient client = factory.newRestClient();`  

**These requests are synchronous, start them into a new thread or an AsyncTask (but this one is deprecated)**
* If you want to test the connectivity with Binance network, ping it with :  
`client.ping();`  
* To get the account balances :  
`Account account = client.getAccount();  
System.out.println(account.getBalances());`  
* To get a specific money balance :  
`System.out.println(account.getAssetBalance("ETH").getFree());`  

## Using the Nomics REST api
* In order to use the Nomics REST api I created a Nomcis service which contains himself `private static class`s which extends Request<T> where T is the type of response.  

Example :  

* The private static class declaration :  
`private static class CryptoInfoRequest extends Request<List<CurrencyBalance>>`  

* The overrided method which I use to personalize the response :  
`@Override
        protected Response<List<CurrencyBalance>> parseNetworkResponse(NetworkResponse response)`

Next, this request needs to be executed like a normal http request in Java, to do this I use a public method like this :  
```
public static void getCryptoInfos(Map<String, Double> balances , String endAsset,
                                      Response.Listener<List<CurrencyBalance>> responseListener) {

        CryptoInfoRequest cryptoInfoRequest =
                new CryptoInfoRequest(balances, endAsset, responseListener);

        RequestQueue requestQueue = Volley.newRequestQueue(ApplicationService.getAppContext());
        requestQueue.add(cryptoInfoRequest);

}  
```
---

* The binance request is launched on another thread to not block the ui thread because it is synchronous. The Nomics request are done asynchronously so it not needed.

---

* The real time management can be done easly with a thread launched into a thread

Here is an example :  

```
Runnable task = () -> {
                while (true) {
                    try {
                        TimeUnit.SECONDS.sleep(35);
                    } catch (InterruptedException e) {
                        e.printStackTrace();
                    }
                    binanceService.getBalance(currencies.get(currenceySelector.getSelectedItemPosition()));
                    UpdateUi.setSelectedConvertCurrency(currencies.get(currenceySelector.getSelectedItemPosition()));
                }
};

ApplicationService.setRefreshThread(new Thread(task));
ApplicationService.getRefreshThread().start();
```
Here is an example where I wait 35 seconds before refresh my request with Binance api client.
I also use a specific object to update UI to separate the ui and the request code.

---

### Rfresh the widget :

First thing you need to do is create a view into your widget which will be charged of refresh if it is clicked.
Next create an intent which will have a refresh action role, and eventually put an extra string where you put the id of the specific widget if you want to refresh only the widget you clicked :   

```
Intent refreshIntent = new Intent(context, WalletBalancesWidget.class);
refreshIntent.setAction(WalletBalancesWidget.REFRESH_WIDGET_ACTION);
refreshIntent.putExtra(AppWidgetManager.EXTRA_APPWIDGET_ID, appWidgetId);
refreshIntent.setData(Uri.parse(refreshIntent.toUri(Intent.URI_INTENT_SCHEME)));
PendingIntent refreshPendingIntent = PendingIntent.getBroadcast(context, 0, refreshIntent, PendingIntent.FLAG_UPDATE_CURRENT);
rv.setOnClickPendingIntent(R.id.refresh_button, refreshPendingIntent);
```

Finally, into your overrided method `onReceive` just get check the action is equal to `"REFRESH_WIDGET_ACTION"` with `intent.getAction()` and put the normal code to used to define values on yours views.  
Here is my code to inspire you :  
```
RemoteViews rv = new RemoteViews(context.getPackageName(), R.layout.wallet_balances_widget);  
rv.setTextViewText(R.id.total_wallet, new DecimalFormat("#.##").format(totalBalance));  
rv.setTextViewText(R.id.unit_total_wallet, Currency.valueOf(UpdateUi.getSelectedConvertCurrency()).getSymbol());  
rv.setTextViewText(R.id.last_update_title, new SimpleDateFormat("HH:mm:ss", Locale.getDefault()).format(System.currentTimeMillis()));  
ComponentName cn = new ComponentName(context, WalletBalancesWidget.class);  
AppWidgetManager.getInstance(context).updateAppWidget(cn, rv);
```