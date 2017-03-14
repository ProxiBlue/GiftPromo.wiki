# Common Issues

## Gifts are removed from checkout/cart after just been added by a rule:

This seems to happen with some installs, and the reason is usually varied. Sometimes due to module conflicts (check if there are rewrite conflicts with other modules)

The best way to debug this, is by the following process. Please note that this is quite extensive, so you need to be using a debugger (xdebug) with and IDE (PHPStorm or something else that can give you a call-stack to trace back with)

All cart removals go through this event:

https://github.com/ProxiBlue/GiftPromo/blob/master/app/code/community/ProxiBlue/GiftPromo/Model/Sales/Observer.php#L114

You would want to set your break-point on line 117. This is not the actual code that effects the removal of the item. This code is tripped when a delete request has already been issued. It deals with the actual removal.

The plan is to trace back, to where the actual request to remove the item was issues (could be in another module even)

SO, no, with the break-point active, you can use the call-stack to trace back, and find a call to ```->removeItem()``` somewhere along the call-stack.

ALTERNATIVE METHOD.

It is *most* likely the remove request come from within the ```validator``` file. Something in there is tripping a removal. Some condition that is causing a false positive, and telling the code to now remove the gift.

So essentially when the gift is added, the rules validate, then something happens, and the rule is no longer considered as valid, and then trips a removal.

See this file:

https://github.com/ProxiBlue/GiftPromo/blob/master/app/code/community/ProxiBlue/GiftPromo/Model/Promo/Validator.php

Within it look for all lines of code that does :

```->removeItem```

calls.

Place a break-point on each, and find which one is tripping.

From that you can then analyse the code surrounding the trip, and determine what the conditional is failing, why it is causing a delete to trip.

I hope that helps.
