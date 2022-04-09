If using this library without ES Module support, please follow these steps to install the Token Negotiator.

Web: 

- `cd /token-negotiator`
- `npm run build-umd` 
- Locate and copy the `/dist` folder to your website generated from the UMD build.
- Configure the library using the following example.

````html

  <!-- add the JS library -->
  <script type="text/javascript" src="./dist/negotiator.js"></script>

  <!-- add the HTML entry point for the Token Negotiator -->
  <div class="overlay-tn"></div>

  <!-- instantiate the library and include event hooks as required -->
  <script>

        var negotiator = new negotiator.Client({ 
            /* please copy the latest example configuration from the main readme */ 
        });

        negotiator.on("tokens-selected", (tokens) => {
            console.log(tokens);
        });

        negotiator.on("token-proof", (proof) => {
            console.log(proof);
        });

        negotiator.negotiate();

    </script>


````

Please contact us if you have any suggestions that will help your work flow or open an issue via github: sayhi@smarttokenlabs.com
