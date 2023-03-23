**swap**

1: _(noun)_ an act, instance, or process of exchanging one thing for another

2: _(verb)_ to set a price for your OBJKT

***
If you have just minted some objkts or you have unsold objkts, its time to Swap them - that means pricing some or all, for collectors to buy.
Note - you can't swap objkts that are already swapped, have already been collected, or if you don't have enough tez to pay the fees. You won't see Swap, Burn, Transfer options or be able to cancel swaps if you haven't synced the account that owns them.
You don't need to swap all of the objkts you own. Many artists like to keep one or two, either as 'artist proofs' or for gifting etc.

Pricing is a tricky area that can be based on how big the edition size is, how well known and liked you are for your artwork, and how well you market it. Another consideration is how much *you* want for the work, not considering collectors and the current market. Pricing consistently and with some thought will influence some collectors.

If you're considering pricing very low (0.01 tez for example) or free, consider the fact that bots or bottom-dwelling flippers may buy many (sometimes all). When collectors view the objkt history they will see the churn of low price activity that such flippers create and it can reflect badly on how responsible collectors will view both the work and you as an artist. You can give away manually, or try to regulate flipper action by swapping in blocks at different times (this also helps collectors in different time zones).

 

1. Click on your OBJKT's link to see the details. If you are synced to your wallet, you should see the "Swap" option next to History. (If you don’t see these options, then you have to sync your wallet again.)

2. Click on Swap.

![swap page](https://user-images.githubusercontent.com/6487972/227106031-0c218413-b254-495e-8fbf-337cb5d74240.jpg)

3. Input how many OBJKTs out of your edition that you want to set for sale. For example, If you have `10`, and you want to keep `1`, and sell `9`, then input `9`. If you want to sell all of them, input `10`.

4. Input how much each edition should cost in Tezos. 

5. Click the "swap" button. You will be prompted to approve the transaction in your wallet app.

6. The user interface will update you on the transaction or you can check in your wallet (look at 'activity' in Temple wallet). Once the transaction approves, your objkt/s are for sale to collectors. Go out and tell the twitter world...

![swap - awaiting confirmation](https://user-images.githubusercontent.com/6487972/227106062-759e9f3d-0ac3-496e-a532-c98eb767913e.jpg)

![swap - successful](https://user-images.githubusercontent.com/6487972/227106074-77f5ae29-3325-416f-b21f-5816ca39fa2c.jpg)

***


### How can I track what I've sold?

You can use [hicdex](https://hicdex.com)

### How can I get notifications for when I sell something?

You can use the Cryptonoises telegram bot [https://cryptonoises.com/] to get a notification every time something sells. We have Andrii Bakulin to thank for this very useful tool. Support him if you are able. https://twitter.com/cryptonoises


***


**Important:** _When you swap objkts they are no longer in your wallet. You send those OBJKTs out of your wallet to be held in a Teia escrow wallet, ready to be transferred to the buyer, which is why they're no longer visible in your wallet. 
Once the blockchain transaction finishes, the OBJKT is available for purchase at the price set, and your wallet should indicate that you sent that amount of OBJKTs._

Proceed to [How to cancel ❌](https://github.com/teia-community/teia-docs/wiki/How-to-cancel-❌) to learn how to take your OBJKT off the market or change the price.
***

### Help, my wallet is giving me an `insufficient funds available` error!
You might be trying to swap more editions than you minted, or your object is still for sale and you need to cancel it first.

***

### Help, I get this message that 'something seemed to hang'. 
This can happen if the transaction was stopped for any reason. If the wallet app seems to close before finishing, try unsyncing and resyncing. Also, if you have multiple accounts, check that you are using the correct one for that account (if you change accounts you might need to reload the page so that the page is aware of the new account. 
Finally, if you use a browser based popup wallet, it may be that its still waiting for a 'confirm'. The popup can get hidden behind the main window.

![swap - something seemed to hang  ](https://user-images.githubusercontent.com/6487972/227117772-2522a3ea-ec95-4af6-a3fa-36dfaa2d1cb3.jpg)

### HELP! I keep getting the `BACKTRACKED` error and I'm using temple wallet! (`transaction likely to fail`)
You will have to manually set max storage fees (it only charges the storage fee that was really used in the operation). 

```suggested parameters:
mint - set storage to 310
swap - set storage to 180
```
![Storage fee adjustment in template wallet](https://i.ibb.co/7W3FNRR/Screen-Shot-2021-05-24-at-10-33-33-AM.png)

### HELP! I tried to raise the storage fees but I'm still getting the `BACKTRACKED` error!
If raising storage fees doesn't work, you'll have to switch to using [Kukai wallet](https://wallet.kukai.app/). You don't need to make a new wallet to do this. [Here](https://youtu.be/_9TwCzBBJGU) is a video tutorial on how to import your wallet to Kukai.
