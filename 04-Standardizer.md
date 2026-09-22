```python
from chemaxon.io import import_mol
from chemaxon.standardizer import Standardizer

toluol = import_mol('toluol')
toluol
```




    
![svg](04-Standardizer_files/04-Standardizer_0_0.svg)
    




```python
Standardizer('aromatize').standardize(toluol)
```




    
![svg](04-Standardizer_files/04-Standardizer_1_0.svg)
    




```python
mol2 = import_mol('[NH3+]C1=C([O-])C=CC([O-])=C1')
mol2
```




    
![svg](04-Standardizer_files/04-Standardizer_2_0.svg)
    




```python
Standardizer('neutralize..aromatize').standardize(mol2)
```




    
![svg](04-Standardizer_files/04-Standardizer_3_0.svg)
    




```python
mol3 = import_mol('[Na+].[O-]C(=O)C1=CC=CC=C1')
mol3
```




    
![svg](04-Standardizer_files/04-Standardizer_4_0.svg)
    




```python
Standardizer('stripsalts').standardize(mol3)
```




    
![svg](04-Standardizer_files/04-Standardizer_5_0.svg)
    




```python
viagra = import_mol('viagra')

Standardizer('clean3d').standardize(viagra)
```




    
![svg](04-Standardizer_files/04-Standardizer_6_0.svg)
    




```python
Standardizer('clean3d..aromatize').standardize(viagra)
```




    
![svg](04-Standardizer_files/04-Standardizer_7_0.svg)
    




```python
Standardizer('clean3d..aromatize..clean2d').standardize(viagra)
```




    
![svg](04-Standardizer_files/04-Standardizer_8_0.svg)
    




```python
Standardizer('replaceatoms:queryatom=C:replaceatom=[Si]').standardize(viagra)
```




    
![svg](04-Standardizer_files/04-Standardizer_9_0.svg)
    




```python
with open('../mol_w_sgroups.mol', 'r') as file:
    mol_str = file.read()

mol_w_sgroups = import_mol(mol_str)
mol_w_sgroups
```




    
![svg](04-Standardizer_files/04-Standardizer_10_0.svg)
    




```python
Standardizer('ungroupsgroups').standardize(mol_w_sgroups)
```




    
![svg](04-Standardizer_files/04-Standardizer_11_0.svg)
    




```python
Standardizer('ungroupsgroups..aromatize').standardize(mol_w_sgroups)
```




    
![svg](04-Standardizer_files/04-Standardizer_12_0.svg)
    



Using XML configuration for standardizer:


```python
from chemaxon.io import import_mol
from chemaxon.standardizer import Standardizer

configFile = 'path/to/my_config.xml'
with open(configFile) as config:
    standardizer = Standardizer(config)
    mol = import_mol('[H].[H]C1=C([H])C([H])=C([H])C([H])=C1[H]')
    standard_mol = standardizer.standardize(mol)
```
