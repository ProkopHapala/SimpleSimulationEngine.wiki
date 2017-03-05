## Short Term Road map
 - Few water molecules (3-8) relax by basin hopping and distinguush by hash-map accelerated comparison
 - `/python/test_Molecular.py` should be modified such that molecular geometry can be transfered easily
 - `/python/test_MolecularDist.py` should test comparison of cluster geometries with and without hashmap (compare speed and robustness)
 - optimize electrostatics by fast multipole method in `/python/test_Multipole.py`


## Mutation strategy
 - Move just single molecule - cost of such move is small since collision can be computed efficiently against pre-computed hash-map of all others
 - move the molecule along it's soft DOFs. These DOFs can be found by several ways
    - small elementar moves of the molecule (rotations, translations ... by 0.2A )
    - statistics of previously sampled configurations  
 - **Mutation box** - if mutation is bounded to rather small move (1.0-3.0A) of single molecule, it is enough to test collision just with subset of atoms inside that box, which is much faster than operation on all atoms.   