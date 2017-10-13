Idev_OneStepCheckout rewrites ```Mage_Sales_Model_Quote```, and so does GiftPromo

To make compatible, the ```_afterLoad()``` method in ```ProxiBlue_GiftPromo_Model_Sales_Quote``` need to be adjusted to be as follows:

```
/**
     * Trigger collect totals after loading, if required
     *
     * @return Mage_Sales_Model_Quote
     */
    protected function _afterLoad()
    {
        /**
         * Brought in from Idev_OneStepCheckout_Model_Sales_Quote
         * Idev _afterSave calls parent::_afterLoad, which is usually ok, but that invokes Mage_Sales_Model_Quote::_afterLoad
         * which is what Giftpromo explicitly needs to avoid, as it will cause a loop
         *
         * So we still extend the Idev module (for other methods there, but skip over to the abstract _afterLoad here, but incorporate
         * the Idev code here so it is not lost)
         *
         *
         * patch for magento issue #26145
         */
        if (!$this->getTotalsCollectedFlag()) {
            $items = $this->getAllItems();

            foreach($items as $item){
                $item->setData('calculation_price', null);
                $item->setData('original_price', null);
            }
        }

        // collect totals and save me, if required
        if (1 == $this->getData('trigger_recollect')
            && !Mage::getSingleton('checkout/session')->getSkipTriggerCollect()
        ) {
            $this->_preventSaving = true;
            $this->collectTotals()->save();
        }
        Mage::getSingleton('checkout/session')->setSkipTriggerCollect(false);

        return Mage_Core_Model_Abstract::_afterLoad();
    }
```

The class is adjusted to extend Idev code: ```class ProxiBlue_GiftPromo_Model_Sales_Quote extends Idev_OneStepCheckout_Model_Sales_Quote```