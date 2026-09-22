# __Pandas examples with Chemaxon molecules__

You can see simpler examples of using `pandas.DataFrame.read_table` with Chemaxon molecules in the [Calculators](02_calculators.ipynb) and [Molecular similiarity notebook](03_molecular_similarity.ipynb). But here are some additional examples showing how to work with Chemaxon molecules in [pandas.DataFrames](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html).

By default, molecules are being printed in the _cxsmiles_ format. In case of issues with that, it is written in the _cxsmarts_ format. If none of them are possible for some reason, representation falls back to use the original format, which was recognized during the import process.


```python
import pandas as pd
from chemaxon.io import import_mol, open_for_import

mol = import_mol('CC(=O)NC1=CC=C(O)C=C1')

mol_lst = []
with open_for_import('../mol_w_sgroups.mol') as mol_importer:
    for m in mol_importer:
        mol_lst.append(m)

d = {'molecule': [mol] + mol_lst }
df_mols = pd.DataFrame(data=d)

df_mols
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
      <th>molecule</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC(=O)NC1=CC=C(O)C=C1 |c:9,t:4,6|</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CC(C)CC1=CC=CC=C1 |c:6,8,t:4|</td>
    </tr>
  </tbody>
</table>
</div>



We also provide a utility function that returns a dictionary object that already contains the `Molecule` objects, so you can easily create a `DataFrame` from it.


```python
from chemaxon.pandasutil import load_molecules_for_pandas, prepare_molecules_for_pandas

df_mols_2 = pd.DataFrame(data=load_molecules_for_pandas('../mol_w_sgroups.mol'))
df_mols_2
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
      <th>Molecule</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC(C)CC1=CC=CC=C1 |c:6,8,t:4|</td>
    </tr>
  </tbody>
</table>
</div>



Utility method `prepare_molecules_for_pandas` enables creating a `DataFrame` object from a list of `chemaxon.Molecule` objects. `read_properties_to_columns` parameter facilitates the creation of columns from _sdf_ molecule properties.


```python
from chemaxon.pandasutil import prepare_molecules_for_pandas

mol_lst_with_properties = []
with open_for_import('../mol_with_properties.sdf') as mol_importer:
    for m in mol_importer:
        mol_lst_with_properties.append(m)

df_mols_with_properties = pd.DataFrame(data=prepare_molecules_for_pandas(mol_lst_with_properties, read_properties_to_columns=True))
df_mols_with_properties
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
      <th>Molecule</th>
      <th>test_boolean_property</th>
      <th>test_int_array_property</th>
      <th>test_str_property</th>
      <th>test_int_property</th>
      <th>test_double_property</th>
      <th>test_double_array_property</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>C1=CC=C(C=C1)C1=CC=C(C=C1)C1=CC=CC=C1 |c:0,2,4...</td>
      <td>True</td>
      <td>[1, 2, 3, 4, 5]</td>
      <td>asd</td>
      <td>42</td>
      <td>4.2</td>
      <td>[1.2, 3.4, 5.22, 6.7889]</td>
    </tr>
  </tbody>
</table>
</div>



In case of creating HTML output from a `pandas.DataFrame`, you can use the helper function `mol_to_svg_formatter` to visualize the molecules as _SVG_ images.


```python
from chemaxon.pandasutil import mol_to_svg_formatter

df_mols.to_html('../web_view.html', escape=False, formatters=dict(molecule=mol_to_svg_formatter))
```

HTML output combined with molecules loaded from an input file. File load is parametrized in order to see the exported molecule in the _cxsmiles_ column:


```python
from chemaxon.pandasutil import mol_to_svg_formatter
df_mol_with_custom_columns = pd.DataFrame(data=load_molecules_for_pandas(file_path='../mol_w_sgroups.mol', mol_obj_column="mols", mol_str_column="cxsmiles"))
df_mol_with_custom_columns.to_html('../web_view_cxsmiles_column.html', escape=False, formatters=dict(mols=mol_to_svg_formatter))
```

Since the `Molecule` objects are being stored in the `DataFrame`, not just their representation, you can easily calculate properties for them and store the results in new columns.


```python
from chemaxon.calculations import logp

df_mols['LogP'] = df_mols['molecule'].apply(lambda m: logp(m))
df_mols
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
      <th>molecule</th>
      <th>LogP</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CC(=O)NC1=CC=C(O)C=C1 |c:9,t:4,6|</td>
      <td>0.92</td>
    </tr>
    <tr>
      <th>1</th>
      <td>CC(C)CC1=CC=CC=C1 |c:6,8,t:4|</td>
      <td>3.71</td>
    </tr>
  </tbody>
</table>
</div>



You can also easily create new molecule columns based on existing columns, that contain molecules in any of the supported formats.


```python
d = {'SMILES': ['CN1C=NC2=C1C(=O)N(C)C(=O)N2C'], 'name': ['coffein'] }
df = pd.DataFrame(data=d)

df = pd.concat([df, pd.DataFrame.from_records([{'SMILES' : 'CC[C@H](C)[C@@H]1NC(=O)[C@H](CC2=CC=C(O)C=C2)NC(=O)[C@@H](N)CSSC[C@H](NC(=O)[C@H](CC(N)=O)NC(=O)[C@H](CCC(N)=O)NC1=O)C(=O)N1CCC[C@H]1C(=O)N[C@@H](CC(C)C)C(=O)NCC(N)=O', 'name' : 'oxytocin'}])])

df['molecule'] = df['SMILES'].apply(lambda s: import_mol(s))
df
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
      <th>name</th>
      <th>molecule</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>CN1C=NC2=C1C(=O)N(C)C(=O)N2C</td>
      <td>coffein</td>
      <td>CN1C=NC2=C1C(=O)N(C)C(=O)N2C |c:2,4|</td>
    </tr>
    <tr>
      <th>0</th>
      <td>CC[C@H](C)[C@@H]1NC(=O)[C@H](CC2=CC=C(O)C=C2)N...</td>
      <td>oxytocin</td>
      <td>CC[C@H](C)[C@@H]1NC(=O)[C@H](CC2=CC=C(O)C=C2)N...</td>
    </tr>
  </tbody>
</table>
</div>



You can also use molecule properties in `DataFrame` objects:


```python
from chemaxon.io import open_for_import

with open_for_import('../mol_with_properties.sdf') as mol_iterator:
    mols = list(mol_iterator)

d = {'molecule': mols }
df_props = pd.DataFrame(data=d)
df_props['string property'] = df_props['molecule'].apply(lambda m: m.get_property('test_str_property'))
df_props['int array property'] = df_props['molecule'].apply(lambda m: m.get_property('test_int_array_property'))

df_props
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
      <th>molecule</th>
      <th>string property</th>
      <th>int array property</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>C1=CC=C(C=C1)C1=CC=C(C=C1)C1=CC=CC=C1 |c:0,2,4...</td>
      <td>asd</td>
      <td>[1, 2, 3, 4, 5]</td>
    </tr>
  </tbody>
</table>
</div>


