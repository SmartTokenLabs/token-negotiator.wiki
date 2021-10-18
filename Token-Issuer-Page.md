
## Token Issuer: Installation 

This library requires three web utilies to be added to make use of a token with the token negotiator. 

These components/web pages are;

- a Token Overlay (for active negotiation)
- a Token Outlet (a central place to store ticket attestations)
- a Token issuer interface, which is used to recieve a magic link

(note: the token issuer could be web page or another interface that has web capabilities).

### Token Issuer: Overlay web page installation

The overlay web page acts as an intermediatry component between the client and token outlet (explained below). Where a client will connect with an overlay to retrieve selected tokens.

Please download and install `/overlay` from:
https://github.com/TokenScript/token-negotiator-examples

The styles.css can be updated to reflect the Token Issuers brand (branding, token design).

Once the styles have been updated, you can build the application and host it via the token-issuers origin website. 

````javascript
  
  import { Overlay } from '@tokenscript/token-negotiator';

  import "./theme/style.css";

  new Modal();

````

### Token Issuer: Outlet web page installation 

The token outlet is the location in which tokens are stored and dispatched. 

Please download and install `/outlet` from:
https://github.com/TokenScript/token-negotiator-examples

Once the `tokenName` has been configured you can build the application and host it via the token-issuers origin website. 
 
````javascript

  import { Outlet } from '@tokenscript/token-negotiator';

  new Outlet({
    tokenName: 'devcon-ticket'
  });

````

### Token Issuer: Issuer web page installation 

The token issuer is the location in which tokens are recieved via magic link. 

Please download and install `/ticket-issuer` from:
https://github.com/TokenScript/token-negotiator-examples

Please contact us at: Alchemynft <info@alchemynft.org>, for the technology steps required to generate ticket attestations from tokens.
 
````javascript

  import { Outlet } from '@tokenscript/token-negotiator';

  new Outlet({
    tokenName: 'devcon-ticket'
  });

````

### Token Issuer: Token Config

At this stage of our development road map, compatible tokens are stored inside this package. As a token issuer, please contact us at: Alchemynft <info@alchemynft.org>
where we would be like to connect with you and help support your token.

The config file provides the settings to communicate tokens between the issuer and client.

````
  "devcon-ticket": {
    tokenName: 'devcon-ticket',
    attestationOrigin: "https://token-issuer-website/attestation/index.html",
    tokenOrigin: "https://token-issuer-website.eth/origin/index.html",
    tokenOverlayOrigin: "https://token-issuer-website.eth/overlay/index.html",
    tokenUrlName: 'ticket',
    tokenSecretName: 'secret',
    tokenIdName: 'id',
    unsignedTokenDataName: 'ticket',
    tokenParser: SignedDevconTicket,
    localStorageItemName: 'dcTokens',
    localStorageEthKeyItemName: 'dcEthKeys',
    fabButton: '<svg...'
  }
````

## Tests

run `npm run test`

## Development of this library.

See Developers Page inside Wiki

### Help / Questions / Improvements

Please contact us or open an issue via github:
Alchemynft <info@alchemynft.org>

For working examples please visit and see readme for local setup:
https://tokenscript.github.io/token-negotiator/examples/