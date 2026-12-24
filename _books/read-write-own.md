---
title: "Read Write Own: Building the Next Era of the Internet"
author: "Chris  Dixon"
shelf: "read"
finished: "2025-06-09"
rating: 2
pages: 320
published: "2024"
isbn: "9780593731383"
goodreads_id: "178628338"
cover: "/assets/img/library/books/178628338.jpg"
---

The University I am attending has a blockchain club that I started going to this last semester. I have only been to a handful of meetings but it has been a ton of fun learning about the general technology and the use cases, alongside the math and technical side of it. However, I know very little so I thought I would pick up this book to learn more. Unfortunately, this book was heavy on, "Decentralization is awesome and Web 2.0 is outdated!" and light on, "On-chain governance is a process in which token holders explicitly vote on proposals to a network."

But I was still able to get some solid notes out of this book so here is a dump:

**Introduction**

With a traditional computer, the hardware dictates the software. While this might not seem like an issue, the hardware must be *owned* by an entity. Since an entity owns it, they have property rights over it and may dictate the rules according to their own whim.

Unlike a traditional computer, blockchains reverse the power-relationship: the software dictates the hardware. This is widely impactful because software can establish inviolable rules and create software-enforced commitments to its users. When software is written and implemented, the users know exactly how the software will function in the future: it is not up to the whims of the property owner but set-in-stone with the laws of the software.

Chris Dixon's central issue: how do we prevent internet consolidation?

The internet began as an open field for boundless creativity; a democratic and decentralized haven for artists, entrepreneurs, and much more. However, as the internet grew, Big Tech began to dominate: power was being dispersed to the hands of the few. With this in mind, blockchain technology unfolds a reign of opportunity that will disrupt the current power dynamics and allow the users--the ones building on top of the consolidating networks--to hold control.

**A Protocol Stack**

1. The bottom layer: the physical layer (servers, phones, pcs).  
2. The middle layer: the networking/internet layer (defines formatting, addressing, and routing).  
3. The top layer: the application layer (two protocols chiefly define this layer: email (SMTP) and web (HTTP/HML)). Programmers codified the top layer to include various email clients and web browsers.

Along with the protocol stack is the domain name service (DNS). Rather than having to search 198.35.36.96 (this is an example of an IP address) to access Wikipedia, the user is able to type in wikipedia.org and be redirected towards the correct website.

These protocols must remain unopinionated due to regional and cultural different. Instead of the protocols themselves policing the internet, the users, clients, and services built on the networks police. As Dixon writes,

> "If you operate an illegal website, domain name registrars and web hosting companies will take it down. Search engines will de-index it. The sprawling community of software developers, app and website makers, tech companies, and international bodies that governs the web will exile it."

**Corporate Networks**

In contrast to protocol networks are corporate networks. The latter of the networks is governed by corporations, hence the name, are anything built on top of them is subject to corporate control (remember the Reddit API fiasco).

Dixon showcases an example similar to that of Reddit's:

> "Microsoft wanted third-party application developers to build on Windows, but it didn't want individual applications to get too popular. When an app started doing well, Microsoft would bundle a free version with Windows, as it did with its Microsoft-branded media player, email client, or... internet browser. From a profit maximization perspective, the best outcome for a platform like Windows would be to have lots of smaller complements with weak, fragmented power, but for the sum of those complements to make the platform more valuable as a whole."

However, eventually, the network growth begins to slow down and the larger networks stop interoperating. For example, take two networks: A and B. A has 10 nodes and B has 20 nodes. If the two networks interoperate, the larger network will grow to 30 nodes. If we assume Metcalfe's law (the value of a network is the square of the number of nodes), then the larger network's value is 900. Network A grew from a value of 100 to a value of 900 while Network B grew from a value of 400 to a value of 900. A has grown 9 times as valuable, while B has only grown 2.25 times as valuable.

In this case, the moment a network has maximum leverage is the same moment it cuts ties with other networks: "Why boost potential competitors?"

Moreover, the corporate network model is subject to hidden, for-profit ventures. As a company, it does not always make sense for the business model to be accessible to the public as all action is subject to scrutiny and skepticism. Management will change; thus, values and intent will change.

**Understanding Blockchain Technology**

Satoshi Nakamoto wrote in the 2008 Bitcoin white paper, describing Bitcoin as, "an electronic payment system based on cryptographic proof instead of trust, allowing any two willing parties to transact directly with each other without the need for a trusted third party." To remove the third party, a system must be able to run computations independently; or, in other words, it must rely on a new type of computer: a blockchain.

A computer is, "an abstraction, defined by what they do rather than what they're made of." Making note of Alan Turing's definition of a computer, a computer is a state machine consisting of two parts: the first part being a location to store information and the second part being a means to modify the stored information.

Nakamoto suggested a software-based computer, rather than a physical computer. Similar to a virtual machine, blockchains extend the meaning of a computer to a broader software-based definition.

By design, blockchains are resistant to alteration. Using cryptographic math and game theory, blockchains work similar to a ledger with two columns: the first column lists unique digital signatures and the second column lists amount of bitcoin. During each state transition, the validators ensure that each transaction includes an appropriate digital signature. Alongside ensuring each transaction, the validators make sure any commitments are upheld (in the case of Bitcoin, this would be that there is no more than 21 million bitcoins). After each transition, the validators cast their vote for a new state.

To ensure that spam would not overwhelm the network, Nakamoto developed proof of work (PoW): to vote on the next state, miners would need to perform computational work that depends on factors such as energy and power. Contrary to the PoW system, most other blockchains have another form of validation called proof of stake (PoS). With a PoS system, validators stake collateral and if they are caught lying or proposing conflicting state transitions, their collateral is slashed.

**Why do blockchains matter?**

Blockchains are...  
1. Democratic: anyone with an internet connection can access a blockchain and no one is put above another.  
2. Transparent: ledgers are public and can be audited at any moment.  
3. Committed: the code used to run a blockchain is immutable.

**Tokens**

The technical definition of a token is a data structure that tracks quantities, permissions, and other metadata for users on a blockchain. A more practical definition is that tokens represent the digital ownership of photographs, music, text, code, game items, voting power, and much more. Tokens allow for ownership, and ownership allows for control.

When Twitter changed to X, the individual that owned the handle @x was reprieved of it with little to no compensation (Twitter offered some merchandise). Events such as this showcase that even though you may think you "own" something on a corporate network, it is ultimately the corporation that owns the asset.

Tokens come in two forms: fungible and non-fungible. Fungible tokens are tokens that can be interchanged with one another (bitcoin, ether, etc.). Non-fungible tokens are unique in that there is only one of that specific token.

In terms of fungible tokens, one of the primary use-cases is within the financial sector. For example, stable coins is a set of cryptocurrency that are currency-pegged. USDC is an example of a stable coin that is fiat-backed and one USDC equals one U.S. dollar. While this is important within the states, it is particularly useful in countries ridden with hyperinflation. Instead of holding a hyperinflated currency, one can hold USDC that is more stable.

In terms of non-fungible tokens, the leading feature is in its name: non-fungible. When a digital asset is a token (owned and controlled) and it is non-fungible (unique), it births a wide variety of use-cases that range from identification to exclusivity.

**Blockchain Governance**

In governing blockchain technology, two approaches exist: off-chain governance and on-chain governance.  
1. Off-chain governance is best described as another form of protocol network governance in which the network is run by a coalition of developers, users, and the rest of the community.  
2. On-chain governance is the newest approach in which token holders explicitly vote on proposals to the network. Sometimes networks include a second line of defense and separation in which they address the vote via two groups. The first is a group consisting of respectable community members; the second is a group of general token holders.

**Token Regulation**

Ideas and opinions on regulating tokens is widespread, but one of the more popular discussions is with respect to securities laws. Essentially, securities laws attempt to equalize monopolies of information. For example, "Security regulations are designed to ensure that Apple fully discloses material information in a timely manner to the general public, thereby reducing or eliminating any potential information asymmetries." This is of interest to some because if a management team knows something before the general public knows, they can utilize this information to their benefit and bet on a stock.

The issue with automatically applying securities laws to tokens is that many of the these laws were written pre-blockchain, or better yet, pre-internet. Dixon argues that for tokens to achieve their designated potential, securities laws must not be applied. Much of this argument focuses on the fact that tokens are built on decentralization and regulation would contradict this inherent tenant.

An even more extreme view on tokens is the illegalization of them completely. However, to make tokens illegal is to disrupt blockchain technology so widely that it would make most blockchains utterly useless. Ownership entails the ability to buy, sell, and trade.
