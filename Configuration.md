## Core

Bootstraping of the library is done through the [`init`](https://github.com/Jaspero/crypto-checkout/blob/master/src/core.ts) method.

```ts
init(coins: Coin[], service?: CryptoService): JpCrypto
```

- `coins` - Here is where you would define the coins you want to make available for checkout. 
The library ships with [`btc`](https://github.com/Jaspero/crypto-checkout/blob/master/src/coins/btc.ts), [`bsv`](https://github.com/Jaspero/crypto-checkout/blob/master/src/coins/bsv.ts), [`bch`](https://github.com/Jaspero/crypto-checkout/blob/master/src/coins/bch.ts), [`eth`](https://github.com/Jaspero/crypto-checkout/blob/master/src/coins/eth.ts), [`ltc`](https://github.com/Jaspero/crypto-checkout/blob/master/src/coins/ltc.ts) and [`xmr`](https://github.com/Jaspero/crypto-checkout/blob/master/src/coins/xmr.ts).
To use a different coin you would need to extend the [`Coin`](https://github.com/Jaspero/crypto-checkout/blob/master/src/types/coin.class.ts) class.
- `service` - This is the service that will be used for retrieving the rate and optionally verifying payment. Crypto Checkout includes the [`CoincapService`](https://github.com/Jaspero/crypto-checkout/blob/master/src/services/coincap.service.ts) and uses it by default. [CoinCap](https://docs.coincap.io/#9d1f0874-aa46-420c-9091-8bf9859c0743) is a great open source API, but you can use your own service by extending the [`CryptoService`](https://github.com/Jaspero/crypto-checkout/blob/master/src/types/crypto.service.ts).

```ts
core.open(config: JpCryptoConfig): CryptoCheckout
```

This method is used for creating the [`crypto-checkout`](https://github.com/Jaspero/crypto-checkout/blob/master/src/elements/crypto-checkout.ts) element. 

|Property|Type|Required|Description|
|----|----|----|----|
|value|number|true|The required amount in USD|
|message|string|false|A custom message appended to the qr code. It's optional but highly recommended.|
|coin|string|false|If provided the first step of the flow (where you select a coin) is skipped and instead it goes directly to the specified coin|
|lockCoin|boolean|false|Disables the option to switch coins (it's used in combination with `coin`)
|target|HTMLElement|false|When specified instead of showing in a dialog the checkout is appended to the target element|
|instructionsTemplate|string|false|An HTML string that's shown at the top of the payment page|
|paidTemplate|string|false|An HTML string that's shown after payment|
|closeOnEscape|boolean|false|Should hitting the escape key close the dialog (only relevant in dialog mode)|