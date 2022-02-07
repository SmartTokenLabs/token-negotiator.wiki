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
      issuers: ['devcon-remote'],
      options: {
        overlay: {
          heading: "Get discount with Ticket",
          theme: "light",
          position: "bottom-right"
        }
      },
      filter: {}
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

5. Inside `/public/index.html` add the following script, designed to provide full attestations via communication with the Token Negotiator.

````
<script src="https://raw.githubusercontent.com/TokenScript/token-negotiator/main/authenticator.js"></script>
````

