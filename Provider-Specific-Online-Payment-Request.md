在请求在线支付时，部分支付供应商会有特别的数据要求。  
例如在请求微信小程序支付时，微信支付API会要求提供`openid`，而在微信扫码支付时，微信支付API会要求提供`product_id`，见[文档](https://pay.weixin.qq.com/wiki/doc/api/wxa/wxa_api.php?chapter=9_1)。
当支付供应商的服务端成功响应在线支付请求后，也会返回一些特别的数据，以便`User Agent`跳转到支付UI。  
例如微信扫码支付时，微信支付API会返回`code_url `

`Tiantong`提供了`ProviderSpecificOnlinePaymentRequest`和`ProviderSpecificOnlinePaymentUserAgentResponse`对以上两种情况提供抽象

接入新的支付供应商或已有供应商的新支付方法，可以实现`ProviderSpecificOnlinePaymentRequest`以便在`Tiantong`在处理`RequestOnlinePaymentCommand`时可以正确识别这些特定信息。
```
@Data
public class AnotherPaySpecificOnlinePaymentRequest implements ProviderSpecificOnlinePaymentRequest {
    private String anotherMemberId;
} 
```