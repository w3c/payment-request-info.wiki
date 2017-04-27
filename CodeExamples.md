# Feature Detect Support for Payment Request API

If the user's browser supports PaymentRequest, the merchant page updates the checkout button to use PaymentRequest instead of using legacy web forms.

```javascript
const checkoutButton = document.getElementById('checkout-button');
if (window.PaymentRequest) {
  let request = new PaymentRequest(buildSupportedPaymentMethodNames(),
      buildShoppingCartDetails());
  checkoutButton.addEventListener('click', function() {
    request.show().then(function(paymentResponse) {
      // Handle successful payment
    }).catch(function(error) {
      // Handle cancelled or failed payment. For example, redirect to
      // the legacy web form checkout:
      window.location.href = '/legacy-web-form-checkout';
    });
    // Every click on the checkout button should use a new instance of
    // PaymentRequest object, because PaymentRequest.show() can be
    // called only once per instance.
    request = new PaymentRequest(buildSupportedPaymentMethodNames(),
        buildShoppingCartDetails());
  });
}
```

# Customize the Payment Request Button Depending on Whether User Can Make Payments

Depending on whether the user can make a fast payment or needs to add payment credentials first, the title of the checkout button changes between "Fast Checkout with W3C" and "Setup W3C Checkout". In both cases, the checkout button calls PaymentRequest.show().

```javascript
const checkoutButton = document.getElementById('checkout-button');
checkoutButton.innerText = "Loading...";
if (window.PaymentRequest) {
  let request = new PaymentRequest(buildSupportedPaymentMethodNames(),
      buildShoppingCartDetails());
  request.canMakePayment().then(function(canMakeAFastPayment) {
    if (canMakeAFastPayment) {
      checkoutButton.innerText = "Fast Checkout with W3C";
    } else {
      checkoutButton.innerText = "Setup W3C Checkout";
    }
  }).catch(function(error) {
    // The user may have turned off the querying functionality in their
    // privacy settings. The website does not know whether they can make
    // a fast payment, so pick a generic title.
    checkoutButton.innerText = "Checkout with W3C";
  });
}
```

# Recommend a Payment App when User Has No Apps

If you select to pay with TommyPay on this merchant page, it tries to call PaymentRequest.show(), while intercepting the NOT_SUPPORTED_ERR exception. If this payment method is not supported, it redirects to the signup page for TommyPay. This code looks something like this:

```javascript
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
```

Since we pass the url to the current page as redirect_url to the signup page, the signup page is able to redirect back to the merchant upon successful signup, so that the checkout process can continue seamlessly.

# Code Examples from Google Developer Guide

* [PaymentRequest Samples](https://googlechrome.github.io/samples/paymentrequest/)