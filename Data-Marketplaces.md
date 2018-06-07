[Ocean Protocol technical whitepaper](https://oceanprotocol.com/tech-whitepaper.pdf)

Two meta components:
Curation markets
Cryptographic proofs

Data hubs have:
1. Source​ – The exposure of available initial data assets.
2. Ingestion ​– Help onboard data assets into the ecosystem.
3. Processing ​– Transform, normalize, and consolidate assets, including cleansing,
normalization, and consolidation.
4. Persistence ​– Store the assets for use.
5. Consumption ​– Use the assets.
6. Discovery​ - Finding the assets.
7. Governance ​– Implement the ecosystem’s governing rules, including crypto-conditions.

Ocean plans top decentralise the above as illustrated:
![](https://github.com/JoshsRandomRepos/Resources/blob/master/Images/Ocean%20data%20flow.png?raw=true)

**Value/Liquidity** - Participants from multiple networks must be able to receive native tokens. Pegged bridges may help

**State/data**​ - there is a proof that a request that has been handled. If that proof has been
verified then it’s satisfied Ocean’s needs. PolkaDot for state, Truebit for proofs and IPLD [IPLD2018] for content-addressed data can help.

**The Core Protocol**
* Proof of data/services
* Curation Markets - List of data/services curation market data. Outcome is predicted, proving it creates Curated Proof Markets
* Pricing/Metadata - Fixed price, auction, free, as well as IP rights (ColaIP)
* Identity - Staked TCR 
* Chain maintenance - Store tokens, validate tx, store metadata/links etc.

**Market place**
* Top: Client ​is the data/service consumer
* Middle: Services ​include data/service providers/owners, referrers/curators, and verifiers.
* Bottom: Keepers ​are keepers (miners) of the blockchain network.
![](https://github.com/JoshsRandomRepos/Resources/blob/master/Images/OceanProtocol%20diagram.png?raw=true)

**Interaction**
Contract setup
* Client discovers service they want to use
* Client/Service setup agreements related to settlement, and execute/abort conditions
* Client agrees and stakes tokens in an escrow
* (Optional) A set of validators are chosen who verify the service proofs
* Contracts are signed and deployed on chain
Access Control and network consumption
* Client connects to service and authenticates
* Service auths client based on the on chain contract
* Upon auth client is granted access and consumes the service 
Verification and settlement
Continue from p15