The most essential data structure to the protocol is a mapping of hashed URLs to mappings of content hashes, which in turn contain lists of (timestamp, node_triple) pairs.

    {
        'src.psybernetics.org/': {
            'content_hash': [(ts,nodeple), (ts,nodeple)],
            'content_hash': [(ts,nodeple), (ts,nodeple)],
        }
    }

The **APPEND** operation simply inserts a reference to yourself in the appropriate part of the outlined structure.

This necessitates protection from actors who would flood the overlay network with malign content for reputable URLs. A great amount of research has been published in this area. Synchrony currently utilises an algorithm closely based on [EigenTrust++](www.cc.gatech.edu/~lingliu/papers/2012/XinxinFan-EigenTrust++.pdf), with tests available [here](https://github.com/Psybernetics/Trust-Toolkit).