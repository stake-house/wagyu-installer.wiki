This page is where we'll capture the high-level requirements that Stakehouse has to fulfill in order to meet all of the user needs. Ideally, every user need will be matched to at least one of these requirements so we know we've covered everything. Also, there shouldn't _ever_ be a requirement that doesn't map to a user need - otherwise, we're adding features that nobody needs!

A wiki isn't really the greatest tool for this because it doesn't automatically track how the requirements trace back to the user needs, but this is just a fun hobby project so it'll be okay.

Requirements
| ID | Description | User Need Satisfied
| -- | ----------- | -----|
| R1 | Let users import an existing wallet. | U1.2, U2.1.1
| R2 | Create a new wallet if the user doesn't have one. | U1.2, U2.1.2, U3.1.1
| R2.1 | Help the user understand how to move ETH into the wallet. | U1.2
| R3 | Present the user with a choice of ETH1 clients. | U1.1, U2.1.3, U3.1.2
| R3.1 | Describe the different ETH1 clients, e.g. their pros and cons. | U1.1, U2.1.3
| R3.2 | Recommend an ETH1 client based on the user's hardware and internet conditions. | U1.1, U2.1.3
| R4 | Present the user with a choice of ETH2 clients. | U1.1, U2.1.3, U3.1.2
| R4.1 | Describe the different ETH2 clients, e.g. their pros and cons. | U1.1, U2.1.3
| R4.2 | Recommend an ETH2 client based on the user's hardware and internet conditions. | U1.1, U2.1.3
| R5 | Deploy the selected ETH1 client. | U1.1, U2.1.5, U3.1.5
| R5.1 | Start with a secure default configuration for ETH1. | U1.1
| R5.2 | Show the user the current ETH1 client configuration settings. | U2.1.4
| R5.3 | Allow the user to modify the ETH1 client's parameters. | U2.1.6, U3.1.3
| R6 | Deploy the selected ETH2 client. | U1.1, U2.1.5, U3.1.5
| R6.1 | Start with a secure default configuration for ETH2. | U1.1
| R6.2 | Show the user the current ETH2 client configuration settings. | U2.1.4
| R6.3 | Allow the user to modify the ETH2 client's parameters. | U2.1.6, U3.1.3
| R7 | Provide a link to documentation on the staking process. | U1.2.1
| R8 | Show a "summary" view of their validators' progress, in terms of total ETH balance and their currency of choice. | U1.3, U2.2
| R8.1 | Show a view of each individual validator's balance, attestation record, and proposals. | U2.2.1, U2.2.2
| R9 | Let the user add an alert if a validator goes offline. | U1.4, U2.3
| R10 | Let the user see the logs for each validator. | U2.3.1, U3.2
| R10.1 | Suggest where to go for help if a validator breaks. | U1.5
| R11 | Let the user exit a validator. | U1.6, U2.4, U3.3