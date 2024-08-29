###  How we could refactor KDF errors
(inspired by [meteroid project](https://github.com/meteroid-oss/meteroid))


Today in the KDF codebase we have too many errors, which apparently are created without a single strategy.<br>
Many error enums contain same duplicate option (example CoinFindError).<br>
Number of error enums itself is too big.
In most cases we do not use error enum options in code (for e.g. in match) and just convert them to upper error enums - we have a lot of code just to convert errors like this:
```
impl From<PaymentStatusErr> for ValidatePaymentError {
    fn from(err: PaymentStatusErr) -> Self {
        match err {
            PaymentStatusErr::Transport(e) => Self::Transport(e),
            PaymentStatusErr::ABIError(e) | PaymentStatusErr::Internal(e) => Self::InternalError(e),
            PaymentStatusErr::InvalidData(e) => Self::InvalidData(e),
        }
    }
}
```
I think PaymentStatusErr was added when status_and_htlc_params_from_tx_data() function was created but do we need to make a new error when some new function or struct with methods are added? This leads to too many errors and duplications and a lot of conversion code.
Instead of a single-use 'PaymentStatusErr' we can have a more generalised error like 'SwapDataError' for many use cases.
Instead of mapping each PaymentStatusErr options to ValidatePaymentError options we could do use a lower error as an upper error option, like this:
```
enum ValidatePaymentError {
    #[from_stringify("SwapDataError")]
    SwapDataError(String),
}
```

Basically, let us define an error hierarchy with general errors and try to use them as-is or extend them, instead of creating each time a new error enum type.<br>
Here is a possible hierarchy:
![KDF Errors](https://github.com/dimxy/images#:~:text=kdf%2Derrors.drawio.png)


### Other suggestions
Follow naming conventions: 
* we have both '..Error' and '..Err' ending (like 'WithdrawError' and 'PaymentStatusErr'). Let's always use '..Error'
* let's use 'RpcError' (or 'ApiError') in top-level errors returned by rpc implementation functions. I think ApiError is better because we have rpc errors when interacting with electrum  



