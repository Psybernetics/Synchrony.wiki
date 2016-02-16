The most essential data structure to the protocol is a dictionary of URL hashes containing dictionaries of content hashes, which contain lists of (timestamp, node_triple) pairs.

The RPC_APPEND operation is simply an insertion of a reference to yourself into the appropriate part of the outlined structure.



    {
        'src.psybernetics.org/': {
            'content_hash': [(ts,nodeple), (ts,nodeple)],
            'content_hash': [(ts,nodeple), (ts,nodeple)],
        }
    }

