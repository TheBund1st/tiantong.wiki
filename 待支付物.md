待支付物（以下称为`Payable`），是指本次在线支付是为谁发起的。它可能是一笔订单，也可能是一次预约，或是任何需要支付的物品。`Payable`的生命周期不由`Tiantong`管理，因此我们只关心它的标识，在发起在线支付时，`Tiantong`要求输入`Payable`。
```
{
    "payable": {
        "context": "THE_BOOKING_SYSTEM",// 待支付物所处的限界上下文，由`Tiantong`分配一个唯一标识
        "objectId": "135343" // 待支付物在该限界上下文中的唯一标识
    }
}
```  
在线支付成功后，`Tiantong`会发出`OnlinePaymentSucceededEvent`通知`Payable`支付成功。
```
{
    "onlinePaymentId": "128to87asdfy8712",
    "amount": 3.98, //支付金额
    "payable": {
        "context": "THE_BOOKING_SYSTEM",// 待支付物所处的限界上下文，由`Tiantong`分配一个唯一标识。
        "objectId": "135343" // 待支付物在该限界上下文中的唯一标识
    }
}

```
需要注意的是，`Tiantong`允许为同一个`Payable`发起多次在线支付（想象一笔订单分次付款），由于每次在线支付都有唯一的`onlinePaymentId`，因此待支付物可以根据`OnlinePaymentSucceededEvent`中的`onlinePaymentId`来去重。  
