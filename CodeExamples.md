Note: We are planning to migrate these code examples to [MDN pages on Payment Request API](https://developer.mozilla.org/en-US/docs/Web/API/Payment_Request_API).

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

# Check Whether User Can Make Payment Before All Prices Are Known

If the checkout flow needs to know whether `PaymentRequest.canMakePayment()` will return true even before all line items and their prices are known, then you can instantiate `PaymentRequest` with dummy data and pre-query `.canMakePayment()`. If you call `.canMakePayment()` multiple times, keep in mind that the first parameter to the `PaymentRequest` constructor should contain the same method names and data.

```javascript
// The page has loaded. Should the page use PaymentRequest?
// If PaymentRequest fails, should the page fallback to manual
// web form checkout?
const supportedPaymentMethods = ...
let shouldCallPaymentRequest = true;
let fallbackToLegacyOnPaymentRequestFailure = false;
(new PaymentRequest(supportedPaymentMethods,
    {total: {label: 'Stub', amount: {currency: 'USD', value: '0.01'}}})
.canMakePayment()
.then(function(result) {
  shouldCallPaymentRequest = result;
}).catch(function(error) {
  console.log(error);
  // The user may have turned off query ability in their privacy settings.
  // Let's use PaymentRequest by default and fallback to legacy
  // web form based checkout.
  shouldCallPaymentRequest = true;
  fallbackToLegacyOnPaymentRequestFailure = true;
});

// User has clicked on the checkout button. We know
// what's in the cart, but we don't have a `Checkout` object.
function onCheckoutButtonClicked(lineItems) {
  callServerToRetrieveCheckoutDetails(lineItems);
}

// The server has constructed the `Checkout` object. Now we know
// all of the prices and shipping options.
function onServerCheckoutDetailsRetrieved(checkoutObject) {
  if (shouldCallPaymentRequest) {
    const request = new PaymentRequest(supportedPaymentMethods, checkoutObject);
    request.show().then(function(paymentResponse) {
      // Post the results to the server and call `paymeResponse.complete()`.
    }).catch(function(error) {
      console.log(error);
      if (fallbackToLegacyOnPaymentRequestFailure) {
        window.location.href = '/legacy-web-form-checkout';
      } else {
        showCheckoutErrorToUser();
      }
    });
  } else {
    window.location.href = '/legacy-web-form-checkout';
  }
}
```

# Show Additional User Interface After Successful Payment

If the merchant desires to collect additional information not part of the API (e.g., additional delivery instructions), the merchant can show a page with additional `<input type="text">` fields after the checkout. 

```javascript
request.show()
.then(function(paymentResponse) {
    // Process payment here.
    // Close the UI:
    paymentResponse.complete('success').then(function() {
        // Request additional shipping address details.
        const additionalDetailsContainer = document.getElementById('additional-details-container');
        additionalDetailsContainer.style.display = 'block';
        window.scrollto(additionalDetailsContainer.getBoundingClientRect().x, 0);
    }).catch(function(error) {
        // Handle error.
    });
})
.catch(function(error) {
    // Handle error.
});
```

# Pre-authorize Transaction

Some use cases (e.g., paying for fuel at a service station) involve pre-authorization of payment. One way to do this is through a Payment Handler (see the [Payment Handler API](https://w3c.github.io/payment-handler/)). At time of writing, that specification includes a `CanMakePayment` that a Payment Handler could make use of to return authorization status. Merchant code would look like this:

```javascript
let paymentRequest = new PaymentRequest(
    [{supportedMethods: 'https://example.com/preauth'}], ...);
// Send `CanMakePayment` event to the payment handler.
paymentRequest.canMakePayment()
    .then(function(res) {
      if (res) {
       // The payment handler has pre-authorized a transaction
       // with some static amount, e.g., USD $1.00.
      } else {
        // Pre-authorization failed or payment handler not installed.
      }
    })
    .catch(function(ex1) {
      // Unexpected error occurred.
    })
;
```

The payment handler would include the following code:

```javascript
self.addEventListener('canmakepayment', function(evt) {
  // Pre-authorize here.
  let preAuthSuccess = ...;
  evt.respondWith(preAuthSuccess);
});
```

This payment handler would need to live in a service worker at `https://example.com/preauth` scope.

# Code Examples from Google Developer Guide

* [PaymentRequest Samples](https://googlechrome.github.io/samples/paymentrequest/)
* [Google PaymentRequest codelab](https://g.co/PaymentRequestCodeLab)

# More Code Examples

* Ecommerce website demo and source code [VeggieShop](https://github.com/pjbazin/wpwg-demo)
* Web Payment App demo and source code [WhiteCollar](https://github.com/pjbazin/wpwg-demo/tree/master/WhiteCollar)
