## DISCLAIMER: Creation of new collab contracts currently not available

Since the Ithaca 2 Tezos uprgade (April 1st, 2022), the Collab contract creation unfortunately doesn't work anymore.
This only affecting the creation of new collab contracts, old contracts are fully funcional.

The collab/smart contract/indexer team is currently working on fixing the issue along with the rollout of the indexer upgrade.



## Collab contract Guide
This article covers how two or more wallets can collaborate to put up a work jointly on teia.art 
It is based on this video by @ktorn:

[![collabhowto](https://user-images.githubusercontent.com/97635650/157613103-23da4af4-b349-41c9-8905-241d70cbd1ac.JPG)](https://youtu.be/o-S6n4-cRvk)


Another text-based example is that of @AliaK which details the [setting up of a collab contract that sets a Ukraine fundraiser as beneficiary](https://github.com/teia-community/teia-docs/wiki/Ukranian-Fundraising#how-to-set-up-a-collaboration-contract-on-teia-for-directing-sales-to-the-initiative-contract) .

Note that one artist will need to be the lead collaborator, or manager, in the sense that they will manage the collab contract and do all minting and swapping. There is a higher initial fee for collab contracts (currently around 1.5 tez) because a new smart contract is being created. The lead collaborator will pay all fees.
Once an OBJKT is minted, all collaborators will need to sign the work, to verify that they are in fact part of the collab. The OBJKT will appear under ‘collabs’ on each wallet that is a collaborator. It will show as 'unverified' until all collaborators have verified it.
Some wallet operations will take a little more time – up to a minute or two usually.

You can set up multiple Core Collaborators (which would usually be the artists involved with the project) and multiple Beneficiaries (who are usually not creators, but who will get some share when the OBJKT is collected). These might be charities or other organisations who will receive a donation etc.
Referring to ktorns video, we call the manager or lead collaborator Alice, and the 2nd collaborator Bob. Each has a separate wallet.


## Setting up the collab contract

1)	To begin the setup as contract manager, sync wallet with teia.art then click on Collaborate on the menu.
2)	There are two tabs – Manage, for dealing with existing collabs, and Create, for creating new. Go to the Create tab.
3)	Add the Core Collaborators by adding their addresses in. Use the ‘add another collaborator’ link to add each 
4)	Set up the Shares, eg 2 collaborators who share equally, you can add equal numbers in the Shares field. Ytorn recommends treating shares as percentages. NOTE that shares cannot be changed after they have been committed.
5)	Click Next and you will see Beneficiaries. This is where you can add charity donations to the contract. (You can skip this with the Skip button)
6)	Add beneficiaries by adding their wallet address or choose from a project on the list of known projects. You can add multiple.
7)	Add the share amount for the beneficiary.
8)	Click the Next button allows you to review the Collaborators, Beneficiaries and their respective shares.
9)	Double, triple check this setup before clicking Create Collaborative Contract. Your wallet should open in order to confirm and pay for the creation of the contract (which is more expensive in storage fees than minting and swapping). As usual, this will take some moments to finalise.
10)	The collab contract is now set up, and the manager (Alice) is the only one who can mint and swap OBJKTs and manage other aspects.

Notes – the manager of the collab sets it up and as a consequence, they pay the fees (storage fee and gas).
Secondary collaborators will now see the collab contract under their Collabs but will not be able to manage it.
The manager of the collab cannot change collaborators or beneficiaries or the shares in the contract, once it is finalised.

## Managing the finalised contract

The manager of a contract can change the name and profile associated with the collab, by signing in to the collab contract.
On your own account (in this example, Alice’s) make sure it is synced
1)	Go to Collaborate on the menu, then click Sign In on the collab you wish to manage.
2)	The displayed wallet will now include both your own and the collab addresses. Now, menu items will relate to the collab contract rather than you personally (eg Edit Profile refers to the profile of the collab contract) 
3)	Edit the collab name and profile pic by clicking Edit Profile. This will cost you a small fee.
4)	To finish managing, click the menu and you should see Exit Collab, as well as Unsync.


In order to add (mint) OBJKTs, the collab manager must be signed in to the collab. (Or, on the Minting page, they can change who they are minting as). Note that only the manager can mint. Other collaborators will not be able to mint on this contract (and may see a message ‘you are not part of any collaborations..’ which is not quite accurate, because they are just not *manager* of any contracts)

## Minting an OBJKT
1)	The collab manager (Alice, in our example) will sign in to the collab. Then click on OBJKT(mint), on the menu.
2)	The Mint page is much the same as minting as an individual, but it will note that you are minting as the collab 
3)	Fill out the Mint form as usual, including royalties. When you are happy, Preview, then mint OBJKT. Again, the manager will pay the small minting fee.


## Verifying the OBJKT for all collaborators

1)	Once the OBJKT is minted, all collaborators (eg Bob in this case) will need to click on Collabs, when synced (synced with their own wallet) . You should see all the OBJKTs associated with the collab.
2)	click on the OBJKT. You will see initially a message that you are a participant but haven’t signed and also see UNVERIFIED beside the OBJKT.  Click  the ‘sign work now’ button
After artists have verified, the OBJKT will appear when they Manage Assets and look in Collabs.

## Swapping a minted collab OBJKT

The collab manager (Alice, in our example) has to swap the OBJKT
1)	The manager should sync their wallet then sign in to the collab. Click ‘manage assets’ to see the collab OBJKTs
2)	The option to Swap should appear. Click on ‘swap’ and fill out the form as normal.

The OBJKT is now swapped and ready to be collected.






