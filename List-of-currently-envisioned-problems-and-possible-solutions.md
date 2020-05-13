1. The network should not have any single point of failure. Currently it have such a point in form of bootstrap group of nodes.    
It is probably impossible to have general solution, because first nodes to connect must know how to locate other nodes _somehow_, but these are possible partial solutions:
   1. Use well-known, public, unlikely to go away infrastructure(s) for bootstrap node discovery. Possible option is a public Kademlia network, e.g. [hyperswarm](https://pfrazee.hashbase.io/blog/hyperswarm). Maybe even use hyperswarm as a transport layer.
2. Routing message to its recipient currently done by replicating all new poemata and trying to decrypt each incoming poema. It is inefficient and only feasible with low traffic; but more efficient solution should not leak message metadata.
   1. Sender of mantra is not stated in the metadata, but can be inferred from its route. It can be hidden by onion routing, but onion routing require that several nodes are available in router role.
   2. Onion routing is not very suited for replicating a poema across the persistent-storage-capable nodes. One solution is to send mantra, onion-routed, to some exit node; then replicate the poema contained (w/o onion) across capable nodes.
   3. There are two scenarios for poema delivery to its recipient: pub/sub and pub/pull. In first, recipient first declares their interest in a topic; all poemata with a matching topic are sent to them after publication. In second, recipient asks storage nodes for already published poemata with a matching topic. In both cases, the topic is the metadata being leaked. In pub/sub scenario, it can be mitigated by making topics one-time (and exchanging topics with sender privately), but it makes pub/pull scenario too complex and leaky.
3. Multi-user private communication can leak connection between recepients. Even if a message is sent to each recepient separately, time correlation can reveal the connection.
   1. Randomized delays when sending the message to each recipient can be used against the time correlation attack, but does negatively affect usability.
4. Distributed storage is susceptible to spam and other malicious manipulation.
   1. Some form of consensus and/or proof-of-work protection?
5. Why storage nodes should store other's encrypted messages?
   1. There could be some form of award for message storage.
   2. There could be adjustable limits on the storage, e.g. maximum age.