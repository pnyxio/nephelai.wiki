Nephelai (Νεφέλαι) is the code project supporting the Pnyx Trade Network. 

# pnyx.io (Πνύξ)

"the Athenians gathered on the Pnyx to host their popular assemblies, thus making the hill one of the earliest and most important sites in the creation of democracy"

Pnyx **is_a** network.

## The Internet of Value

Internet of Value is referred to as the public Internet being the authoritative storage of value as well as 
the medium on which it is exchanged. IoV was pioneered by the Bitcoin P2P cash system which introduced the concept of a decentralized authoritative 
ledger where each copy of the database management system applied ordered transactions directly
authorized by network edges; universal trust on client managed ledger correctness removes the need of 
intermediaries. And in fact Bitcoin started as a bold political statement from the cyberpunk hacker community 
against the establishment (financial institutions).

A major project that helped in shaping the IoV was Ethereum that takes advantage of computers treating code as datum for many respects 
and uses a VM as the decentralized state for storing "values" and scripts that operate on them; opening 
the doors to trusted computing and endless way to cooperate on value, trust, organizational units, politics and much more.

Being these grassroots technological advances so potentially disruptive of the status quo of human value relationship, 
they were welcomed with fear and curiosity from the economical, financial and political power.

Since Internet inception, this not the first revolution in industry. Open Source Software, telcos, information publishing, 
music, video and entertainment distribution, mass shopping, international good shipping, network service hosting, and the
financial system itself to an extent did witness shocks and earthquakes in the last 25 years determining a continuous fall
and rise of titans.

The lesson learnt from these happenings is the one from the great sociologist who 
introduced the term global village, Marshall Mc Luan: "the medium is the message". Basically technology is impossible to be shaped by power 
and its most interesting feature is how it shapes society and possibly any aspect of human life and culture.

So financial industry together with its sister in law, the international political system, is adopting the view of governing
and not contrasting the IoV, blending it into current regulation and moving at a fast pace toward a new point of equilibrium where today's main characters
on the stage will struggle agains challengers to still be the princes of the future.


## Business Networks

Business Networks are emerging as the result of industry embracing blockchain technology.
They could contribute a significant milestone on the road leading to the Internet of Value (IoV).
Their scope is to enable real world transactions among a variety of parties organized in application specific bundles for 
serving different trading context and scenarios.

Of course there is still plenty of room for disruptive innovation, still a sound agreement among big financial institutions 
on the reference architecture and key decision points exists, as an evolution of the business club (consortium) concept. 
And this is helping to shape market regulamentation, legal frameworks and part of fintech/regtech actors towards a common direction.

The key points driving this direction of development slightly off the Bitcoin Ethereum path are privacy and legal enforcement.

Privacy is achieved by sharding and obfuscating the decentralized ledgers on a need to know basis, where the need to know
is determined by direct participation in transactions, double spending prevention, regulamentatory compliance and assertion
of off ledger facts.

Legal enforcement is achieved by introducing features that allow business interactions to comply with existing rules about
dispute resolutions and fiscal and market structure compliance.

Since 2015 the whole financial industry started many experiments in order to identify and create technologies and systems
capable of running the existing market infrastructure. These combined efforts resulted so far in a global umbrella project
the Hyperledger consortium with open governance rules borrowed from the open source movement. Notable implementations of
the technology for running business networks are Hyperledger Fabric, Corda.net and J.P. Morgan Quorum. They basically share
the same vision with different technological choices that make them alternative. Pnyx is based on Corda, which claims to 
be able to manage just any financial use case reusing widely adopted technology stacks.

As may be made more clear later, cash transactions (payments) are a very important aspect over which trade offs need to be evaluated 
when building a business network. In this respect the Ripple liquidity network and its global payment standardization effort
the InterLedger Protocol (ILP), is considered a foundational asset for enabling pnyx features.




## Enter Corda

Corda is a decentralised database system in which nodes trust each other as little as possible.

### Features
* Smart contracts that can be written in Java and other JVM languages
* Flow framework to manage communication and negotiation between participants
* Peer-to-peer network of nodes
* "Notary" infrastructure to validate uniqueness and sequencing of transactions without global broadcast
* Enables the development and deployment of distributed apps called CorDapps
* Written in Kotlin, targeting the JVM


### Key Concepts

#### The network
* A Corda network is made up of nodes running Corda and CorDapps
* The network is permissioned, with access controlled by a doorman
* Communication between nodes is point-to-point, instead of relying on global broadcasts
* Corda networks are semi-private. Each network has a doorman service that enforces rules regarding the information that nodes must provide and the know-your-customer processes that they must complete before being admitted to the network.
* Business units are plain nodes
* Notaries guarantee the uniqueness, and possibility the validity, of ledger updates (aka double spending check) 
* Oracles: well-known services that sign transactions if they state a fact and that fact is considered to be true.

#### The ledger
* The ledger is subjective from each peer’s perspective
* Two peers are always guaranteed to see the exact same version of any on-ledger facts they share

#### Identity
* Identities in Corda can represent legal identities or service identities
* Identities are attested to by X.509 certificate signed by the Doorman or a well known identity
* Well known identities are published in the network map
* Confidential identities are only shared on a need to know basis
* Nodes must be able to verify the identity of the owner of a public key, which is achieved using X.509 certificates. 

When first run a node generates a key pair and submits a certificate signing request to the network Doorman service (see Network Permissioning). The Doorman service applies appropriate identity checks then issues a certificate to the node, which is used as the node certificate authority (CA). From this initial CA certificate the node automatically creates and signs two further certificates, a TLS certificate and a signing certificate for the node’s well known identity. Finally the node builds a node info record containing its address and well known identity, and registers it with the network map service.

#### States
* States represent on-ledger facts
* States are evolved by marking the current state as historic and creating an updated state
* Each node has a vault where it stores any relevant states to itself
* States are technically modeled according to Bitcoin UXTOs

#### Contracts
* A valid transaction must be accepted by the contract of each of its input and output states
* Contracts are written in a JVM programming language (e.g. Java or Kotlin)
* Contract execution is deterministic and its acceptance of a transaction is based on the transaction’s contents alone

In practice contracs are boolean functions that take the transaction as the only input and source of information. Thus are
deterministic and side effect free. Not to be confunded with Ethereum Start Contracts.

#### Transactions
* Transactions are proposals to update the ledger

A transaction proposal will only be committed if:
* It doesn’t contain double-spends
* It is contractually valid
* It is signed by the required parties

A transaction can contain any number of inputs and outputs of any type:

* They can include many different state types (e.g. both cash and bonds)
* They can be issuances (have zero inputs) or exits (have zero outputs)
* They can merge or split fungible assets (e.g. combining a $2 state and a $5 state into a $7 cash state)
Initially, a transaction is just a proposal to update the ledger. It represents the future state of the ledger that is desired by the transaction builder(s):


![alt text](https://docs.corda.net/head/_images/uncommitted_tx.png " ")



#### Flows

#### Consensus

#### Notaries

#### Time-windows

#### Oracles

#### Nodes

#### Tradeoffs








