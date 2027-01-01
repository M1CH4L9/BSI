## 11.1
```bash
#Open a new tab in Firefox and enter about:config
#Search for general.useragent.override and create it as a String
#Set its value to:
# <u>XSS</u>
#Open http://192.168.100.111/ in the browser
#Select the Stored XSS tab
#Enter test in the message field and click Send!
#XSS is displayed as underlined text in the User-Agent field
#Task completes automatically
#Reset general.useragent.override in about:config
```

## 11.2
```bash
#Repeat the Firefox configuration method from 11.1 in the homework lab
#Use a JavaScript alert displaying XSS instead of underlined HTML
#The browser displays the XSS alert, confirming JavaScript execution
#Reset general.useragent.override in about:config after the exercise
```
