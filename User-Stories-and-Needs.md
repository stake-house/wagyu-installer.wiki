This page is meant to capture who the users of Stakehouse are, what they need to be able to do with it, and why they need to do it. This is intended to be a living document and will grow over time as we think of more stuff.


***


# User 1: The Newbie
**Profile:** I'm new to this whole staking thing. I don't know a lot about it, but I have a lot of ether sitting around doing nothing. I don't know anything about "beacon chain" or "validators" or "running a node". I'm a non-technical user, I don't know what a "Linux" is. I just want to put my capital to work in a safe, effective way. Someone told me staking is a good way to do that, so here I am. 

| ID | Description | Notes
| -- | ----------- | -----
| U1.1 | I want to start staking my ETH in a simple and quick way. | 
| U1.2 | I want to understand why I can't stake if I don't have enough ETH, and what my options are. | 
| U1.2.1 | I want to learn more about staking in general. | Optional, and low-hanging fruit, but still worth considering.
| U1.3 | I want to watch my money grow. |
| U1.4 | I want to be alerted if something breaks and I'm losing money. |
| U1.5 | I want help fixing my thing if it's broken in a safe, secure way. |
| U1.6 | I want to take money out of my thing when I need it. |


# User 2: The Experienced User
**Profile:** I've been in the ETH ecosystem for a while. I know the difference between PoW and PoS. I may or may not be familiar with Linux, but I'm willing to learn. I'm comfortable following guides on how to stake, but I'm either too lazy to do it or too nervous that I'll screw something up. I heard Stakehouse can help with that, so I'm going to give it a shot.

| ID | Description | Notes
| -- | ----------- | -----
| U2.1 | I want to stake my ETH. |
| U2.1.1 | I want the tool to load my existing wallet. | This requires the mnemonic or private key, so it won't work with e.g. Argent.
| U2.1.2 | I want to move my ETH into the wallet that Stakehouse makes for me. |
| U2.1.3 | I want to understand the available clients better. |
| U2.1.4 | I want to see what modifications Stakehouse is going to do to my system before letting it set up the clients. |
| U2.1.5 | I want Stakehouse to perform those modifications automatically, but tell me how it goes. |
| U2.1.6 | I want to change some settings (like the database directory) if I don't like the defaults. | 
| U2.2 | I want to track progress for all of my validators. |
| U2.2.1 | I want to see each attestation, including the inclusion distance. |
| U2.2.2 | I want to see each block proposal. |
| U2.3 | I want to configure alerts if I miss a certain number of consecutive attestations. |
| U2.3.1 | I want to see the logs for my clients. | 
| U2.4 | I want to be able to exit my validators. |


# User 3: The Blockchain Developer
**Profile:** I'm an experienced developer. I close my eyes and I see Solidity drifting along. I probably wrote one of the ETH2 clients that this tool is going to recommend. I don't need my hand held, and I don't want the UI to get in the way. I just want a fast way to set stuff up. I don't plan to use this as the UI for my entire validator experience - I know how to use beaconcha.in. I probably just want this for testing and development, though I probably already have a bash script to do this, so I'm not sure why I'm here. Maybe I shouldn't be?

**Note: Maybe this user isn't worth considering. Does Stakehouse do anything that they can't already do? Does it actually satisfy a need?**

| ID | Description | Notes
| -- | ----------- | -----
| U3.1 | I want to stake my ETH. |
| U3.1.1 | I want to deposit into a wallet that Stakehouse makes for me, I don't want to give it my existing wallet. |
| U3.1.2 | I want to specify which clients I want to use.
| U3.1.3 | I want to specify lots of custom parameters for those clients. | E.g. ports, data directories, user accounts to run under, permissions, etc.
| U3.1.4 | I want to see what modifications Stakehouse is going to do to my system before letting it set up the clients. |
| U3.1.5 | I want Stakehouse to perform those modifications automatically, but tell me how it goes. |
| U3.2 | I want to see the detailed logs for my clients in real time. |
| U3.3 | I want to exit my validators. |