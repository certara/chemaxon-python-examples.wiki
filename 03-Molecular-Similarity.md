### **Finding the most similar structures to a specific target molecule**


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
from chemaxon.io import import_mol
from chemaxon.fingerprints import ecfp, tanimoto

query = ecfp(import_mol('CC(=O)NC1=CC=C(O)C=C1'), 4, 1024) # ECFP of paracetamol

mols['SIMILARITY'] = mols.apply(lambda row: tanimoto(query, ecfp(import_mol(row['SMILES']), 4, 1024)), axis = 'columns')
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
      <th>SIMILARITY</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC1=CC(=O)C=CC1=O</td>
      <td>1</td>
      <td>0.117647</td>
    </tr>
    <tr>
      <th>1</th>
      <td>S(SC1=NC2=CC=CC=C2S1)C3=NC4=C(S3)C=CC=C4</td>
      <td>2</td>
      <td>0.078947</td>
    </tr>
    <tr>
      <th>2</th>
      <td>OC1=C(Cl)C=C(C=C1[N+]([O-])=O)[N+]([O-])=O</td>
      <td>3</td>
      <td>0.121951</td>
    </tr>
    <tr>
      <th>3</th>
      <td>[O-][N+](=O)C1=CNC(=N)S1</td>
      <td>4</td>
      <td>0.102564</td>
    </tr>
    <tr>
      <th>4</th>
      <td>NC1=CC2=C(C=C1)C(=O)C3=C(C=CC=C3)C2=O</td>
      <td>5</td>
      <td>0.105263</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>995</th>
      <td>OC(=O)CN(CC(O)=O)CC1=CC=CC=C1</td>
      <td>1003</td>
      <td>0.184211</td>
    </tr>
    <tr>
      <th>996</th>
      <td>CC(C)N(CC(O)=O)CC(O)=O</td>
      <td>1004</td>
      <td>0.147059</td>
    </tr>
    <tr>
      <th>997</th>
      <td>C1=CC=C(C=C1)C=NC(N=CC2=CC=CC=C2)C3=CC=CC=C3</td>
      <td>1005</td>
      <td>0.076923</td>
    </tr>
    <tr>
      <th>998</th>
      <td>CC(C)(C)C[C]1(C)NC(=O)NC1=O</td>
      <td>1006</td>
      <td>0.128205</td>
    </tr>
    <tr>
      <th>999</th>
      <td>CCOC(=O)C(C(C)C)C(=O)OCC</td>
      <td>1007</td>
      <td>0.111111</td>
    </tr>
  </tbody>
</table>
<p>1000 rows × 3 columns</p>
</div>




```python
mols.hist('SIMILARITY', bins=50)
```




    array([[<Axes: title={'center': 'SIMILARITY'}>]], dtype=object)




    
![png](03-Molecular-Similarity_files/03-Molecular-Similarity_3_1.png)
    



```python
most_similars = mols.query('SIMILARITY > 0.5').sort_values(by=['SIMILARITY'], ascending=False)
most_similars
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
      <th>SIMILARITY</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>442</th>
      <td>CC(=O)NC1=CC=C(Cl)C=C1</td>
      <td>444</td>
      <td>0.615385</td>
    </tr>
    <tr>
      <th>216</th>
      <td>CC(=O)NC1=CC=C(C=C1)S(N)(=O)=O</td>
      <td>217</td>
      <td>0.551724</td>
    </tr>
    <tr>
      <th>652</th>
      <td>CC(=O)NC1=CC=C(C=C1)C=NO</td>
      <td>657</td>
      <td>0.548387</td>
    </tr>
    <tr>
      <th>634</th>
      <td>CC(=O)NC1=CC=C(C=C1)S(=O)(=O)NN</td>
      <td>639</td>
      <td>0.533333</td>
    </tr>
    <tr>
      <th>760</th>
      <td>CC(=O)NC1=CC=C(C=C1)C(=O)CCl</td>
      <td>768</td>
      <td>0.516129</td>
    </tr>
  </tbody>
</table>
</div>



### **The most similar structure to paracetamol from the target molecules**


```python
import_mol(most_similars.iloc[0]['SMILES'])
```




    
![svg](03-Molecular-Similarity_files/03-Molecular-Similarity_6_0.svg)
    



### **The second most similar structure**


```python
import_mol(most_similars.iloc[1]['SMILES'])
```




    
![svg](03-Molecular-Similarity_files/03-Molecular-Similarity_8_0.svg)
    


