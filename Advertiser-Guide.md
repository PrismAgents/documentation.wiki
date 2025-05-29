We support data from [[these chains|Supported-Chains]] to determine visitor's interests.

# Ad content guidelines

Ad content has to conform to the most standard banner ad format:
* 300 x 250 pixels
* png, jpeg, gif, or animated gif
* try to keep content under a few hundred kb for loading time since these will be coming from your hosted IPFS

## Notes
Memetic advertising is encouraged (have fun, make memes), also we encourage advertisers keep things fun, in good taste, and in good spirits in line with Berachain community standards.

## Testing
You can test how your ad content will render on publisher's pages integrating TINT here: https://prism-ads-publisher-1.netlify.app/

# Advertiser Portal
We provide a simple UI to set up, configure, fund, and track your campaigns:
https://tint.prismprotocol.xyz/list-campaign

Note: you must have connected your wallet to view your campaigns, create a new campaign, etc.

## Setting up your campaign
From the advertiser portal click +New Campaign button near the top right of the page, or go directly here: https://tint.prismprotocol.xyz/create-campaign

### Campaign Name
Enter a name for the campaign. This name will only appear to you on the advertiser portal so you can easily track muliple campaigns.
### Landing Page
In the event that the viewer clicks your ad, this is where they will be sent.
### Banner IPFS URI
Upload your ad content to any IPFS hosting service, and drop the URI they provide you with, here. 

NOTE: For the time being, include the host's name with the custom URI (e.g. https://pinata.cloud/your-custom-uri). If you want to host your ad content at a raw ipfs://URI we will be adding this feature after the closed beta.
### Bidding Conditions
Using the buttons near the top, you must add one or more conditions that the viewer's profile must match, and your corresponding bid if that condition is met. Once you click one of the buttons, the condition appears in your campaign's list of conditions below; and you must fill in additional details (depending on the condition) as well as the maximum your campaign will bid if that condition is met.

The following types of conditions are currently supported with more coming soon:
* Protocol - the viewer is a user of the chosen protocol (choose from list).
* Wallet balance - the amount of $HONEY in the visitor's wallet. It will match if the visitor's $HONEY balance is greater than or equal to the value you choose.
* Total USD Value - the estimated net worth (denominated in USD) of the visitor's wallet. It will match if the visitor's net worth is greater than or equal to the value you choose.
* Owns NFT - type in the name of the NFT collection you want the ad viewer to hold, and the corresponding amount that your campaign will bid if they hold one or more of those NFTs.
* Any wallet - this option allows you to bid on any visitor, even one with no on-chain history. Typically, the bids for these visitors will be much lower than for visitors with activity, allowing advertisers to go for quality over quality of ad viewers.


NOTE: in the event that the ad viewer's profile matches multiple conditions you have set up, the HIGHEST bid among the matching conditions will be used as your max bid for this ad viewer.

### Budget

Enter the total budget in $HONEY for your campaign. This amount will be escrowed in the TINT smart contract to fund your campaign when you preses the "Create my Campaign" button below.

### Complete and sign
When you have completed configuring your campaign click the "Create my Campaign" button. This will initiate a transaction which will transfer the $HONEY budget to the TINT smart contract and activate the campaign.

## View Campaign performance
You can view a list of your campaigns here https://tint.prismprotocol.xyz/list-campaign along with their performance statistics including:
* Campaign Name
* Spend to Date
* Budget Remaining
* Total Impressions
* Total Clickthroughs
* Status

### Cancelling the campaign
There's a trashcan button under the Actions section of the Advertiser dashboard. Press it to stop the corresponding campaign. This would likely be used only in emergency situations. 

### Topping up your campaign's budget
You can top up active campaigns by clicking the small button under "Actions" on the far right of the corresponding campaign. This allows you to continue running a campaign beyond its original budget.