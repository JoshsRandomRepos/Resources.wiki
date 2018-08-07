**Curved bonding**

A bonding curve is an equation that defines token price as a function of token supply. (e.g. currentPrice = tokenSupply². Equations to follow are based on this quadratic example)

But how do we compute the sum of all the infinitely small changes in price? We start by calculating the current poolBalance (poolBalance = 1/3 * tokenSupply³). We can use algebra to move this equation around based on whether we are buying or selling but when we subtract the difference we get the current token value! e.g. (priceForTokens = 1/3* (tokenSupply + 10)³ — poolBalance)

The examples provided are a quadratic but other types of curve can be substituted. 

An example of which is Bancor, which allows for a reserve ratio; defined by the relationship between token price, token supply and poolBalance. (e.g. reserveRatio = poolBalance / (currentPrice * tokenSupply)). The previous example unpacks to the following: reserveRatio = 1/3 * tokenSupply³ / (tokenSupply² * tokenSupply) = 1/3

This is fun. From our curves we can also define a spread. Or we can use two separate curves to create this. Those curves can also be dynamic based on the reserveRatio!! Shitfuck, Set the controls for the heart of the sun!! 

We can do ICO's in this way also.

Note that bonding curves can be front run by miners but mitigated by implementing a gas limit. Also to note is that nesting bonded tokens will increase volatility, they would be akin to a derivative. As such implementers of bonding curves should think about the implications - one proposed solution is to limit a nesting reserve ratio.  
[Source](https://hackernoon.com/how-to-make-bonding-curves-for-continuous-token-models-3784653f8b17).

**Next article**

In continuous token models, we must ask who is the beneficiary of contributed ETH?
* No one (burning)
* Independent Dynamic (pre-paid)
* Voted Dynamic
* Multi-sig
* DAO Beneficary

Burning seems irrational as no one actually benefits. Best it go to someone doing something useful!?
Independents working rationally are perhaps more ideal (e.g. OpenZeppelin)?? Careful of feedback loops though; time locks or burning are possible soloutions. Voted dynamic is a ranked list, potentially of people fostering the token. Multi-sig can be combined with votes, they then hold decision over community. DAO is a multi-sig with range voting; however this reintroduces complexity that continuous token models seek to mitigate.

We can use these continuous models for curation as an early example. 
Another use would be if the projects making money externally then tokens could be issued as a dividend scheme.

Interestingly if we have a global namespace (like globalcooling.eth) we can combine it with a bonding curve to crate a network of value. Those creating platforms that accept globalcooling tokens are incentivised to align interest with those of network supporters. This is a Meme Market. Combine it with a TCR and you incentivise the list to curate itself. 

[[Source](https://media.consensys.net/exploring-continuous-token-models-towards-a-million-networks-of-value-fff153175776)] 

**Next article**

So let's apply all this to lists, AKA Token Curated Registries (TCR's) - the same model as curation markets just lists instead. This creates a liquid low barrier entry to market for curation and categorization OF ANYTHING. ETH in generates tokens, tokens burnt returns ETH, the amount of which is dependent on the type(s) of curves used. With a dual curve, the value of the list increases or decreases with usefulness. The better curated a list the higher its value until it reaches a point of marginal usefulness - at which point churn occurs. At this point, mitosis can occur or the churn can continue. [Source](https://medium.com/@simondlr/continuous-token-curated-registries-the-infinity-of-lists-69024c9eb70d)

**Next Article**

If we apply bonding to a namespace we can use the tokens to create schnelling points - attention hooks. If use is built for the tokens created then further value is created as demand for something other than a meme drives up the value - but what is good enough not to bother? What is the optimal curve of cost for a meme?  


[Source](https://media.consensys.net/hashtag-markets-mashing-together-reddit-schelling-points-tokenisation-autonomous-organisations-ceec3cd3baf0)





***

**References**

https://hackernoon.com/how-to-make-bonding-curves-for-continuous-token-models-3784653f8b17

https://medium.com/@simondlr/tokens-2-0-curved-token-bonding-in-curation-markets-1764a2e0bee5

https://medium.com/@simondlr/curation-markets-curved-bonding-update-02-april-2018-87c593d629c2

https://medium.com/@simondlr/solving-price-discovery-of-non-rivalrous-goods-with-curved-bonding-27b2186d55d5

https://media.consensys.net/hashtag-markets-mashing-together-reddit-schelling-points-tokenisation-autonomous-organisations-ceec3cd3baf0

Maximizing Novelty: The Potential Use of Blockchains in the Design of Sustainable Online Communities: https://docs.google.com/document/d/1o61nG-iWGd2TzMd6SudWrm8YN27ktjdcYnmZSA4PS8E/edit

Math on curved bonding: http://coders-errand.com/token_bonding_curves/

Greedy self interested ML modeling of boning curves: https://medium.com/incentivai/bonding-curve-simulation-using-incentivai-2b2bfe0c6400

Math of single curved bonding (equation design!!): https://medium.com/@wilsonplau/on-single-bonding-curves-for-continuous-token-models-a167f5ffef89