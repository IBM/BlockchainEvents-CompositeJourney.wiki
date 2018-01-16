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

Extend your Blockchain Application with Event Notification

Have you ever wondered how fo I extend my Blockchain application with event handling?  Well, today is your lucky day because we have a solution for you.  For those who have been under a rock for the last year, Blockchain at the highest level, is a trusted distributed ledger with a set of shared business processes. The core functionality of blockchain is to store data in encrypted form, with an audit trail, distributed across all peers in the network, with consensus among the peers in the network. 

In blockchain network, smart contracts describe the rules that govern a transaction.   Consider an example most people can relate to.  I recently received a snail mail from my auto dealer telling me that the airbag in my car has a faulty part. Hence, I need to take my car in to have the dealer put in a fix.  You can imagine that there was a process and a set of participants that communicated with each other before I got this mail.  There was the original supplier who communicated with the manufacturer who ultimately had to communicate with myself, the buyer. But how did they know I was the owner; as I bought this car used – so was not the original owner.  How can you automate this process and ensure no errors are introduced along the way.  Remember, Blockchain offers a built in audit trail distributed across all peers in a network.  So this helps with ensuring accuracy.  Now onto automation! Wouldn’t it be nice to have a notification issued as soon as a part is found to be faulty so the manufacturer could take immediate action?   Using blockchain, in this instance, this event can be codified as part of a smart contract so that when the supplier discovers a fault the smart contract automatically kicks in, sends a notification that all parties have agreed on, and puts a record of the fault discovery on a blockchain.  With Hyperledger composer you can write a contract that emulates CRUD operations on your assets to emit events when required. The external systems or participants within the network can use the result of execution of contracts to execute some action or get updated information about the ledger. For example, the manufacturer identified the issue with my airbag and through Blockchain triggered an event to the manufacture who immediate triggered and event to have mail sent to all owners of the affected automobile.  The, Build a Product Auction Network With Events, [pattern](https://github.com/IBM/BlockchainEvents-CompositeJourney) demonstrates how a blockchain network emits events to external applications that subscribe to those respective events.  As a result, dashboards are updated for all participants hence notifying them of a change.  If you are ambitious, check out another [implementation](http://www.kevinhoyt.com/2017/09/29/event-notifications-from-blockchain/) of inserting events into your Blockchain application.

Blockchain has revolutionized implementing automation and no-cost trust enforcement. See how you can digitize these processes and subsequently reduce cost, time and risk in your place of work. 