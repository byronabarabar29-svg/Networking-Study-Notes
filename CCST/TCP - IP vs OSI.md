#Networking 03-12-2026

--- 
Because [[Transport Protocol]]/[[IP]] is the protocol suite in use for internet communications, why do we need to learn the [[OSI Model]] as well?

The [[TCP-IP MODEL]] is a method of visualizing the interactions of the various [[PROTOCOLS]] that make up the [[Transport Protocol]]/[[IP]] protocol suite. It does not describe general functions that are necessary for all networking communications. It describes the networking functions specific to those [[PROTOCOLS]] in use in the [[Transport Protocol]]/[[IP]] protocol suite. For example, at the [[NETWORK ACCES LAYER]], the [[Transport Protocol]]/[[IP]] protocol suite does not specify which [[PROTOCOLS]] to use when transmitting over a physical medium, nor the method of encoding the signals for transmission. OSI [[Layers]] 1 and 2 discuss the necessary procedures to access the media and the physical means to send data over a network.

The [[PROTOCOLS]] that make up the [[Transport Protocol]]/[[IP]] protocol suite can be described in terms of the OSI [[Reference Model]]. The functions that occur at the [[INTERNET LAYER]] in the [[Transport Protocol]]/[[IP]] model are contained in the [[Network Layer]] of the [[OSI Model]], as shown in the figure. The [[TRANSPORT LAYER]] functionality is the same between both models. However, the network access layer and the [[APPLICATION LAYER]] of the [[TCP-IP MODEL]] are further divided in the [[OSI Model]] to describe discrete functions that must occur at these [[Layers]].
![[[[Layers]]]]

The key similarities are in the transport and network [[Layers]]; however, the two models differ in how they relate to the [[Layers]] above and below each layer:

- OSI [[Network Layer]], the [[Network Layer]], maps directly to the [[Transport Protocol]]/[[IP]] [[INTERNET LAYER]]. This layer is used to describe [[PROTOCOLS]] that address and route messages through an internetwork.
- OSI Layer 4, the [[TRANSPORT LAYER]], maps directly to the [[Transport Protocol]]/[[IP]] [[TRANSPORT LAYER]]. This layer describes general services and functions that provide ordered and reliable delivery of data between source and destination hosts.
- The [[Transport Protocol]]/[[IP]] [[APPLICATION LAYER]] includes several [[PROTOCOLS]] that provide specific functionality to a variety of end user applications. The [[OSI Model]] [[Layers]] 5, 6, and 7 are used as references for application software developers and vendors to produce applications that operate on networks.
- Both the [[Transport Protocol]]/[[IP]] and OSI models are commonly used when referring to [[PROTOCOLS]] at various [[Layers]]. Because the [[OSI Model]] separates the [[Data Link Layer]] from the [[Physical Layer]], it is commonly used when referring to these lower [[Layers]].