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

### XSS: Attack methodology 

The XSS attacks will send typical XSS injections, like:
* `<p>"`
* `'"[space]=`

It will also prepend an unique identifier, like this:
* `Xss[a-Z][a-Z]`

And append it to the original request, like this:
* `OriginalTextXssaf<p>"`

Sentinel will automatically detect if the unique identifier is appearing in the HTTP response (e.g. `Xssag`). It will also identify if a specific attack resulted in an XSS:
* Attack: `Xss%3Cp%3E%22`
* Detect: `Xss<p>"`

### XSS: Attack examples

In the following screenshot, I attacked an application vulnerable to reflected XSS:

[[pictures/sentinel-tut-attack-xss-1.png]]

With the arrow up/down buttons, its possible to iterate through all occurences of the unique identifier in the selected HTTP response.

Additionally, it is also possible to just see the difference between the original- and attack request (unified diff):

[[pictures/sentinel-tut-attack-xss-2.png]]

### XSS: analysis methodology

For XSS vulnerabilities, we want to identify all occurrences of unencoded characters. 

Sentinel will detect:
* instances of the unique identifier
* decoded instances of input attack parameter
* different amounts of HTML syntax errors (see [blog entry](https://dobin.github.io/2015/05/24/More-XSS-Updates-Analyzer.html) for more information)

### XSS: What to look for

Therefore, the result column is a good indicator for vulnerabilities. If the HTTP responses have a vastly different size and number of tags, its probably the application generating an error. 

[[pictures/sentinel-tut-attack-xss-3.png]]

## SQL Injections

### SQL1: Non-blind SQL injection

#### SQL1: Attack methodology

If the applications generates a SQL error, Sentinel will automatically detect this (it has a big [sql error string list](https://github.com/dobin/BurpSentinel/blob/master/src/resources/categories/sqlerrors.txt)).

#### SQL1: Example

[[pictures/sentinel-tut-attack-sql-1.png]]

The BREAK request already made the web application to generate an SQL error message. 

#### SQL1: What to look for

If an SQL error message is identified in the HTTP response, Sentinel will notify the user in the Result and Info column. 


### SQL2: Half-blind XSS

#### SQL2: Attack methodology

Sentinel will send:
* `o'BREAK"riginal`
* `o' || 'riginal`
* `o' + 'riginal`
* `o' 'riginal`

See my presentation at BsidesVienna 2014 for details: [Semi Automated Pentesting with BurpSentinel](https://bsidesvienna.at/slides/2014/sentinel_semi_automated_web_application_testing.pdf)

#### SQL2: Example

We have the following result:
[[pictures/sentinel-tut-attack-sql-2.png]]

Lets check the BREAK request:

[[pictures/sentinel-tut-attack-sql-3.png]]

Seems like when we insert a `'BREAK"`, the web application does not output "Username ID:" HTML elements. Could this be an SQL injection?

Lets check the idempotent SQL injection:

[[pictures/sentinel-tut-attack-sql-4.png]]

It appears that these two requests produce the identical result:
* `root`
* `r' || 'oot`

Which is a very strong indicator for an SQL injection. Time to test it manually, or with SQLmap!




