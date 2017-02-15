# Feature Detect Support for Payment Request API

* Show feature detection

# Show a Payment Request Button Only if User Can Make Payments

* Write up example showing use of canMakePayment().

# Recommend a Payment App when User Has No Apps

If you select to pay with TommyPay on this merchant page, it tries to call PaymentRequest.show(), while intercepting the NOT_SUPPORTED_ERR exception. If this payment method is not supported, it redirects to the signup page for TommyPay. This code looks something like this:

<pre>
request.show()
.then(function(paymentResponse) {
    // handle successful payment
})
.catch(function(error) {
    console.log("show() error: " + error);
    if (error.code == DOMException.NOT_SUPPORTED_ERR) {
        window.location.href =
            "https://tommythorsen.github.io/webpayments-demo/payment-apps/tommypay/signup/?redirect_url=" +
            encodeURI(window.location.href);
    }
});
</pre>

Since we pass the url to the current page as redirect_url to the signup page, the signup page is able to redirect back to the merchant upon successful signup, so that the checkout process can continue seamlessly.

# Code Examples from Google Developer Guide

* [PaymentRequest Samples](https://googlechrome.github.io/samples/paymentrequest/)