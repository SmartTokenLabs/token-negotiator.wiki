This page has been created for the token issuer. 

The token issuer is the owner of a token type. To use this technology, the token issuer will create a tokenScript representation of their token, configure 1-2 web applications (token negotiator: outlet, overlay pages), and provide configurations as shown in the document below. 

The outcome of doing these steps will be ability to tokenise your token across the web (reaching web2.0 and web3.0 online audiences).

## Token Negotiator Config:

The Token Negotiator reads from the config of the library across all installed modules; client, overlay, outlet.
The config is utilised to identify server locations, keys, ids, the tokenScript and fab button (this for websites that choose to use the overlay flow to read tokens).

For the time being, please reach out to us directly if you would like to have your token included within our package (note: this solution is a work in progress and will change).

Token config example below:

````
"devcon-ticket": {
      tokenName: 'devcon-ticket',
      attestationOrigin: "https://stage.attestation.id",
      tokenOrigin: "http://localhost:3002",
      tokenOverlayOrigin: "http://localhost:3004",
      tokenUrlName: 'ticket',
      tokenSecretName: 'secret',
      tokenIdName: 'id',
      unsignedTokenDataName: 'ticket',
      tokenParser: SignedDevconTicket,
      localStorageItemName: 'dcTokens',
      localStorageEthKeyItemName: 'dcEthKeys',
      fabButton: '<svg>Fab Button Design</svg>'
}
````

Please note: for dev, sit, production it is recommended to have 2-3 (DEV & SIT) configurations that can be developed with and one for production (PROD) use.

