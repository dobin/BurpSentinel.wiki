# How to use BurpSentinel


## Send a request to BurpSentinel

Select a HTTP request which you want to attack.

This request should:
* have attackable parameters
* be idempotent (sending it multiple times should have the same result)

Send to Sentinel:
[[pictures/howto-1.png]]

Result: The request is sent to Sentinel:

[[pictures/sentinel-tut-result1.png]]


The Sentinel windows is split into three panels:
* Top: All requests which have been sent to Sentinel
* Left: The original request (which has been sent to Sentinel), and possible attack options
* Right: The performed attacks (and their HTTP responses)

[[pictures/sentinel-tut-overview.png]]

## Attack the request

Click on the parameter which should be attacked. 

It is possible to attack:
* GET parameter
* POST parameter
* Cookies
* PATH elements

[[pictures/sentinel-tut-attackrequest.png]]


When the attack is finished, we have a list of HTTP requests which have been sent by the attack. Select each of the attack to see the corresponding HTTP request and response.

First attack request:
[[pictures/sentinel-tut-attack1.png]]

Second attack request:
[[pictures/sentinel-tut-attack2.png]]

Now there are a lot of HTTP requests and responses, but how to identify vulnerabilities? 


## Attack: Original

## Attack: XSS

The XSS attacks will send typical XSS injections, like:
* <p>"
* '"[space]=

It will also prepend an unique identifier, like this:
* Xss[a-Z][a-Z]

And append it to the original request, like this:
* OriginalTextXssaf<p>"

Sentinel will automatically detect if the unique identifier is appearing in the HTTP response (e.g. "Xssag"). It will also identify if a specific attack resulted in an XSS:
* Attack: Xss%3Cp%3E%22
* Detect: Xss<p>"

In the following screenshot, I attacked an application vulnerable to reflected XSS:

[[pictures/sentinel-tut-attack-xss-1.png]]

With the arrow up/down buttons, its possible to iterate through all occurences of the unique identifier in the selected HTTP response.

Additionally, it is also possible to just see the difference between the original- and attack request (unified diff):

[[pictures/sentinel-tut-attack-xss-2.png]]


