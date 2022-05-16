> "We believe in shared ownership on the platform, no one should have exclusive rights over others"

_(from the Teia Core Values Manifesto)_

***

The fundamental principles that shape the community are the same as those for its governance: Inclusivity, Respect, Community/Solidarity, Decentralization, Simplicity, Accessibility, Sustainability and Creativity.

The process of forming a real DAO (Decentralized Autonomous Organization) will take a long time and we want to be able to vote on pressing decisions transparently and on-chain. We believe that, together, we can create tools, applications and processes respecting the community’s needs and wishes and that we are all building the future of the TEIA ecosystem together.

## Dao as a Goal

> “Decentralized autonomous organization (DAO) governance is coordinated using tokens or NFTs that grant voting powers. Admission to a DAO is limited to people who have a confirmed ownership of these governance tokens in a cryptocurrency wallet, and membership may be exchanged. Governance is conducted through a series of proposals that members vote on through the blockchain, and the possession of more governance tokens often translates to greater voting power. Contributions from members towards the organizational goals of a DAO can sometimes be tracked and internally compensated.”

_(From Wikipedia, DAO Governance. https://en.wikipedia.org/wiki/Decentralized_autonomous_organization)_

It is the goal of the Teia Community to form a DAO with governance through voting Tokens. 

Teia's DAO is currently under construction, a process in which the whole community is invited to participate. We anticipate a long development phase in order to respect the main points of the Manifesto, such as recognizing diversity and facilitating inclusion. We anticipate that once created, the Teia DAO will continue to morph and improve, in order to respect the evolution of the platform and all of the communities to be represented.

The decision-making process of TEIA is horizontal and will take into account the needs and policies decided by all the groups represented. These groups will also have some economic autonomy in decision-making. 

### Equity

Our mission to reach true decentralization and equity includes a community-decided allotment to guarantee marginalized communities are 
included in governance. We understand that now is the time to take a novel, genuine approach to equitable governance and acknowledging the needs of our most underrepresented communities in a concrete way. 

Leaders within these groups are being nominated by the community and [will 
be included in the weaving of the new Teia DAO](https://github.com/teia-community/teia-docs/wiki/Governance-on-Teia#representatives-contract).

## Teia DAO Token Distribution

The Teia DAO Tokens will be distributet in multiple drops. the main drop will be the initial drop and will happen as soon as we have decided on a token distribution model. It will reward activity in the Teia/hicetnunc ecosystem mostly and hDAO posession to some extend. The next drops will use the remaining (including unclaimed ones) tokens and distribute those based on activity in the ecosystem only

The Tokens wont be airdropped. Instead there will be a website that lets community members claim the tokens based on the distribution model.

We are in the process of testing and discussing some possible distribution models with different rewarding calculations based on activity in the ecosystem.
find the current distribution proposals with a drop simulation on the teia discourse forum:

https://discourse.hencommunity.quest/t/teia-dao-token-distribution-discussion/605

-> If you want to voive your opinions or suggestions please write them dwn under this discourse thread or in the #general-dao channel of the teia discord server

- Active users receive TEIA tokens based on their activity interacting with teias/hicetnuncs smartcontracts. To receive tokens they need to have been active on H=N + teia for at least 7 days. Users with less than 7 active days do not receive any tokens (unless they had some hDAOs). This should remove dead wallets, and most of the bot accounts.
- hDAO holders get 1 TEIA token for each hDAO they owned at the snapshot (the actual snapshot time is still TBD). It could be in the past or in the future). 
- Restricted wallets will be excluded from the drop.
- Wallets that clearly washtraded in order to receive hDAO will also be excluded from the drop
- We will probably add a list of contributors to the project (i.e. tool developers, teia github contributors, active discord members and community managers that will receive additional Teia Tokens (not more than 5% of drop supply)
- The Teia DAO Tokens will have a fixed total supply. We would deploy a DAO token smart contract with the full supply initially assigned to the drop contract and no tokens can be minted after the inital mint.
- The Token claim will happen within a fixed period (tbd). Unclaimed tokens after that period will be transferred to the DAO treasury along with a fixed amount for future drops. (we don't expect every wallet to claim their DAO Tokens). A second drop (only rewarding activity) could happen for example one year after the first drop to distribute some tokens for active users of the "early teia DAO"
- The treasury can transfer/distribute Tokens only via a proper DAO proposal.

There is also a (partly outdated) [working doc on the tokenomics](https://docs.google.com/document/d/19e-UrTX5ME5ZUVpyc7ZunrTckJgei5UQsCeCHfB0nnk/edit#) and a [discourse thread](https://discourse.hencommunity.quest/t/the-hic-et-nunc-dao-implementation-discussion/286/21), the model will need to be adjusted along the [legal discusion](https://discourse.hencommunity.quest/t/discussion-writeup-the-legal-roadmap-for-teia-next-steps/597/1) the current prototype follows the FA2 standard and includes many on-chain views + an integrated token balance history via checkpoints

### To hDAO or not to hDAO?

One big point of discussion is: Should hDAO holders be eligible to claim an amount Teia governance Tokens relative to the amount of hDAO they hold? There seem to be two opposing views on the subject: On the one Hand, hDAO is fairly well distributed among hicetnunc OGs and Teia has devinite ties to the history of hicetnunc, on the other hand there is the argument that hDAOs where not distributed by the Teia community and should be viewed as not relevant to the Teia governance The community will have to decide on that. currently the soft consensus seems to tend towards rewarding hDAO holders.

## Open Questions and Tasks for the DAO implementation

The next big challenge will be setting the above mentioned parameters in the main DAO governance contract. 
A lot of important questions need to be answered, such as:

- decide on a roadmap for the DAO launch and voting on the registration and the first budget along with the roadmap (s working doc: https://docs.google.com/document/d/1bdg8_jPRuK-6Q6r6xj6zgEiHDNR9fcsj8hNsu8zS2Ho/edit?usp=sharing)
- Deciding on the distribution models (see above) and doing the drop
- Improving the User Interfaces for all DAO sites (looking for frontend DEVs)
- Should we use a [quadratic voting](https://en.wikipedia.org/wiki/Quadratic_voting) model to avoid people with a lot of tokens from having too much voting power? If so how do we avoid possible [sibyl attacks](https://en.wikipedia.org/wiki/Sybil_attack)
- Which fraction of the votes will go to the equity representatives, and how is that list determined/updated? (proposed: about 30%)
- What should be the max amount of tokens one wallet can hold? (see above, to avoid requiring KYC if registering the DAO in the Marshall Islands)
- how "binding" are voted on proposals if they vote in favor of something that requires dev ressources the volunteers can't or dont want to donate to the project? should we hire developers? If we hire, that could be a problem for volunteer workers. Should we implement a bounty system?

## DAO Smart-Contract Development

Smart contract developer [Jagracar](https://twitter.com/jagracar) currently leads the smart-contract development needed for the tech side of Teia DAO, and the #smart-contract working group in Discord is currently discussing and improving those contract codes.

### The DAO token

code: https://github.com/teia-community/teia-smart-contracts/blob/main/python/contracts/daoToken.py

BCD (testnet): https://better-call.dev/ithacanet/KT1PA5vDBff1Tg7sSe8Xehmz3RbknWA4NJTX/storage

A basic FA2 token contract, similar to hDAO, with some extra improvements:

It takes the idea of balance checkpoints fron the [kolibri DAO token](https://governance.kolibri.finance/) implementation. With that we can know exactly the token balance of a given wallet at a given block level. Thanks to that it's not necessary to transfer the tokens to the DAO contract to avoid double voting: The DAO contract simply asks the DAO token contract how many tokens had the wallet that it's voting at the moment when the proposal was created. The DAO token contract returns the exact balance and that is used to calculate the vote weight. This is good, because we will have several proposals running at the same time. It would have created problems if we had to transfer the tokens to the DAO contract to vote. We wouldn't be able to vote with those tokens in other proposals.

It uses on-chain views instead of calback methods. On-chain views are relatively new and are a very good thing to have. For example, hDAO and kolibri DAO don't have on-chain views, and one needs to use callback functions with are a much worst solution. It's not their fault, on-chain views were not available when they implemented those tokens

The DAO Token contract has implemented a rule of a maximum possible balance of DAO Tokens per wallet. We need to decide a % of the total token amount that can be held per wallet (i.e. 2-3% of total Tokens) - This will avoid unfair voting power for "whales" and also make sure No Token holder will have to KYC if we incorporate in the Marshal Islands (-> a wallet that has 10% of all tokens will have to do KYC there)

If we register the DAO in the Marshall islands, members don't need to provide their name and address per se (=KYC). However, Holders of more than 10% of the Tokens need to provide KYC. 

### Token drop contract

code: https://github.com/teia-community/teia-smart-contracts/blob/main/python/contracts/daoTokenDrop.py

The idea is that we will create a list of wallets with the number of DAO token editions that they will have: tz1aaa -> 10eds, tz1bbb -> 20eds
From that final list we will build a Merkle tree that encapsules the DAO token distribution information. The root of the Merkle tree will be stored in the contract and will be used to verify that every token claim is correct. 

We will develop a website where people will go to claim their tokens, similar to the tezDAO website:
https://tezdao.org/

There will be a claim button and people will be able claim their tokens. If people do not claim their tokens in a given period of time (6 months?), the tokens will go to the DAO treasury smart contract, and will be used for future distributions.

We still need to develop the webpage to claim the DAO tokens. It's not as simple as just adding a button. It will need to download the Merkle tree from IPFS and calculate the Merkle proof for the given wallet. That will be sent to the DAO token drop contract and if the proof is correct, the editions will be transferred to the wallet.

We can base our webpage in the following template by AnshuJalan 
https://github.com/AnshuJalan/token-drop-template/tree/master/frontend


### Treasury contract

code: https://github.com/teia-community/teia-smart-contracts/blob/main/python/contracts/daoTreasury.py

BCD (testnet): https://better-call.dev/ithacanet/KT1PV1BjjVZUfbw79YJG3sPuHWQbAPNPan3i/storage

This is the contract that will own the tezos coming from the Teia marketplace and donations and the DAO tokens that have not been claimed and/or are part of the reserve for future use.

The only account that could interact with the DAO treasury is the DAO governance contract (see bellow). Any transfer of tez or tokens need to be approved by the DAO.


### Representatives contract

UI: https://teia-representatives.onrender.com/

code: https://github.com/teia-community/teia-smart-contracts/blob/main/python/contracts/representatives.py

in order to secure equity and representation, we aim to add a % of the total vote to representatives (possibly 20-30%).

It's a modified multisig where each user is assigned to a given "community". A given community can only have one representative. This contract has an on-chain view that can tell the DAO contract if a given wallet can vote as a representative. If the wallet is not part of the Teia representatives contract, it will not be able to vote as representative in the DAO. 
Representatives votes are associated to the "community" and not the representative wallet. That prevents that if a community changes their representative during the voting period of a given proposal, there cannot be 2 votes from that community.

### DAO governance contract:

UI: https://teia-dao.onrender.com/

code: https://github.com/teia-community/teia-smart-contracts/blob/main/python/contracts/daoGovernance.py

BCD (testnet): https://better-call.dev/ithacanet/KT1SpmiaEkwEg9Q7wsb8G6noEpM5xcRozror/storage

This is the actual DAO. Here is where proposals are submitted, voted and executed. It contains references to the DAO token contract, the DAO treasury contract, the teia representatives contract and the DAO guardians and DAO admin multisigs.

The governance contract currently has the following goveranance parameters:


#### proposals
- Proposal voting period in days
- Proposal waiting period in days before it can be executed
- Amount of DAO tokens to escrow to create a proposal
- Minimum amout of DAO tokens needed to vote proposals
#### quorum
- quorum: the minimum number of votes (in terms of vote weight) that a proposal needs in order to be approved. This parameter adapts with time.
- Minimum period between quorum updates in days
- Quorum update percentage
- Maximum quorum percentage change
- Minimum and Maximum possible quorum value
- Percentage of positive votes needed to reach super-majority
#### voting
- Vote weight method (linear or quadratic)
- Percentage of positive votes needed to return the tokens in escrow
- Representatives vote share percentage relative to the quorum



All of those parameters, of course, can be adjusted over time. We will probably start with a very simple setup; and improve upon that via voting on proposals.

### Administrative Figures within the DAO

As a safety measure, especially in the beginning when the DAO model is young and not fully tested, we need to implement some adminitrative figues: They can be eliminated later if we want to, by assigning them to a burn address or a dead contract.

UI: https://teia-multisig.onrender.com/

#### DAO Admin

BCD (testnet): https://better-call.dev/ithacanet/tz1gnL9CeM5h5kRzWZztFYLypCNnVQZjndBN/operations

The DAO admin figure will also be a teia multisig. The admin cannot create, vote, execute or cancel proposals, but it can modify the main DAO  governance parameters. It's a safety measure in case we choose some parameters that are not appropiate. For example, if we see that we start with a quorum that is too high, the admin can lower it to save time. By being able to modify the DAO parameters, the admin can also come into the rescue of the DAO. 

For example, they could make proposals impossible to approve by setting the quorum or the supermajority to a extremelly high value.

#### Guardian

BCD (testnet):https://better-call.dev/ithacanet/KT1RCXoax1uuWDLrK5n1AzLJMgQbg4D5mmpi/storage

The DAO guardian figure comes into action only in very special situations: When an attacker submits a proposal and manages to get enough votes to have it approved. 

That could happen by sending a sybill attach or taking advantage of a period when the DAO participation is very low and the quorum requirements are also very low.In that attack situation, DAO guardians are able to cancel the attacker proposals before they can be executed.

The DAO guardians contract is the same as the Teia multisig contract that we are already using. In order to cancel a proposal, guardians need to create a proposal in the multisig and execute it.





## Governance before the DAO is formed

Until the DAO is formally created, a multisig wallet with ~15 rotating people has control of the platform’s funds gained via the [marketplace fee](https://github.com/teia-community/teia-docs/wiki/Marketplace-Fees) (with a quorum required to complete transactions). This group is not in place to form decisions, but exists to implement the will of the community.

Take a look at the Multisig here:
https://teia-multisig.onrender.com/

We will probably soon register Teia as an official DAO legal entity in the Republic of Marshal Islands that recognizes DAOs as legal entity with members being wallet adresses on the Blockchain. The initial model of the DAO will be a very simple one to gurantee a soft transition towards the fully formed DAO with broad distribution of the governance tokens. [**for more info on the DAO registration see also the current legal roadmap discourse thread**](https://discourse.hencommunity.quest/t/discussion-writeup-the-legal-roadmap-for-teia-next-steps/597/1)


The intermediate ways how community wide consesnus is formed are via discussions with soft consensus, discord polls for small decisions and for bigger decisions we use on-chain voting via the [Teia Vote Tool](https://vote.hencommunity.quest/), where everybody with a TEIA account (wallet) created before a set date has the right to vote. Votes cast on the website are recorded on the blockchain, and a script tallies and displays the votes on the website after the voting period ends. These results can be independently verified by the voters using the unchangeable blockchain data. 

Currently, all major proposals and questions are discussed at the [Teia Community Discord Server](https://discord.gg/bXyTPRx2) and the [Community Discourse Forum](https://discourse.hencommunity.quest/) before being put up for a vote. Whoever wants to submit a proposal can access the TEIA Discord Channel where the proposal will be discussed by the entire community and taken to vote. 

![teiavote](https://user-images.githubusercontent.com/97635650/159079191-a87b08dd-7b13-4efc-8df5-3710d651bc22.png)





## ORG-Structure

for the structure of the Org there are two proposals that seem to be good corner stones reflecting what structure we want to build towards:

### Malicious sheeps structure proposal:
![Organization_Proposal](https://user-images.githubusercontent.com/97635650/158018380-bde4d699-f204-4c8e-a592-4ff92aae64c1.png)
![Rotation_and_Responsibilites-2](https://user-images.githubusercontent.com/97635650/158018396-261fc397-3c8e-4005-8c9a-6e54528c39c0.png)


### babycommandos Guild proposal
We are also planning on implementing Multisig contracts for multiple Guilds (=Working Groups) that will enable a voting mechanism on decisions that are better decided by the people working on certain parts of the project in order to make decisionmaking more flexible and faster. [find babycommandos Guild proposal here](https://docs.google.com/document/d/10Or12QOKJ-xdO_Lkz33-86aVHyuz5lmheLhMwXgpEI0/edit?usp=sharing)


