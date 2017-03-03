## Short Term Road map
 - Few water molecules (3-8) relax by basin hopping and distinguush by hash-map accelerated comparison
 - `/python/test_Molecular.py` should be modified such that molecular geometry can be transfered easily
 - `/python/test_MolecularDist.py` should test comparison of cluster geometries with and without hashmap (compare speed and robustness)
 - optimize electrostatics by fast multipole method in `/python/test_Multipole.py`


## Mutation strategy
 - Move just single molecule - cost of such move is small since collision can be computed efficiently against pre-computed hash-map of all others
 - move the molecule along it's soft DOFs 