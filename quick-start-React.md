This is a small guide to install the token negotiator with React.

Using the command line / Terminal:

1. Install the CLI package for React `npx create-react-app my-app`
2. cd into the project
3. run `npm i @tokenscript/token-negotiator` to install the token negotiator.
4. Following Readme, or using this example code add the token negotiator to the project.

````javascript 

import React, { useState, useEffect } from 'react';
import { Client } from '@tokenscript/token-negotiator';

const App = () => {

  const [tokens, setTokens] = useState([]);

  const [proof, setProof] = useState();

  useEffect(() => {
   
  negotiator = new Client({
      type: 'active',
      issuers: [
        {
          collectionID: 'devcon', 
          title: "Devcon",
          onChain: false,
          tokenOrigin: "http://localhost:3002/",
          attestationOrigin: "https://stage.attestation.id/",
          unEndPoint: "https://crypto-verify.herokuapp.com/use-devcon-ticket",
          image: "https://raw.githubusercontent.com/TokenScript/token-negotiator/main/mock-images/devcon.svg",
          base64senderPublicKey: "",
          base64attestorPubKey: ""
        },
        { collectionID: 'expansion-punks', contract: '0x0d0167a823c6619d430b1a96ad85b888bcf97c37', chain: 'eth' }
        ],
        options: {
            overlay: {
                openingHeading: "Open a new world of discounts available with your tokens.",
                issuerHeading: "Get discount with Ticket",
                repeatAction: "try again",
                theme: "light",
                position: "bottom-right"
            },
            filters: {},
        }
  });

  negotiator.on("tokens-selected", (tokens) => { 
    
      // selected tokens
      let selectedTokens = [];

      tokenKeys.map((token) => {

        selectedTokens.push(...tokens.selectedTokens[token].tokens);
        
      });

      setTokens(selectedTokens);

  });

  negotiator.on("token-proof", (proof) => { 
          
      // use proof
      setProof(proof);

  });

  negotiator.negotiate();

  }, []);

  return (
    <div>
      <div className="overlay-tn"></div>
    </div>
  )
}

export default App;

````

