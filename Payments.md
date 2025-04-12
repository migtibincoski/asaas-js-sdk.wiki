## Sumary
- ✅ [Create new payment](#create-new-payment)
- ⚠️ List payments
- ❌ Create new payment with credit card
- ❌ Capture payment with Pre-Authorization
- ❌ Pay a charge with a credit card
- ❌ Retrieve payment billing information
- ❌ Payment viewing information
- ❌ Retrieve a single payment
- ❌ Update existing payment
- ❌ Delete payment
- ❌ Restore removed payment
- ❌ Retrieve status of a payment
- ❌ Refund payment
- ❌ Get digitable bill line
- ❌ Get QR Code for Pix payments
- ❌ Confirm cash receipt
- ❌ Undo cash receipt confirmation
- ❌ Sales simulator
- ❌ Retrieve payment escrow in the Escrow Account
- ❌ Recovering payment limits

> [!NOTE]
> The variable `Asaas` will appear several times. For example: `Asaas.payments.createNewPayment()`. It is defined a few lines above, as follows:
> ```ts
> const Asaas = new AsaasSDK({
>   baseURL: "https://api.example.com", // the base URL of the requests (default: "https://api-sandbox.asaas.com")
>   apiKey: "---------------", // your API key
>   version: "v3", // the API version (default: "v3")
>   debug: true, // (optional) enable error logs (default: false)
> })
> ```

> [!WARNING]
> To set the base URL and version, review the following:
> 
> The default Asaas API URL is: `https://api.asaas.com/v3`. Therefore:
> * **Base URL** is `https://api.asaas.com`
> * **Version** is `v3`.
> 
> **Remember:** Never include a trailing slash ( **/** )!

## Create new payment

According to the Asaas documentation, you can choose between boleto, credit card, Pix or allow the customer to choose the payment method they want.

> [!TIP]
> These guides may be important for you during the integration:
> * [Payments guide](https://docs.asaas.com/docs/payments-overview)
> * [Installment payments guide](https://docs.asaas.com/docs/installment-payments)

To create payments via API, use the following code:

```ts
// ....
Asaas.payments.createNewPayment({

})
```