
## Track

You may track any event by calling the `track()` method on the extension. The `track()` method takes one mandatory and two optional arguments. First argument is String type which categorizes your event. This argument is required. You may choose any string you like.

Next two arguments are `properties` and `timestamp`. `properties` is a properties Object which uses String keys and the value may be any basic type (String/Number/int etc). Properties can be used to attach any additional data to the event. 

`timestamp` is in milliseconds since 1970-01-01 00:00:00 GMT and it can be used to mark the time of the event's occurence. The default timestamp is preset to the time of the tracking of the event.


```as3
var type:String = "item_bought";
var properties:Object = {
    item_id: 45
};
var timestamp:Number = (new Date()).time;

Exponea.instance.track(
        type,
        properties,
        timestamp
);
```



## Event Flushing

All tracked events are stored in the internal SQL database. By default, Exponea SDK automagically takes care of flushing events to the Exponea API. This feature can be turned off with method `disableAutomaticFlushing` which takes no arguments. Please be careful with turning automatic flushing off because if you turn it off, you need to manually call flush to flush the tracked events manually everytime there is something to flush.

To disable automatic flushing:

```as3
Exponea.instance.disableAutomaticFlushing();
```

To manually flush events to the API:

```as3
Exponea.instance.flush();
```




## Purchases 

### Payments for Google Play Store

In order to use the automatic payment tracking, the Android SDK needs to know when a purchase flow has finished. After the player goes through the whole purchase process, you will need to call `trackGooglePurchase` to inform the SDK of the purchase.

```as3
var purchase:Purchase = new Purchase()
        .setProductId( "com.distriqt.test.awesomeproduct1" )
        .setPurchaseTime( new Date().time )
        .setPurchaseToken( "XXXXXXAAAAAA" );

Exponea.instance.trackGooglePurchase( purchase );
```


### Virtual Payments 

If you use virtual payments (e.g. purchase with in-game gold, coins, ...) in your project, you can track them with a call to `trackVirtualPayment`.


```as3
var currency:String = "USD";
var amount:int = 100;
var itemName:String = "product name";
var itemType:String = "coins";

Exponea.instance.trackVirtualPayment( currency, amount, itemName, itemType );
```

