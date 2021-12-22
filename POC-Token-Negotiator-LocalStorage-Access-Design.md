From restrictions put in place around sharing of cookies across different origins a proof of concept has been created, to share how this can still be done.

To test this proof of concept follow these steps:

- Goto: https://nicktaras.github.io/iframe-test/index.html
- Inside the console, localStorage.setItem('test', 'hello world');
- Then visit, https://iframe-test.tiiny.site

Here you will see after 5 seconds the text inside the page will update. This is where the iframe has read its local storage, sending it as an api parameter to a mock end point. 

This mechanism can be used to send the local storage data to an API, which relays this information back to the iframe, which the iframe can then postMessage back to the client website. Without the API step in place, Safari and other browsers will block cookies/ and storage from leaving the iframe. 

From some further testing, this is a work around for safari desktop only. Iphone and Brave block this.

The solution we will move forward with is this, POC provide by Oleh. Where a window per token issuer will open providing access to local storage. 

https://testshop.antopolbus.rv.ua/iframe/init.html

https://antopolbus.rv.ua/test/iframe_postMessage.html




