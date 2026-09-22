### **Calculating physico-chemical properties**

Currently available calculations: https://apidocs.chemaxon.com/python_api/apidocs/chemaxon/calculations.html


```python
from chemaxon.io import import_mol
from chemaxon.calculations import logp, logd, pka, hlb

mol = import_mol('CC(=O)NC1=CC=C(O)C=C1') # paracetamol

print('logP:        ', logp(mol))
print('logD[pH 9.0]:', logd(mol, ph=9.0))
print('pKa:         ', pka(mol))
print('hlb:         ', hlb(mol))
```

    logP:         0.92
    logD[pH 9.0]: 0.8
    pKa:          [atom: 3,  pka: 16.65 (ACIDIC)], [atom: 8,  pka: 9.46 (ACIDIC)], [atom: 2,  pka: -4.36 (BASIC)], [atom: 8,  pka: -5.94 (BASIC)]
    hlb:          14.14



```python
from chemaxon.io import import_mol
from chemaxon.calculations import pka

mol = import_mol('aspirin')

pka_result = pka(mol)
pka_result.mol
```




    
![svg](02-Calculators_files/02-Calculators_2_0.svg)
    



### **Visualizing atom-index-based results**

Many calculations return a value for every atom (e.g. `pka_result.pka_values` above).
Function `visualize_atom_values` renders such per-atom results as an SVG image placing each
value next to its atom. Required parameters are the molecule and the result list. The result list 
should consist of objects containing an `atom_index` field and one or more fields containing int or double results. Since `pka_values`
isn't rounded, it can be rounded by setting the `precision` parameter (default value is `2`).


```python
from IPython.display import SVG
from chemaxon.io import visualize_atom_values
from chemaxon.calculations import AtomDoubleValue

SVG(visualize_atom_values(mol,  pka_result.pka_values, precision=2))
```




    
![svg](02-Calculators_files/02-Calculators_4_0.svg)
    



When the result list carries more than one value per atom (e.g. `ChargeValue` has both
`formal_charge` and `total_charge`), the `value_attribute` parameter should be used to pick the one to display:


```python
from chemaxon.calculations import charge_by_atoms, ChargeValue

charge_result = charge_by_atoms(mol)
SVG(visualize_atom_values(mol, charge_result.charge_values, value_attribute='total_charge', precision=3))
```




    
![svg](02-Calculators_files/02-Calculators_6_0.svg)
    



Visualized result can be exported to svg file as well using standard python functions: 


```python
svg_content = visualize_atom_values(mol, charge_result.charge_values, value_attribute='total_charge', precision=3)
with open("aspirinCharge.svg", "w") as f: f.write(svg_content)
```


```python
import sys

!{sys.executable} -m pip install matplotlib
```


```python
from chemaxon.calculations import logd_ph_range, PhRange
import matplotlib.pyplot as pyplt

res = logd_ph_range(import_mol('aspirin'), PhRange(0, 14, 0.5))
pyplt.plot([r.ph for r in res],[r.logd for r in res])
pyplt.title('logD by pH')
pyplt.xlabel('pH')
pyplt.ylabel('logD')
```




    Text(0, 0.5, 'logD')




    
![png](02-Calculators_files/02-Calculators_10_1.png)
    


### **Chemical Terms**

Please note that Chemaxon Python API **does not support** all available [Chemical Terms](https://docs.chemaxon.com/display/docs/chemical-terms_functions-by-categories.md) functions. Check the documentation for details.


```python
from chemaxon.calculations import evaluate

print('Formula:   ', evaluate(mol, 'formula()'))
print('Atom count:', evaluate(mol, 'atomCount()'))
print('Ring count:', evaluate(mol, 'ringCount()'))
print('Fsp3:      ', evaluate(mol, 'fsp3()'))
print('logP:      ', evaluate(mol, 'logP()'))
print('logS:      ', evaluate(mol, 'logS()'))
```

    Formula:    C9H8O4
    Atom count: 21
    Ring count: 1
    Fsp3:       0.1111
    logP:       1.2548
    logS:       -1.8489


#### **Tautomer region of warfarin**


```python
warfarin = import_mol('warfarin')
import_mol(evaluate(warfarin, 'molFormat(genericTautomer(), "smarts")'))
```




    
![svg](02-Calculators_files/02-Calculators_14_0.svg)
    



### **Calculating properties for a set of molecules**


```python
import sys

!{sys.executable} -m pip install pandas matplotlib
```


```python
import pandas

mols = pandas.read_table('../nci1000.smiles', names=['SMILES', 'NCI_ID'])
mols
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>SMILES</th>
      <th>NCI_ID</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC1=CC(=O)C=CC1=O</td>
      <td>1</td>
    </tr>
    <tr>
      <th>1</th>
      <td>S(SC1=NC2=CC=CC=C2S1)C3=NC4=C(S3)C=CC=C4</td>
      <td>2</td>
    </tr>
    <tr>
      <th>2</th>
      <td>OC1=C(Cl)C=C(C=C1[N+]([O-])=O)[N+]([O-])=O</td>
      <td>3</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[O-][N+](=O)C1=CNC(=N)S1</td>
      <td>4</td>
    </tr>
    <tr>
      <th>4</th>
      <td>NC1=CC2=C(C=C1)C(=O)C3=C(C=CC=C3)C2=O</td>
      <td>5</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>995</th>
      <td>OC(=O)CN(CC(O)=O)CC1=CC=CC=C1</td>
      <td>1003</td>
    </tr>
    <tr>
      <th>996</th>
      <td>CC(C)N(CC(O)=O)CC(O)=O</td>
      <td>1004</td>
    </tr>
    <tr>
      <th>997</th>
      <td>C1=CC=C(C=C1)C=NC(N=CC2=CC=CC=C2)C3=CC=CC=C3</td>
      <td>1005</td>
    </tr>
    <tr>
      <th>998</th>
      <td>CC(C)(C)C[C]1(C)NC(=O)NC1=O</td>
      <td>1006</td>
    </tr>
    <tr>
      <th>999</th>
      <td>CCOC(=O)C(C(C)C)C(=O)OCC</td>
      <td>1007</td>
    </tr>
  </tbody>
</table>
<p>1000 rows × 2 columns</p>
</div>




```python
mols['LOGP'] = mols.apply(lambda row: round(logp(import_mol(row['SMILES'])), 2), axis = 'columns')
mols['LOGD[3.0]'] = mols.apply(lambda row: logd(import_mol(row['SMILES']), ph=3.0), axis = 'columns')
mols['LOGD[7.4]'] = mols.apply(lambda row: logd(import_mol(row['SMILES']), ph=7.4), axis = 'columns')
mols['LOGD[11.0]'] = mols.apply(lambda row: logd(import_mol(row['SMILES']), ph=11.0), axis = 'columns')
mols
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>SMILES</th>
      <th>NCI_ID</th>
      <th>LOGP</th>
      <th>LOGD[3.0]</th>
      <th>LOGD[7.4]</th>
      <th>LOGD[11.0]</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC1=CC(=O)C=CC1=O</td>
      <td>1</td>
      <td>1.24</td>
      <td>1.24</td>
      <td>1.24</td>
      <td>1.24</td>
    </tr>
    <tr>
      <th>1</th>
      <td>S(SC1=NC2=CC=CC=C2S1)C3=NC4=C(S3)C=CC=C4</td>
      <td>2</td>
      <td>6.22</td>
      <td>6.22</td>
      <td>6.22</td>
      <td>6.22</td>
    </tr>
    <tr>
      <th>2</th>
      <td>OC1=C(Cl)C=C(C=C1[N+]([O-])=O)[N+]([O-])=O</td>
      <td>3</td>
      <td>2.15</td>
      <td>1.96</td>
      <td>0.25</td>
      <td>0.25</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[O-][N+](=O)C1=CNC(=N)S1</td>
      <td>4</td>
      <td>-0.22</td>
      <td>-1.69</td>
      <td>-0.27</td>
      <td>-0.33</td>
    </tr>
    <tr>
      <th>4</th>
      <td>NC1=CC2=C(C=C1)C(=O)C3=C(C=CC=C3)C2=O</td>
      <td>5</td>
      <td>2.09</td>
      <td>2.04</td>
      <td>2.09</td>
      <td>2.09</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>995</th>
      <td>OC(=O)CN(CC(O)=O)CC1=CC=CC=C1</td>
      <td>1003</td>
      <td>-2.08</td>
      <td>-2.08</td>
      <td>-5.27</td>
      <td>-6.17</td>
    </tr>
    <tr>
      <th>996</th>
      <td>CC(C)N(CC(O)=O)CC(O)=O</td>
      <td>1004</td>
      <td>-3.16</td>
      <td>-3.92</td>
      <td>-6.30</td>
      <td>-6.31</td>
    </tr>
    <tr>
      <th>997</th>
      <td>C1=CC=C(C=C1)C=NC(N=CC2=CC=CC=C2)C3=CC=CC=C3</td>
      <td>1005</td>
      <td>5.72</td>
      <td>5.72</td>
      <td>5.72</td>
      <td>5.72</td>
    </tr>
    <tr>
      <th>998</th>
      <td>CC(C)(C)C[C]1(C)NC(=O)NC1=O</td>
      <td>1006</td>
      <td>1.19</td>
      <td>1.19</td>
      <td>1.19</td>
      <td>0.04</td>
    </tr>
    <tr>
      <th>999</th>
      <td>CCOC(=O)C(C(C)C)C(=O)OCC</td>
      <td>1007</td>
      <td>2.02</td>
      <td>2.02</td>
      <td>2.02</td>
      <td>2.02</td>
    </tr>
  </tbody>
</table>
<p>1000 rows × 6 columns</p>
</div>




```python
mols.hist(['LOGP', 'LOGD[3.0]', 'LOGD[7.4]', 'LOGD[11.0]'], bins=50)
```




    array([[<Axes: title={'center': 'LOGP'}>,
            <Axes: title={'center': 'LOGD[3.0]'}>],
           [<Axes: title={'center': 'LOGD[7.4]'}>,
            <Axes: title={'center': 'LOGD[11.0]'}>]], dtype=object)




    
![png](02-Calculators_files/02-Calculators_19_1.png)
    


### **ADMET predictors**

There are four endpoints available in the Chemaxon Python API falling into the ADMET predictions category: _herg_classifiaction_, _herg_activity_, _bbb_ (Blood-Brain Barrier) and _cns_mpo_ (CNS Multiparameter Optimisation).


```python
from chemaxon.calculations import herg_classification, herg_activity, bbb, cns_mpo

print(str(mol), ' (aspirin)')
print()
print('HERG classification:', 'SAFE' if herg_classification(mol).classification == 0 else 'TOXIC')
print('HERG activity:      ', herg_activity(mol).value)
print('BBB score:          ', bbb(mol).score)
print('CNS MPO score:      ', cns_mpo(mol).score)
```

    CC(=O)OC1=CC=CC=C1C(O)=O |c:6,8,t:4|  (aspirin)
    
    HERG classification: SAFE
    HERG activity:       3.788064026672559
    BBB score:           4.050916887199017
    CNS MPO score:       5.75



```python
mols_admet = pandas.read_table('../nci50.smiles', names=['SMILES', 'NCI_ID'])

mols_admet['HERG classification'] = mols_admet.apply(lambda row: 'SAFE' if herg_classification(import_mol(row['SMILES'])).classification == 0 else 'TOXIC', axis = 'columns')
mols_admet['HERG activity'] = mols_admet.apply(lambda row: herg_activity(import_mol(row['SMILES'])).value, axis = 'columns')
mols_admet['BBB score'] = mols_admet.apply(lambda row: bbb(import_mol(row['SMILES'])).score, axis = 'columns')
mols_admet['CNS MPO score'] = mols_admet.apply(lambda row: cns_mpo(import_mol(row['SMILES'])).score, axis = 'columns')

mols_admet
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>SMILES</th>
      <th>NCI_ID</th>
      <th>HERG classification</th>
      <th>HERG activity</th>
      <th>BBB score</th>
      <th>CNS MPO score</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC1=CC(=O)C=CC1=O</td>
      <td>1</td>
      <td>SAFE</td>
      <td>3.527087</td>
      <td>4.402743</td>
      <td>5.707000</td>
    </tr>
    <tr>
      <th>1</th>
      <td>S(SC1=NC2=CC=CC=C2S1)C3=NC4=C(S3)C=CC=C4</td>
      <td>2</td>
      <td>SAFE</td>
      <td>5.288656</td>
      <td>4.511565</td>
      <td>3.289000</td>
    </tr>
    <tr>
      <th>2</th>
      <td>OC1=C(Cl)C=C(C=C1[N+]([O-])=O)[N+]([O-])=O</td>
      <td>3</td>
      <td>SAFE</td>
      <td>3.994468</td>
      <td>2.900463</td>
      <td>5.199667</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[O-][N+](=O)C1=CNC(=N)S1</td>
      <td>4</td>
      <td>SAFE</td>
      <td>3.931435</td>
      <td>2.691684</td>
      <td>5.500000</td>
    </tr>
    <tr>
      <th>4</th>
      <td>NC1=CC2=C(C=C1)C(=O)C3=C(C=CC=C3)C2=O</td>
      <td>5</td>
      <td>SAFE</td>
      <td>4.450256</td>
      <td>5.024654</td>
      <td>5.455111</td>
    </tr>
    <tr>
      <th>5</th>
      <td>OC(=O)C1=C(C=CC=C1)C2=C3C=CC(=O)C(=C3OC4=C2C=C...</td>
      <td>6</td>
      <td>SAFE</td>
      <td>4.978091</td>
      <td>3.096815</td>
      <td>3.817072</td>
    </tr>
    <tr>
      <th>6</th>
      <td>CN(C)C1=C(Cl)C(=O)C2=C(C=CC=C2)C1=O</td>
      <td>7</td>
      <td>SAFE</td>
      <td>3.972201</td>
      <td>5.246618</td>
      <td>5.869000</td>
    </tr>
    <tr>
      <th>7</th>
      <td>CC1=C(C2=C(C=C1)C(=O)C3=CC=CC=C3C2=O)[N+]([O-])=O</td>
      <td>8</td>
      <td>SAFE</td>
      <td>4.716067</td>
      <td>4.873092</td>
      <td>5.111222</td>
    </tr>
    <tr>
      <th>8</th>
      <td>CC(=NO)C(C)=NO</td>
      <td>9</td>
      <td>SAFE</td>
      <td>3.536242</td>
      <td>2.390943</td>
      <td>5.500000</td>
    </tr>
    <tr>
      <th>9</th>
      <td>C1=CC=C(C=C1)P(C2=CC=CC=C2)C3=CC=CC=C3</td>
      <td>10</td>
      <td>SAFE</td>
      <td>5.191467</td>
      <td>2.189764</td>
      <td>3.000000</td>
    </tr>
    <tr>
      <th>10</th>
      <td>CC(C)(C)C1=C(O)C=C(C(=C1)O)C(C)(C)C</td>
      <td>11</td>
      <td>SAFE</td>
      <td>4.976892</td>
      <td>5.092122</td>
      <td>3.721886</td>
    </tr>
    <tr>
      <th>11</th>
      <td>CC1=NN(C(=O)C1)C2=CC=CC=C2</td>
      <td>12</td>
      <td>SAFE</td>
      <td>3.816882</td>
      <td>5.105759</td>
      <td>5.633500</td>
    </tr>
    <tr>
      <th>12</th>
      <td>NC1=CC=NC2=C1C=CC(=C2)Cl</td>
      <td>13</td>
      <td>TOXIC</td>
      <td>5.067218</td>
      <td>5.201635</td>
      <td>5.445500</td>
    </tr>
    <tr>
      <th>13</th>
      <td>CCCCCC[CH]1CCCCN1</td>
      <td>14</td>
      <td>TOXIC</td>
      <td>5.536671</td>
      <td>4.765026</td>
      <td>3.512570</td>
    </tr>
    <tr>
      <th>14</th>
      <td>O=CC1=C2C=CC=CC2=CC3=C1C=CC=C3</td>
      <td>15</td>
      <td>SAFE</td>
      <td>4.847016</td>
      <td>4.703717</td>
      <td>3.835298</td>
    </tr>
    <tr>
      <th>15</th>
      <td>BrN1C(=O)CCC1=O</td>
      <td>16</td>
      <td>SAFE</td>
      <td>3.435039</td>
      <td>4.177664</td>
      <td>5.869000</td>
    </tr>
    <tr>
      <th>16</th>
      <td>CCCCCCCCCCCCCCCC1=C(N)C=CC(=C1)O</td>
      <td>17</td>
      <td>SAFE</td>
      <td>5.842166</td>
      <td>5.126565</td>
      <td>3.250000</td>
    </tr>
    <tr>
      <th>17</th>
      <td>C(COC1=C(C=CC=C1)C2=CC=CC=C2)OC3=CC=CC=C3C4=CC...</td>
      <td>18</td>
      <td>SAFE</td>
      <td>5.455359</td>
      <td>4.398490</td>
      <td>2.953857</td>
    </tr>
    <tr>
      <th>18</th>
      <td>CCCCSCC</td>
      <td>19</td>
      <td>SAFE</td>
      <td>4.269238</td>
      <td>1.193937</td>
      <td>4.618301</td>
    </tr>
    <tr>
      <th>19</th>
      <td>CC(=O)NC1=NC2=C(C=C1)C(=CC=N2)O</td>
      <td>20</td>
      <td>SAFE</td>
      <td>4.032379</td>
      <td>3.937892</td>
      <td>5.500000</td>
    </tr>
    <tr>
      <th>20</th>
      <td>CC1=C2C=CC(=NC2=NC(=C1)O)N</td>
      <td>21</td>
      <td>SAFE</td>
      <td>4.405076</td>
      <td>3.333697</td>
      <td>5.250000</td>
    </tr>
    <tr>
      <th>21</th>
      <td>CCOC(=O)C1=CN=C2N=C(N)C=CC2=C1O</td>
      <td>22</td>
      <td>SAFE</td>
      <td>4.465663</td>
      <td>3.077788</td>
      <td>4.972333</td>
    </tr>
    <tr>
      <th>22</th>
      <td>CC1=CC(=NC=C1)N=CC2=CC=CC=C2</td>
      <td>23</td>
      <td>SAFE</td>
      <td>4.700271</td>
      <td>5.441334</td>
      <td>4.008120</td>
    </tr>
    <tr>
      <th>23</th>
      <td>C[N+](C)(C)CC1=CC=CC=C1</td>
      <td>24</td>
      <td>SAFE</td>
      <td>4.090068</td>
      <td>2.036802</td>
      <td>5.000000</td>
    </tr>
    <tr>
      <th>24</th>
      <td>C[N+](C)(C)C(=O)C1=CC=CC=C1</td>
      <td>25</td>
      <td>SAFE</td>
      <td>4.083656</td>
      <td>4.751954</td>
      <td>5.000000</td>
    </tr>
    <tr>
      <th>25</th>
      <td>ICCC(C1=CC=CC=C1)(C2=CC=CC=C2)C3=CC=CC=C3</td>
      <td>26</td>
      <td>SAFE</td>
      <td>5.345193</td>
      <td>2.174889</td>
      <td>2.726521</td>
    </tr>
    <tr>
      <th>26</th>
      <td>CC1=CC(=C(C[N+](C)(C)C)C(=C1)C)C</td>
      <td>27</td>
      <td>SAFE</td>
      <td>4.031780</td>
      <td>2.203641</td>
      <td>5.000000</td>
    </tr>
    <tr>
      <th>27</th>
      <td>C[C](O)(CC(O)=O)C1=CC=C(C=C1)[N+]([O-])=O</td>
      <td>28</td>
      <td>SAFE</td>
      <td>4.012150</td>
      <td>2.465327</td>
      <td>5.144333</td>
    </tr>
    <tr>
      <th>28</th>
      <td>CC1=CC=C(C=C1)C(=O)C2=CC=C(Cl)C=C2</td>
      <td>29</td>
      <td>SAFE</td>
      <td>5.042161</td>
      <td>4.968342</td>
      <td>3.216634</td>
    </tr>
    <tr>
      <th>29</th>
      <td>ON=CC1=CC=C(O)C=C1</td>
      <td>30</td>
      <td>SAFE</td>
      <td>4.004053</td>
      <td>3.737411</td>
      <td>5.500000</td>
    </tr>
    <tr>
      <th>30</th>
      <td>CC1=CC(=C(N)C(=C1)C)C</td>
      <td>31</td>
      <td>SAFE</td>
      <td>4.636959</td>
      <td>5.064146</td>
      <td>4.434087</td>
    </tr>
    <tr>
      <th>31</th>
      <td>CC1=CC=C(C=C1)C(=O)C2=CC=C(C=C2)[N+]([O-])=O</td>
      <td>32</td>
      <td>SAFE</td>
      <td>4.811931</td>
      <td>5.146606</td>
      <td>4.597329</td>
    </tr>
    <tr>
      <th>32</th>
      <td>CC(O)(C1=CC=CC=C1)C2=CC=CC=C2</td>
      <td>33</td>
      <td>SAFE</td>
      <td>4.433934</td>
      <td>5.508138</td>
      <td>4.112840</td>
    </tr>
    <tr>
      <th>33</th>
      <td>ON=CC1=CC(=CC=C1)[N+]([O-])=O</td>
      <td>34</td>
      <td>SAFE</td>
      <td>3.767110</td>
      <td>3.604711</td>
      <td>5.750000</td>
    </tr>
    <tr>
      <th>34</th>
      <td>OC1=C2C=CC(=CC2=NC=C1[N+]([O-])=O)Cl</td>
      <td>35</td>
      <td>SAFE</td>
      <td>4.347713</td>
      <td>4.278816</td>
      <td>5.750000</td>
    </tr>
    <tr>
      <th>35</th>
      <td>CC1=CC=CC2=NC=C(C)C(=C12)Cl</td>
      <td>36</td>
      <td>SAFE</td>
      <td>4.838436</td>
      <td>4.986669</td>
      <td>3.705299</td>
    </tr>
    <tr>
      <th>36</th>
      <td>CCC(CC)([CH](OC(N)=O)C1=CC=CC=C1)C2=CC=CC=C2</td>
      <td>37</td>
      <td>SAFE</td>
      <td>5.392502</td>
      <td>4.970603</td>
      <td>3.500000</td>
    </tr>
    <tr>
      <th>37</th>
      <td>ON=C(CC1=CC=CC=C1)[CH](C#N)C2=CC=CC=C2</td>
      <td>38</td>
      <td>SAFE</td>
      <td>4.571970</td>
      <td>5.076957</td>
      <td>4.839781</td>
    </tr>
    <tr>
      <th>38</th>
      <td>O[CH](CC1=CC=CC=C1)C2=CC=CC=C2</td>
      <td>39</td>
      <td>SAFE</td>
      <td>4.466226</td>
      <td>5.508138</td>
      <td>3.966036</td>
    </tr>
    <tr>
      <th>39</th>
      <td>COC1=CC=C(CC2=CC=C(OC)C=C2)C=C1</td>
      <td>40</td>
      <td>SAFE</td>
      <td>4.738224</td>
      <td>5.536254</td>
      <td>3.733636</td>
    </tr>
    <tr>
      <th>40</th>
      <td>CN(C)[CH](C1=CC=CC=C1)C2=C(C)C=CC=C2</td>
      <td>41</td>
      <td>TOXIC</td>
      <td>5.476099</td>
      <td>5.190425</td>
      <td>3.584815</td>
    </tr>
    <tr>
      <th>41</th>
      <td>COC1=CC(=C(N)C(=C1)[N+]([O-])=O)[N+]([O-])=O</td>
      <td>42</td>
      <td>SAFE</td>
      <td>4.300471</td>
      <td>2.241414</td>
      <td>4.416720</td>
    </tr>
    <tr>
      <th>42</th>
      <td>NN=C(C1=CC=CC=C1)C2=CC=CC=C2</td>
      <td>43</td>
      <td>SAFE</td>
      <td>4.684622</td>
      <td>5.386551</td>
      <td>4.770296</td>
    </tr>
    <tr>
      <th>43</th>
      <td>COC1=CC=C(C=C1)C=NO</td>
      <td>44</td>
      <td>SAFE</td>
      <td>3.870875</td>
      <td>4.555242</td>
      <td>5.750000</td>
    </tr>
    <tr>
      <th>44</th>
      <td>C1=CC=C(C=C1)C(N=C(C2=CC=CC=C2)C3=CC=CC=C3)C4=...</td>
      <td>45</td>
      <td>SAFE</td>
      <td>5.410187</td>
      <td>3.985630</td>
      <td>3.000000</td>
    </tr>
    <tr>
      <th>45</th>
      <td>C1=CC=C(C=C1)N=C(C2=CC=CC=C2)C3=CC=CC=C3</td>
      <td>46</td>
      <td>SAFE</td>
      <td>5.169822</td>
      <td>4.727627</td>
      <td>3.000000</td>
    </tr>
    <tr>
      <th>46</th>
      <td>CC1=C(C2=CC=CC=C2)C(=C3C=CC=CC3=N1)O</td>
      <td>47</td>
      <td>SAFE</td>
      <td>4.969107</td>
      <td>5.217189</td>
      <td>4.289910</td>
    </tr>
    <tr>
      <th>47</th>
      <td>CCC1=[O+][Cu]2([O+]=C(CC)C1)[O+]=C(CC)CC(=[O+]...</td>
      <td>48</td>
      <td>SAFE</td>
      <td>4.985559</td>
      <td>2.823635</td>
      <td>5.000000</td>
    </tr>
    <tr>
      <th>48</th>
      <td>OC(=O)[CH](CC1=CC=CC=C1)C2=CC=CC=C2</td>
      <td>49</td>
      <td>SAFE</td>
      <td>4.308157</td>
      <td>5.074406</td>
      <td>5.240490</td>
    </tr>
    <tr>
      <th>49</th>
      <td>CCC1=C(N)C=C(C)N=C1</td>
      <td>50</td>
      <td>SAFE</td>
      <td>4.725621</td>
      <td>4.817645</td>
      <td>4.612651</td>
    </tr>
  </tbody>
</table>
</div>



Filter out the TOXIC compounds based on their hERG classification.


```python
mols_admet.filter(items=['SMILES', 'NCI_ID', 'HERG classification', 'HERG activity']).query('`HERG classification` == "TOXIC"')
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>SMILES</th>
      <th>NCI_ID</th>
      <th>HERG classification</th>
      <th>HERG activity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>12</th>
      <td>NC1=CC=NC2=C1C=CC(=C2)Cl</td>
      <td>13</td>
      <td>TOXIC</td>
      <td>5.067218</td>
    </tr>
    <tr>
      <th>13</th>
      <td>CCCCCC[CH]1CCCCN1</td>
      <td>14</td>
      <td>TOXIC</td>
      <td>5.536671</td>
    </tr>
    <tr>
      <th>40</th>
      <td>CN(C)[CH](C1=CC=CC=C1)C2=C(C)C=CC=C2</td>
      <td>41</td>
      <td>TOXIC</td>
      <td>5.476099</td>
    </tr>
  </tbody>
</table>
</div>



### **Isoelectric point calculation**


```python
from chemaxon.calculations import isoelectric_point

glycine_mol = import_mol('C(C(=O)O)N')

res = isoelectric_point(glycine_mol)

print('Isoelectric point of glycine: ', res.isoelectric_point)
print('Charge distributions: \n', res.charge_distributions)
print()
```

    Isoelectric point of glycine:  5.7764474458532655
    Charge distributions: 
     [IsoelectricChargeResult(charge=0.9950975988329285, ph=0.0), IsoelectricChargeResult(charge=0.9846598571913905, ph=0.5), IsoelectricChargeResult(charge=0.9530476031965848, ph=1.0), IsoelectricChargeResult(charge=0.8652081089245873, ph=1.5), IsoelectricChargeResult(charge=0.6699470037872222, ph=2.0), IsoelectricChargeResult(charge=0.39094357485128406, ph=2.5), IsoelectricChargeResult(charge=0.16873158347385953, ph=3.0), IsoelectricChargeResult(charge=0.06031498852059858, ph=3.5), IsoelectricChargeResult(charge=0.01988860103811574, ph=4.0), IsoelectricChargeResult(charge=0.00635972354141523, ph=4.5), IsoelectricChargeResult(charge=0.001968209077158334, ph=5.0), IsoelectricChargeResult(charge=0.0004596767143161262, ph=5.5), IsoelectricChargeResult(charge=-0.0003717231072617455, ph=6.0), IsoelectricChargeResult(charge=-0.001750806299997576, ph=6.5), IsoelectricChargeResult(charge=-0.0056967698521620536, ph=7.0), IsoelectricChargeResult(charge=-0.017851775392175973, ph=7.5), IsoelectricChargeResult(charge=-0.0543709597689046, ph=8.0), IsoelectricChargeResult(charge=-0.1538533154447136, ph=8.5), IsoelectricChargeResult(charge=-0.36507675979409415, ph=9.0), IsoelectricChargeResult(charge=-0.645174948815991, ph=9.5), IsoelectricChargeResult(charge=-0.8518505236262278, ph=10.0), IsoelectricChargeResult(charge=-0.9478702541903009, ph=10.5), IsoelectricChargeResult(charge=-0.982905806743576, ph=11.0), IsoelectricChargeResult(charge=-0.9945304099769148, ph=11.5), IsoelectricChargeResult(charge=-0.9982638707242296, ph=12.0), IsoelectricChargeResult(charge=-0.9994503352013361, ph=12.5), IsoelectricChargeResult(charge=-0.9998261153749171, ph=13.0), IsoelectricChargeResult(charge=-0.9999450063148564, ph=13.5), IsoelectricChargeResult(charge=-0.9999826088158388, ph=14.0)]
    



```python
from chemaxon.calculations import PhRange

res = isoelectric_point(glycine_mol, ph_range=PhRange(0, 14, 0.5))

rows = []
for charge_res in res.charge_distributions:
    rows.append({'pH': charge_res.ph, 'Charge distribution': charge_res.charge})

df_isoelectric = pandas.DataFrame(rows)
df_isoelectric
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>pH</th>
      <th>Charge distribution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.0</td>
      <td>0.995098</td>
    </tr>
    <tr>
      <th>1</th>
      <td>0.5</td>
      <td>0.984660</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1.0</td>
      <td>0.953048</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1.5</td>
      <td>0.865208</td>
    </tr>
    <tr>
      <th>4</th>
      <td>2.0</td>
      <td>0.669947</td>
    </tr>
    <tr>
      <th>5</th>
      <td>2.5</td>
      <td>0.390944</td>
    </tr>
    <tr>
      <th>6</th>
      <td>3.0</td>
      <td>0.168732</td>
    </tr>
    <tr>
      <th>7</th>
      <td>3.5</td>
      <td>0.060315</td>
    </tr>
    <tr>
      <th>8</th>
      <td>4.0</td>
      <td>0.019889</td>
    </tr>
    <tr>
      <th>9</th>
      <td>4.5</td>
      <td>0.006360</td>
    </tr>
    <tr>
      <th>10</th>
      <td>5.0</td>
      <td>0.001968</td>
    </tr>
    <tr>
      <th>11</th>
      <td>5.5</td>
      <td>0.000460</td>
    </tr>
    <tr>
      <th>12</th>
      <td>6.0</td>
      <td>-0.000372</td>
    </tr>
    <tr>
      <th>13</th>
      <td>6.5</td>
      <td>-0.001751</td>
    </tr>
    <tr>
      <th>14</th>
      <td>7.0</td>
      <td>-0.005697</td>
    </tr>
    <tr>
      <th>15</th>
      <td>7.5</td>
      <td>-0.017852</td>
    </tr>
    <tr>
      <th>16</th>
      <td>8.0</td>
      <td>-0.054371</td>
    </tr>
    <tr>
      <th>17</th>
      <td>8.5</td>
      <td>-0.153853</td>
    </tr>
    <tr>
      <th>18</th>
      <td>9.0</td>
      <td>-0.365077</td>
    </tr>
    <tr>
      <th>19</th>
      <td>9.5</td>
      <td>-0.645175</td>
    </tr>
    <tr>
      <th>20</th>
      <td>10.0</td>
      <td>-0.851851</td>
    </tr>
    <tr>
      <th>21</th>
      <td>10.5</td>
      <td>-0.947870</td>
    </tr>
    <tr>
      <th>22</th>
      <td>11.0</td>
      <td>-0.982906</td>
    </tr>
    <tr>
      <th>23</th>
      <td>11.5</td>
      <td>-0.994530</td>
    </tr>
    <tr>
      <th>24</th>
      <td>12.0</td>
      <td>-0.998264</td>
    </tr>
    <tr>
      <th>25</th>
      <td>12.5</td>
      <td>-0.999450</td>
    </tr>
    <tr>
      <th>26</th>
      <td>13.0</td>
      <td>-0.999826</td>
    </tr>
    <tr>
      <th>27</th>
      <td>13.5</td>
      <td>-0.999945</td>
    </tr>
    <tr>
      <th>28</th>
      <td>14.0</td>
      <td>-0.999983</td>
    </tr>
  </tbody>
</table>
</div>




```python
#!{sys.executable} -m pip install matplotlib

import matplotlib

df_isoelectric.plot(x='pH', y='Charge distribution', kind='line', marker='o', title='Charge Distribution vs pH for Glycine', grid=True)
```




    <Axes: title={'center': 'Charge Distribution vs pH for Glycine'}, xlabel='pH'>




    
![png](02-Calculators_files/02-Calculators_29_1.png)
    


### **Conformer calculation**


```python
#helper function to show the result of the conformer calculation
def display_result(result: list):
    for res in result:
        display(res[0])
        print(res[1])
        
from chemaxon.io import import_mol
from chemaxon.calculations import conformers

mol = import_mol('OC1CC(O)CCC1')
result = conformers(mol)
display_result(result)
```


    
![svg](02-Calculators_files/02-Calculators_31_0.svg)
    


    11.50232067802384



    
![svg](02-Calculators_files/02-Calculators_31_2.svg)
    


    11.513745213085235



    
![svg](02-Calculators_files/02-Calculators_31_4.svg)
    


    11.514176889006993



    
![svg](02-Calculators_files/02-Calculators_31_6.svg)
    


    11.516465444053912



    
![svg](02-Calculators_files/02-Calculators_31_8.svg)
    


    11.568504069248455



    
![svg](02-Calculators_files/02-Calculators_31_10.svg)
    


    11.568674928006113



    
![svg](02-Calculators_files/02-Calculators_31_12.svg)
    


    11.572239703400692



    
![svg](02-Calculators_files/02-Calculators_31_14.svg)
    


    11.57223970925368



    
![svg](02-Calculators_files/02-Calculators_31_16.svg)
    


    11.647700748698583



    
![svg](02-Calculators_files/02-Calculators_31_18.svg)
    


    11.737946339918574



    
![svg](02-Calculators_files/02-Calculators_31_20.svg)
    


    11.753396637329216



    
![svg](02-Calculators_files/02-Calculators_31_22.svg)
    


    11.754759471120286



    
![svg](02-Calculators_files/02-Calculators_31_24.svg)
    


    11.756022735076373



    
![svg](02-Calculators_files/02-Calculators_31_26.svg)
    


    11.76042982254039



    
![svg](02-Calculators_files/02-Calculators_31_28.svg)
    


    11.762577885178041



    
![svg](02-Calculators_files/02-Calculators_31_30.svg)
    


    11.769475517827253



    
![svg](02-Calculators_files/02-Calculators_31_32.svg)
    


    11.801814876275408



    
![svg](02-Calculators_files/02-Calculators_31_34.svg)
    


    11.829369720982262



    
![svg](02-Calculators_files/02-Calculators_31_36.svg)
    


    11.843287176048992



    
![svg](02-Calculators_files/02-Calculators_31_38.svg)
    


    11.891787488209205



    
![svg](02-Calculators_files/02-Calculators_31_40.svg)
    


    11.895307167221414



    
![svg](02-Calculators_files/02-Calculators_31_42.svg)
    


    11.969724052451966



    
![svg](02-Calculators_files/02-Calculators_31_44.svg)
    


    11.974423767038635



    
![svg](02-Calculators_files/02-Calculators_31_46.svg)
    


    12.011158577333823



    
![svg](02-Calculators_files/02-Calculators_31_48.svg)
    


    12.016101134193319



    
![svg](02-Calculators_files/02-Calculators_31_50.svg)
    


    12.018312280072367



    
![svg](02-Calculators_files/02-Calculators_31_52.svg)
    


    12.02127948332694



    
![svg](02-Calculators_files/02-Calculators_31_54.svg)
    


    12.03778056285635



    
![svg](02-Calculators_files/02-Calculators_31_56.svg)
    


    12.046308551386414



    
![svg](02-Calculators_files/02-Calculators_31_58.svg)
    


    12.058765642396432



    
![svg](02-Calculators_files/02-Calculators_31_60.svg)
    


    12.08462872966338



    
![svg](02-Calculators_files/02-Calculators_31_62.svg)
    


    12.396035192974027



    
![svg](02-Calculators_files/02-Calculators_31_64.svg)
    


    12.406536552510186



    
![svg](02-Calculators_files/02-Calculators_31_66.svg)
    


    12.422340967276787



    
![svg](02-Calculators_files/02-Calculators_31_68.svg)
    


    12.422618171770743



    
![svg](02-Calculators_files/02-Calculators_31_70.svg)
    


    13.107776465654473



    
![svg](02-Calculators_files/02-Calculators_31_72.svg)
    


    19.439827758603506



    
![svg](02-Calculators_files/02-Calculators_31_74.svg)
    


    19.51659582695152



    
![svg](02-Calculators_files/02-Calculators_31_76.svg)
    


    19.521858279289525



    
![svg](02-Calculators_files/02-Calculators_31_78.svg)
    


    19.573618649332243



    
![svg](02-Calculators_files/02-Calculators_31_80.svg)
    


    19.58905577139404



    
![svg](02-Calculators_files/02-Calculators_31_82.svg)
    


    19.593422009956605



    
![svg](02-Calculators_files/02-Calculators_31_84.svg)
    


    19.593768816789847



    
![svg](02-Calculators_files/02-Calculators_31_86.svg)
    


    19.60178943579972



    
![svg](02-Calculators_files/02-Calculators_31_88.svg)
    


    19.606403788144743



    
![svg](02-Calculators_files/02-Calculators_31_90.svg)
    


    19.676608480705895



    
![svg](02-Calculators_files/02-Calculators_31_92.svg)
    


    19.68309725168244



    
![svg](02-Calculators_files/02-Calculators_31_94.svg)
    


    19.708529001780594



    
![svg](02-Calculators_files/02-Calculators_31_96.svg)
    


    19.718826463004852



    
![svg](02-Calculators_files/02-Calculators_31_98.svg)
    


    19.721474955910125



    
![svg](02-Calculators_files/02-Calculators_31_100.svg)
    


    19.724100723814637



    
![svg](02-Calculators_files/02-Calculators_31_102.svg)
    


    19.724983863971737



    
![svg](02-Calculators_files/02-Calculators_31_104.svg)
    


    19.733319435824754



    
![svg](02-Calculators_files/02-Calculators_31_106.svg)
    


    19.73391465513826



    
![svg](02-Calculators_files/02-Calculators_31_108.svg)
    


    19.736740010361295



    
![svg](02-Calculators_files/02-Calculators_31_110.svg)
    


    19.737176451658105



    
![svg](02-Calculators_files/02-Calculators_31_112.svg)
    


    19.743466483979258



    
![svg](02-Calculators_files/02-Calculators_31_114.svg)
    


    19.76317288217789



    
![svg](02-Calculators_files/02-Calculators_31_116.svg)
    


    19.78572057080817



    
![svg](02-Calculators_files/02-Calculators_31_118.svg)
    


    19.79360136428798



    
![svg](02-Calculators_files/02-Calculators_31_120.svg)
    


    19.796209511928495



    
![svg](02-Calculators_files/02-Calculators_31_122.svg)
    


    19.799120636716427



    
![svg](02-Calculators_files/02-Calculators_31_124.svg)
    


    19.800427746785438



    
![svg](02-Calculators_files/02-Calculators_31_126.svg)
    


    19.803138339430404



    
![svg](02-Calculators_files/02-Calculators_31_128.svg)
    


    19.823708601820396



    
![svg](02-Calculators_files/02-Calculators_31_130.svg)
    


    19.840898376015883



    
![svg](02-Calculators_files/02-Calculators_31_132.svg)
    


    19.857041837168804



    
![svg](02-Calculators_files/02-Calculators_31_134.svg)
    


    19.864840242498058



    
![svg](02-Calculators_files/02-Calculators_31_136.svg)
    


    19.865093044661045



    
![svg](02-Calculators_files/02-Calculators_31_138.svg)
    


    19.876335278359328



    
![svg](02-Calculators_files/02-Calculators_31_140.svg)
    


    19.879853217462156



    
![svg](02-Calculators_files/02-Calculators_31_142.svg)
    


    19.882667755677968



    
![svg](02-Calculators_files/02-Calculators_31_144.svg)
    


    19.895245487021437



    
![svg](02-Calculators_files/02-Calculators_31_146.svg)
    


    19.926386075803624



    
![svg](02-Calculators_files/02-Calculators_31_148.svg)
    


    19.94243885444938



    
![svg](02-Calculators_files/02-Calculators_31_150.svg)
    


    19.945009488834074



    
![svg](02-Calculators_files/02-Calculators_31_152.svg)
    


    19.948357306593394



    
![svg](02-Calculators_files/02-Calculators_31_154.svg)
    


    19.951548756039593



    
![svg](02-Calculators_files/02-Calculators_31_156.svg)
    


    19.95242322338373



    
![svg](02-Calculators_files/02-Calculators_31_158.svg)
    


    19.971316766013498



    
![svg](02-Calculators_files/02-Calculators_31_160.svg)
    


    19.972737318523546



    
![svg](02-Calculators_files/02-Calculators_31_162.svg)
    


    19.975831757846844



    
![svg](02-Calculators_files/02-Calculators_31_164.svg)
    


    19.97784848801994



    
![svg](02-Calculators_files/02-Calculators_31_166.svg)
    


    19.989506874569315



    
![svg](02-Calculators_files/02-Calculators_31_168.svg)
    


    20.01641277058329



    
![svg](02-Calculators_files/02-Calculators_31_170.svg)
    


    20.019621887260023



    
![svg](02-Calculators_files/02-Calculators_31_172.svg)
    


    20.023259372864242



    
![svg](02-Calculators_files/02-Calculators_31_174.svg)
    


    20.03492256815861



    
![svg](02-Calculators_files/02-Calculators_31_176.svg)
    


    20.058418941760618



    
![svg](02-Calculators_files/02-Calculators_31_178.svg)
    


    20.059255769155605



    
![svg](02-Calculators_files/02-Calculators_31_180.svg)
    


    20.24971786762772



    
![svg](02-Calculators_files/02-Calculators_31_182.svg)
    


    20.255627198759434



    
![svg](02-Calculators_files/02-Calculators_31_184.svg)
    


    20.27561130975522



    
![svg](02-Calculators_files/02-Calculators_31_186.svg)
    


    20.29704226268518



    
![svg](02-Calculators_files/02-Calculators_31_188.svg)
    


    20.33192870563859



    
![svg](02-Calculators_files/02-Calculators_31_190.svg)
    


    20.34937325920659



    
![svg](02-Calculators_files/02-Calculators_31_192.svg)
    


    20.36135519975411



    
![svg](02-Calculators_files/02-Calculators_31_194.svg)
    


    20.445364147288547



    
![svg](02-Calculators_files/02-Calculators_31_196.svg)
    


    20.450805783762974



    
![svg](02-Calculators_files/02-Calculators_31_198.svg)
    


    20.635321166833943



```python
from chemaxon.calculations import ConformerOptions, ConformerForceField, EnergyUnit, OptimizationLimit

options = ConformerOptions()
options.max_number_of_conformers = 3
options.energy_unit = EnergyUnit.KJ_PER_MOL
options.force_field = ConformerForceField.MMFF94
options.optimization_limit = OptimizationLimit.VERY_STRICT
result = conformers(mol, options=options)
display_result(result)
```


    
![svg](02-Calculators_files/02-Calculators_32_0.svg)
    


    184.20114759569609


### **Solubility calculation**


```python
from chemaxon.io import import_mol
from chemaxon.calculations import solubility

mol_str = 'CC(=O)OC1=CC=CC=C1C(O)=O'
mol = import_mol(mol_str)
solubility(mol)
```




    -1.8489350401969602




```python
from chemaxon.calculations import solubility_ph_range, PhRange, SolubilityUnit

result = solubility_ph_range(mol, PhRange(0.0, 14.0, 1.0), unit = SolubilityUnit.MOL_PER_L)
rows = []
for res in result:
    rows.append({'pH': res.ph, 'Solubility': res.solubility})

df_solubility = pandas.DataFrame(rows)
df_solubility
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>pH</th>
      <th>Solubility</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>0.0</td>
      <td>0.014166</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1.0</td>
      <td>0.014215</td>
    </tr>
    <tr>
      <th>2</th>
      <td>2.0</td>
      <td>0.014705</td>
    </tr>
    <tr>
      <th>3</th>
      <td>3.0</td>
      <td>0.019608</td>
    </tr>
    <tr>
      <th>4</th>
      <td>4.0</td>
      <td>0.068644</td>
    </tr>
    <tr>
      <th>5</th>
      <td>5.0</td>
      <td>0.558996</td>
    </tr>
    <tr>
      <th>6</th>
      <td>6.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>7</th>
      <td>7.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>8</th>
      <td>8.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>9</th>
      <td>9.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>10</th>
      <td>10.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>11</th>
      <td>11.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>12</th>
      <td>12.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>13</th>
      <td>13.0</td>
      <td>1.416006</td>
    </tr>
    <tr>
      <th>14</th>
      <td>14.0</td>
      <td>1.416006</td>
    </tr>
  </tbody>
</table>
</div>



### **Tautomer calculation**


```python
from chemaxon.io import import_mol 
from chemaxon.calculations import (all_tautomers, dominant_tautomer_distribution, 
    canonical_tautomer, major_tautomer, TautomerAdvancedOptions)

mol = import_mol('OC1=NC=CC2=CC=NC=C12')
result = all_tautomers(mol)
for res in result:
    display(res)
```


    
![svg](02-Calculators_files/02-Calculators_37_0.svg)
    



    
![svg](02-Calculators_files/02-Calculators_37_1.svg)
    



    
![svg](02-Calculators_files/02-Calculators_37_2.svg)
    



```python
#helper function to show the result of tautomer calculation
def display_tautomer_result(result: list):
    for res in result:
        display(res[0])
        print(res[1])

mol = import_mol('CC1=CNCC(O)=C1')
result = dominant_tautomer_distribution(mol)
display_tautomer_result(result)
```


    
![svg](02-Calculators_files/02-Calculators_38_0.svg)
    


    98.77065813615263



    
![svg](02-Calculators_files/02-Calculators_38_2.svg)
    


    1.2293414950976624



    
![svg](02-Calculators_files/02-Calculators_38_4.svg)
    


    3.687497028338006e-07



```python
mol = import_mol('OC1N(S)CC=CC1=O')
canonical_tautomer(mol, normal=True)
```




    
![svg](02-Calculators_files/02-Calculators_39_0.svg)
    




```python
mol = import_mol('OC1=NC=CC2=CC=NC=C12')
major_tautomer(mol, ph=14.0)
```




    
![svg](02-Calculators_files/02-Calculators_40_0.svg)
    




```python
mol = import_mol('CC(=O)\\C=C(/O)CC1=CC=CC=C1')
advanced_options = TautomerAdvancedOptions()
advanced_options.protect_double_bond_stereo = True
major_tautomer(mol, options=advanced_options)
```




    
![svg](02-Calculators_files/02-Calculators_41_0.svg)
    



### **Resonance calculation**

The resonance plugin enumerates the resonant (mesomeric) structures of a molecule — the set of
Lewis structures that differ only in the distribution of the electrons, not in the position of the
atoms. By default `resonance_structures` returns only the *major contributors*, filters out
symmetrical duplicates and generates at most 1000 structures.


```python
from chemaxon.io import import_mol
from chemaxon.calculations import resonant_structures, canonical_resonant_structure

mol = import_mol('[O-]C(=O)C1=CC=CC=C1')
result = resonant_structures(mol)
for res in result:
    display(res)
```


    
![svg](02-Calculators_files/02-Calculators_43_0.svg)
    



    
![svg](02-Calculators_files/02-Calculators_43_1.svg)
    



    
![svg](02-Calculators_files/02-Calculators_43_2.svg)
    



    
![svg](02-Calculators_files/02-Calculators_43_3.svg)
    



    
![svg](02-Calculators_files/02-Calculators_43_4.svg)
    



    
![svg](02-Calculators_files/02-Calculators_43_5.svg)
    



    
![svg](02-Calculators_files/02-Calculators_43_6.svg)
    


Pass `major_contributors_only=False` to obtain every contributor, and `symmetry_filtering=False`
to keep symmetrical duplicates. `max_structures` caps the number of generated structures.


```python
mol = import_mol('[O-]C(=O)C([O-])=O')
all_contributors = resonant_structures(mol, major_contributors_only=False, symmetry_filtering=False)
major_contributors = resonant_structures(mol)
print(f'{len(all_contributors)} contributors in total, {len(major_contributors)} of them major')
```

    97 contributors in total, 3 of them major


`canonical_resonant_structure` returns a single, canonical representative form, which is useful
for example for structure indexing and searching. Set `clean_structure=True` to lay the result
out in 2D.


```python
mol = import_mol('[O-]C(=O)C1=CC=CC=C1')
canonical_resonant_structure(mol, clean_structure=True)
```




    
![svg](02-Calculators_files/02-Calculators_47_0.svg)
    



### **Geometrical calculations**

#### Polar Surface Area (2D) 

For more information about this plugin, check the [public documentation](https://docs.chemaxon.com/latest/calculators_polar-surface-area-plugin-2d.html).


```python
from chemaxon.calculations import polar_surface_area

mol_psa = import_mol('CC(=O)OC1=CC=CC=C1C(O)=O')
psa_value = polar_surface_area(mol_psa)

print('The molecule: (aspirin)')
display(mol_psa)
print('Polar Surface Area value: ' + str(psa_value))
```

    The molecule: (aspirin)



    
![svg](02-Calculators_files/02-Calculators_51_1.svg)
    


    Polar Surface Area value: 63.6


### **Hückel Analysis**

Several methods are available that are based on the Hückel Molecular Orbital (HMO) theorem/method. An example for each on a `chemaxon.Molecule` (these can also be calculated on specific pH values):


```python
from IPython.display import SVG
from chemaxon.calculations import (hmo_electrophilic_localization_energy,
                                    hmo_nucleophilic_localization_energy, hmo_electron_density,
                                    hmo_charge_density, hmo_electrophilic_order,
                                    hmo_nucleophilic_order, hmo_pi_energy)
from chemaxon.io import import_mol, visualize_atom_values

mol_hmo = import_mol('CN1C=NC2=C1C(=O)NC(=O)N2C')

electr_localization_energy = hmo_electrophilic_localization_energy(mol_hmo)
nucleo_localization_energy = hmo_nucleophilic_localization_energy(mol_hmo)
electr_dens = hmo_electron_density(mol_hmo)
ch_dens = hmo_charge_density(mol_hmo)
electr_ord = hmo_electrophilic_order(mol_hmo)
nucl_ord = hmo_nucleophilic_order(mol_hmo)
pi_energy = hmo_pi_energy(mol_hmo)

print('Pi energy: '+ str(pi_energy))
```

    Pi energy: 23.18



```python
print('L(+) localization energy by atom indices:')
SVG(visualize_atom_values(mol_hmo, electr_localization_energy))
```

    L(+) localization energy by atom indices:





    
![svg](02-Calculators_files/02-Calculators_55_1.svg)
    




```python
print('L(-) localization energy by atom indices:')
SVG(visualize_atom_values(mol_hmo, nucleo_localization_energy))
```

    L(-) localization energy by atom indices:





    
![svg](02-Calculators_files/02-Calculators_56_1.svg)
    




```python
print('Electrophilic densities by atom indices:')
SVG(visualize_atom_values(mol_hmo, electr_dens))
```

    Electrophilic densities by atom indices:





    
![svg](02-Calculators_files/02-Calculators_57_1.svg)
    




```python
print('Charge densities by atom indices:')
SVG(visualize_atom_values(mol_hmo, ch_dens))
```

    Charge densities by atom indices:





    
![svg](02-Calculators_files/02-Calculators_58_1.svg)
    




```python
print('E(+) orders by atom indices:')
SVG(visualize_atom_values(mol_hmo, electr_ord))
```

    E(+) orders by atom indices:





    
![svg](02-Calculators_files/02-Calculators_59_1.svg)
    




```python
print('Nu(-) orders by atom indices:')
SVG(visualize_atom_values(mol_hmo, nucl_ord))
```

    Nu(-) orders by atom indices:





    
![svg](02-Calculators_files/02-Calculators_60_1.svg)
    



### **Molecular Surface Area 3D**

There are two versions available for 3D molecular surface area calculation:
- [van der Waals molecular surface area](https://docs.chemaxon.com/latest/calculators_molecular-surface-area-plugin-3d.html)
- [solvent accessible molecular surface area](https://docs.chemaxon.com/latest/calculators_molecular-surface-area-plugin-3d.html)


```python
from chemaxon.io import import_mol, export_mol
from chemaxon.calculations import van_der_waals_surface_area, solvent_accessible_surface_area

aspirin = import_mol('CC(=O)OC1=CC=CC=C1C(O)=O')
vdw_result = van_der_waals_surface_area(aspirin)
asa_result = solvent_accessible_surface_area(aspirin)

print('van der Waals surface area of aspirin: ' + str(vdw_result.surface_area))
print('ASA surface area of aspirin: ' + str(asa_result.surface_area))
print('ASA of atoms with positive partial charge: ' + str(asa_result.asa_plus))
print('ASA of atoms with negative partial charge: ' + str(asa_result.asa_negative))
print('ASA of hydrophobic atoms (|partial charge| < 0.125): ' + str(asa_result.asa_hydrophobic))
print('ASA of polar atoms (|partial charge| >= 0.125): ' + str(asa_result.asa_polar))
```

    van der Waals surface area of aspirin: 255.2
    ASA surface area of aspirin: 387.94
    ASA of atoms with positive partial charge: 249.15
    ASA of atoms with negative partial charge: 138.79
    ASA of hydrophobic atoms (|partial charge| < 0.125): 291.29
    ASA of polar atoms (|partial charge| >= 0.125): 96.66



```python
from IPython.display import SVG
from chemaxon.io import visualize_atom_values

print('van der Waals increments of aspirin:')
SVG(visualize_atom_values(aspirin, vdw_result.increments))
```

    van der Waals increments of aspirin:





    
![svg](02-Calculators_files/02-Calculators_64_1.svg)
    



### **Refractivity calculation**

Molar refractivity is a descriptor of the molecular volume and the London dispersive forces playing a role in drug-receptor interactions. For more information, check the [public documentation](https://docs.chemaxon.com/latest/calculators_refractivity-plugin.html).


```python
from chemaxon.io import import_mol
from chemaxon.calculations import refractivity

mol_refr = import_mol('CC(=O)OC1=CC=CC=C1C(O)=O')  # aspirin

result = refractivity(mol_refr)

print('The molecule: (aspirin)')
display(mol_refr)
print('Molar refractivity:', result.molar_refractivity)
```

    The molecule: (aspirin)



    
![svg](02-Calculators_files/02-Calculators_66_1.svg)
    


    Molar refractivity: 44.45



```python
from IPython.display import SVG
from chemaxon.io import visualize_atom_values

print('Atomic refractivity increments:')
SVG(visualize_atom_values(mol_refr, result.refractivity_values, value_attribute='refractivity'))
```

    Atomic refractivity increments:





    
![svg](02-Calculators_files/02-Calculators_67_1.svg)
    




```python
from IPython.display import SVG
from chemaxon.io import visualize_atom_values

print('Atomic hydrogen refractivity increments:')
SVG(visualize_atom_values(mol_refr, result.refractivity_values, value_attribute='hydrogen_refractivity'))
```

    Atomic hydrogen refractivity increments:





    
![svg](02-Calculators_files/02-Calculators_68_1.svg)
    



### **Geometrical Descriptors calculation**

Molecule-scope 3D descriptors of a conformation (Dreiding and MMFF94 strain energy, minimal/maximal projection area and radius, minZ/maxZ, van der Waals volume), plus atom-level distance/angle/dihedral measurements and per-atom steric hindrance. A 3D conformer is generated automatically for input without 3D coordinates. For more information, check the [public documentation](https://docs.chemaxon.com/latest/calculators_geometrical-descriptors-plugin.html).


```python
from chemaxon.io import import_mol
from chemaxon.calculations import geometrical_descriptors

mol_geom = import_mol('CC(=O)OC1=CC=CC=C1C(O)=O')  # aspirin

result = geometrical_descriptors(mol_geom)

print('The molecule: (aspirin)')
display(mol_geom)
print('Dreiding energy:', result.dreiding_energy)
print('MMFF94 energy:', result.mmff94_energy)
print('Minimal projection area:', result.minimal_projection_area)
print('Maximal projection area:', result.maximal_projection_area)
print('Volume:', result.volume)
```

    The molecule: (aspirin)



    
![svg](02-Calculators_files/02-Calculators_70_1.svg)
    


    Dreiding energy: 29.78
    MMFF94 energy: 42.36
    Minimal projection area: 33.28
    Maximal projection area: 56.0
    Volume: 154.85


The plugin also exposes standalone atom-level measurements (distance, angle, dihedral) and steric hindrance:


```python
from chemaxon.calculations import distance, angle, dihedral, steric_hindrance

print('Distance between atom 0 and atom 1:', distance(mol_geom, 0, 1))
print('Angle at atom 1 (atoms 0-1-2):', angle(mol_geom, 0, 1, 2))
print('Dihedral of atoms 0-1-2-3:', dihedral(mol_geom, 0, 1, 2, 3))
```

    Distance between atom 0 and atom 1: 6.11
    Angle at atom 1 (atoms 0-1-2): 118.56
    Dihedral of atoms 0-1-2-3: -178.6



```python
from IPython.display import SVG
from chemaxon.io import visualize_atom_values

print('Steric hindrance per atom:')
SVG(visualize_atom_values(mol_geom, steric_hindrance(mol_geom)))
```

    Steric hindrance per atom:





    
![svg](02-Calculators_files/02-Calculators_73_1.svg)
    



### **Structural Frameworks calculation**

Reduces a molecule to a structural framework (scaffold), such as the Bemis-Murcko scaffold or a ring system, by stripping side chains, generalizing atoms/bonds or selecting ring systems. For more information, check the [public documentation](https://docs.chemaxon.com/display/docs/calculators_structural-frameworks-plugin.html).


```python
from chemaxon.io import import_mol
from chemaxon.calculations import structural_framework, FrameworkType

mol_scaffold = import_mol('CC(=O)OC1=CC=CC=C1C(O)=O')  # aspirin

print('The molecule: (aspirin)')
display(mol_scaffold)

bemis_murcko = structural_framework(mol_scaffold, framework_type=FrameworkType.BEMIS_MURCKO)
print('Bemis-Murcko framework:')
display(bemis_murcko)

ring_systems = structural_framework(mol_scaffold, framework_type=FrameworkType.ALL_RING_SYSTEMS)
print('All ring systems:')
display(ring_systems)
```

    The molecule: (aspirin)



    
![svg](02-Calculators_files/02-Calculators_75_1.svg)
    


    Bemis-Murcko framework:



    
![svg](02-Calculators_files/02-Calculators_75_3.svg)
    


    All ring systems:



    
![svg](02-Calculators_files/02-Calculators_75_5.svg)
    


### **Hydrogen Bond Donor/Acceptor (HBDA) calculation**

For more information, check the [public documentation](https://docs.chemaxon.com/latest/calculators_hydrogen-bond-donor-acceptor-plugin.html).


```python
from chemaxon.io import import_mol
from chemaxon.calculations import hbda

mol_hbda = import_mol('CC(=O)NC1=CC=C(O)C=C1')  # paracetamol

result = hbda(mol_hbda)

print('The molecule: (paracetamol)')
display(mol_hbda)
print('Donor atom count:', result.donor_atom_count)
print('Acceptor atom count:', result.acceptor_atom_count)
print('Donor site count:', result.donor_site_count)
print('Acceptor site count:', result.acceptor_site_count)
```

    The molecule: (paracetamol)



    
![svg](02-Calculators_files/02-Calculators_77_1.svg)
    


    Donor atom count: 2
    Acceptor atom count: 2
    Donor site count: 2
    Acceptor site count: 4



```python
from IPython.display import SVG
from chemaxon.io import visualize_atom_values

print('Per-atom donor counts:')
SVG(visualize_atom_values(mol_hbda, result.atom_values, value_attribute='donor_count'))
```

    Per-atom donor counts:





    
![svg](02-Calculators_files/02-Calculators_78_1.svg)
    




```python
from IPython.display import SVG
from chemaxon.io import visualize_atom_values

print('Per-atom acceptor counts:')
SVG(visualize_atom_values(mol_hbda, result.atom_values, value_attribute='acceptor_count'))
```

    Per-atom acceptor counts:





    
![svg](02-Calculators_files/02-Calculators_79_1.svg)
    



The donor/acceptor counts can also be calculated for the major microspecies over a pH range:


```python
from chemaxon.calculations import hbda_ph_range, PhRange
import matplotlib.pyplot as pyplt

ph_results = hbda_ph_range(mol_hbda, PhRange(0, 14, 0.5))
pyplt.plot([r.ph for r in ph_results], [r.donor_count for r in ph_results], label='Donor count')
pyplt.plot([r.ph for r in ph_results], [r.acceptor_count for r in ph_results], label='Acceptor count')
pyplt.title('HBDA counts by pH (paracetamol)')
pyplt.xlabel('pH')
pyplt.ylabel('Count')
pyplt.legend()
```




    <matplotlib.legend.Legend at 0x713e18dc5010>




    
![png](02-Calculators_files/02-Calculators_81_1.png)
    

