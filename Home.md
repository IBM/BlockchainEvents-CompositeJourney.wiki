# Short Name
Event Notifications from Blockchain

# Short Description
Build a Product Auction Network With Events

# Offering Type
Emerging Tech - Blockchain

# Introduction

Congrats! You have made it to the third in a series of journeys that teach you how to get up and going creating a Blockchain application. Now that you know how to create the Fabric Network and execute a smart contract on it, you are ready to learn how to emit events from a blockchain network and subscribe it from the external applications. Blockchain's trusted and immutable distributed ledger is the foundation for innovative business solutions. The secure, authenticated and verifiable business transactions are the key aspects of blockchain network. Sometimes external systems need to know when something happens to the shared ledger. Getting those notifications from the blockchain network is the topic for this pattern.

# Authors
- Ishan Gulhane

# Code
- https://github.com/IBM/BlockchainEvents-CompositeJourney.git

# Demo
N/A

# Video
https://youtu.be/vcOF3o2nNrk

# Overview

Imagine you have listed a car for sale in product auction network and you're dreading the effort you are going to have to undertake to keep track of the auction process for the car. Hyperledger composer provides a novel approach to automate the manual task of tracking the auction process by emitting event notifications. Transactions within the composer can be written to emulate CRUD operations on your assets to emit events when required. In this case, you could listen to "OfferEvent" event to get notified about the offers for the car and have a printer listen to "PrintBillOfSale" event to print details of the sale. This pattern is an extension of pattern to create smart contract amongst a set of participants in product auction network. In this pattern, you will learn how to emit events from blockchain network and subscribe it from the external applications.

## Flow

![Workflow](https://github.com/IBM/BlockchainEvents-CompositeJourney/blob/master/images/workflow.png)
* Start the Hyperledger Fabric Network
* Generate and Deploy the Business Network Archive
* Start and connect the composer rest server to deployed business network
* Start the Web Application

# Included Components
  * [Hyperledger Fabric V1.0](https://www.hyperledger.org/projects/fabric?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)
  * [Go](https://golang.org/)
  * [Docker](https://www.docker.com/get-docker)
  * [Docker Compose](https://docs.docker.com/compose/overview/)
  * [Node.js & npm](https://developer.ibm.com/code/technologies/node-js/)

# Technology

* [Blockchain](https://developer.ibm.com/code/technologies/blockchain/)
* [Hyperledger Fabric V1.0](https://www.hyperledger.org/projects/fabric?cm_mc_uid=56476701007714999647300&cm_mc_sid_50200000=1501558767)

# Links

* [Hyperledger Fabric](https://www.ibm.com/blogs/blockchain/category/blockchain-developers/hyperledger-fabric/)
* [Accelerating time to value](https://www.ibm.com/blogs/insights-on-business/government/fabric-composer-accelerating-blockchain-time-value/)
* [Create a To-do list using Hyperledger Fabric V1.0](https://developer.ibm.com/code/journey/create-a-to-do-list-app-using-blockchain/)
* [Deploy an Asset Transfer App on Hyperledger Fabric V1.0](https://developer.ibm.com/code/journey/deploy-an-asset-transfer-app-using-blockchain/)
* [Decentralized energy with Hyperledger Composer](https://developer.ibm.com/code/journey/decentralized-energy-hyperledger-composer/)
* [Create your first Blockchain network using Hyperledger Composer](https://developer.ibm.com/code/journey/build-a-blockchain-network/)
* [Integrate your Blockchain with anything using Hyperledger Composer and NodeRed](https://medium.com/@CazChurchUk/integrate-your-blockchain-with-anything-using-hyperledger-composer-and-nodered-4226676f7e54)

## Blog post

Blockchain at the highest level is a trusted distributed ledger with a set of shared business processes. The core functionality of blockchain is to store data in encrypted form, with an audit trail, distributed across all peers in the network, with consensus among the peers in the network. In blockchain network, smart contracts describe the rules that govern a transaction. These are the self-executing contracts that help to trade valued assets in a transparent, conflict-free way while avoiding the services of a middleman. With Hyperledger composer you can write a contract that emulates CRUD operations on your assets to emit events when required. The external systems or participants within the network can use the result of execution of contracts to execute some action or get updated information about the ledger. For example, you may have to print a bill of sale when a product is sold. A printer could listen for a "PrintBillOfSale" event, and automate that task. Another common application of event notifications for creating a dashboard to display updates in the ledger. Our new pattern,[Name] shows how blockchain network emits event and how the external applications subscribe to them to update the dashboards for participants.