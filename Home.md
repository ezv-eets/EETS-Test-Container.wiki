# Testcontainer Wiki
Welcome to the EETS-Test-Container wiki!

## Known issues
### Provider not authenticated
When you start the testcontainer for the first time you might find an error message like this in the logs: 
`Provider not authenticated.  id: <your id>, countryCode: <your country code>, cName <your cn>`
This might be because the <your cn> contains more information than the `commonName` property inside your `provider.properties` file. 
Please adjust your providers properties file accordingly.

We might adjust this behaviour and the documentation in the future to match our production setup.

### SST-06c
There is an error in the test-specification regarding the testcase SST-06c.
The document wrongfully states that the issueCode for paC-unknownBillingDetails is 11002 instead of 11102.
The ASN.1 specification and the suplement 3 contain the correct issue code.
In the current version the testcontainer performs the validation correctly.
