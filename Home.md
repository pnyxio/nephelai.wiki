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

Upon commitment
*  The transaction's inputs are marked as historic, and cannot be used in any future transactions
* The transaction's outputs become part of the current state of the ledger

![alt text](https://docs.corda.net/head/_images/committed_tx.png " ")

#### Flows
* Flows automate the process of agreeing ledger updates
* Communication between nodes only occurs in the context of these flows, and is point-to-point

Built-in flows are provided to automate common tasks
* Notarising and recording a transaction
* Gathering signatures from counterparty nodes
* Verifying a chain of transactions
* Flows may last days, across node restarts and even upgrades.

![alt text](https://docs.corda.net/head/_images/flow-sequence.png " ")


#### Consensus
*  To be committed, transactions must achieve both validity and uniqueness consensus
* Validity consensus requires contractual validity of the transaction and all its dependencies (walking the chain)
* Uniqueness consensus prevents double-spends

![alt text](https://docs.corda.net/head/_images/validation-consensus.png " ")

#### Notaries
* Notaries prevent “double-spends”
* Notaries may optionally also validate transactions
* A network can have several notaries, each running a different consensus algorithm

#### Time-windows
* If a transaction includes a time-window, it can only be committed during that window
* The notary is the timestamping authority, refusing to commit transactions outside of that window
* Time-windows can have a start and end time, or be open at either end

#### Oracles
* A fact can be included in a transaction as part of a command
* An oracle is a service that will only sign the transaction if the included fact is true
* . Providing any additional transaction data to the oracle would constitute a privacy leak. Similarly, a non-validating notary only needs to see a transaction’s input states.
  To combat this, the transaction proposer(s) uses a Merkle tree to “tear off” any parts of the transaction that the oracle/notary doesn’t need to see before presenting it to them for signing
#### Nodes
* A node is JVM run-time with a unique network identity running the Corda software

The node has two interfaces with the outside world:
* A network layer, for interacting with other nodes
* RPC, for interacting with the node’s owner
* The node’s functionality is extended by installing CorDapps in the plugin registry

The core elements of the architecture are:

* A persistence layer for storing data
* A network interface for interacting with other nodes
* An RPC interface for interacting with the node’s owner
* A service hub for allowing the node’s flows to call upon the node’s other services
* A cordapp interface and provider for extending the node by installing CorDapps

The persistence layer has two parts:

* The vault, where the node stores any relevant current and historic states
* The storage service, where it stores transactions, attachments and flow checkpoints

Internally, the node has access to a rich set of services that are used during flow execution to coordinate ledger updates. The key services provided are:

* Information on other nodes on the network and the services they offer
* Access to the contents of the vault and the storage service
* Access to, and generation of, the node’s public-private keypairs
* Information about the node itself
* The current time, as tracked by the node

The node also has several CorDapps installed by default to handle common tasks such as:

* Retrieving transactions and attachments from counterparties
* Upgrading contracts
* Broadcasting agreed ledger updates for recording by counterparties

#### Tradeoffs
* Permissioned networks are better suited for financial use-cases
* Point-to-point communication allows information to be shared need-to-know
* A UTXO model allows for more transactions-per-second
* Having permissioned networks, meaning that participants are aware of who they are dealing with in every single transaction
* All code contracts are backed by a legal document describing the contract’s intended behavior which can be relied upon to resolve conflicts
* Standard JVM programming languages for the development of CorDapps
* Existing SQL databases
* Existing message queue implementations

### Interoperability Zones
Corda operates in larger networks that we call interoperability	zones. Such	networks are able to transact between any nodes	
in a point-to-point	manner. The	root of trust in an interoperability zone is the certificate authority’s root.
Corda uses this	technical reality to create a global interoperability zone. Only Corda achieves	this while retaining all
the privacy characteristics businesses demand.

### Business Networks
Within these zones business networks can form to create logical groupings of entities. Such 
networks can be governed by a set of rules and managed by business network operators.
Network operators can control membership. They can also enforce rules such as particular 
conditions for dispute resolution, determine what contracts are agreed upon, which notaries to 
utilize or other conditions that ensure conformity to the conditions of the operator.
Only Corda allows the nodes that participate in business networks to interoperate with nodes in 
the interoperability zone that are outside of these business networks. All other solutions trap 
their assets in the business networks due to the nature of their consensus mechanism and 
ledger design. Indeed, some solutions go even further and trap assets in subsets of their 
business networks.

### Oracles as Information Service Providers
In this open, interoperable network, transactions will require information to be provided to 
them in a verifiable manner. Verifiable and immutable data allows the smart contracts to 
execute in a deterministic manner. Such information can be provided by operators of Corda 
nodes in a capacity we call Oracles. Oracles provide information such as interest rates, 
exchange rates or any other information that forms a component of a contract. The information 
provided is signed ensuring the parties to the transaction can verify its source. It is immutable
giving the assurance both during the transaction, and in case of later audit or dispute, that it 
has remained untampered. Oracles operate in a commercial manner that assures they can 
receive payment for their services.  Oracle providers can deploy their Oracle services into one 
interoperability zone and service all business networks within that zone.  This provides a simple 
way for providers to capture a large opportunity with a fixed effort.


## Pnyx





