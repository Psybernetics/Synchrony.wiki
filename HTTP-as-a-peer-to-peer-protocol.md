Given a variant of [kademlia](https://pdos.csail.mit.edu/~petar/papers/maymounkov-kademlia-lncs.pdf) that limits node ID generation to hashes of a nodes' combined IP, port and public key for the routing topology we can have clients retransmit the hypermedia objects they're comfortable with sharing.

The most essential data structure to the protocol is a mapping of hashed URLs to mappings of content hashes, which in turn contain lists of (timestamp, node_triple) pairs.

    {
        'src.psybernetics.org/': {
            'content_hash': [(ts,nodeple), (ts,nodeple)],
            'content_hash': [(ts,nodeple), (ts,nodeple)],
        }
    }

The **APPEND** operation simply inserts a reference to yourself in the appropriate part of the outlined structure.

This necessitates protection from actors who would flood the overlay network with malign content for reputable URLs. A great amount of research has been published in this area. Synchrony currently utilises an algorithm closely based on [EigenTrust++](www.cc.gatech.edu/~lingliu/papers/2012/XinxinFan-EigenTrust++.pdf), with tests available [here](https://github.com/Psybernetics/Trust-Toolkit).

In theory it may even be possible to turn popular media streaming sites into peer-to-peer media streaming sites just through incorporating something akin to this into browsers, where CDNs can be assisted by users who already have popular data.