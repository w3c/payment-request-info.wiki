# General Questions

##What is the purpose of the Payment Request API?

The Payment Request API (and supporting APIs) enable merchants to create streamlined checkout experiences. Rather than retyping shipping addresses, contact information, payment credentials, and other information again and again across the Web, users can store and reuse information and more quickly and accurately complete online transactions.

##In one sentence, how does it work?

Payment Request API enables a user to complete a transaction more easily by reusing information stored in the browser or third party payment apps.

##In a few more words, how does it work?

* When the user presses a button on a checkout page that is connected to the API, the merchant uses the API to  request payment. The merchant provides information about price, currency, and a list of accepted payment methods. The merchant can also request that the browser create a streamlined user interface to collect shipping address, contact information, and a small number of additional items from the user.
* The browser determines which of the user's "payment apps" it knows about support the merchants accepted payment methods. The browser displays those matching payment apps to the user. If the merchant has asked the browser to help collect a shipping address or other data, the browser presents stored data for user selection (or prompts the user to enter new data).
* The user selects a payment app to pay. The payment app may involve further user interaction (e.g., to authenticate). Upon completion, the payment app returns data through the API back to the merchant.

# User Experience Questions

##What does the button look like that merchants will use with this API?

There is no requirement to use a particular button; the API may be used one or more times on a checkout page with different payment methods and different buttons.

W3C may provide a recognizable button so that on sites across the Web, users can predict the user experience they will have when they choose that button.

##What is the impact on other buttons one typically sees on a checkout page?

Merchants have the flexibility to use the API in a number of ways. 

Some merchants may wish to replace a set of existing buttons (for different payment methods) with a single "Buy" button. With the API, pushing a single "Buy" button causes the browser to display only those payment apps that can be used with the merchants list of accepted payment methods. 

Other merchants may wish to mix existing buttons with a new button for Payment Request API.


# Merchant Questions

# Developer Questions

## How do I built a checkout experience that works even if not all browsers support the API at this time?

## How do I use coupon codes with PR API?

A. @@

