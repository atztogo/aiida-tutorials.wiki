AiiDA virtual hands-on tutorial in 2021 Spring

# Data mirrors

* http://phonondb.mtl.kyoto-u.ac.jp/aiida_tutorial_2020_07_perovskites_v0.9.aiida
* http://phonondb.mtl.kyoto-u.ac.jp/SSSP_1.1_PBE_efficiency.tar.gz

# Hands-on materials

Based on the following text:
* https://aiida-tutorials.readthedocs.io/en/latest/pages/2020_Intro_Week/index.html

Quantum mobile can be downloaded at
* https://quantum-mobile.readthedocs.io/en/latest/releases/versions/21.05.1.html

How to setup Quantum mobile is found here,
* https://atztogo.github.io/AiiDA-tutorial-Japan-2021-Spring/quantum-mobile-setup.html

# Known problems of the tutorial material above (2020_Intro_Week)

## Known problems of Sec. 1

Please skip Sec. 1 and instead read https://atztogo.github.io/AiiDA-tutorial-Japan-2021-Spring/quantum-mobile-setup.html.

## Known problems of Sec. 2
### The sentence below will be updated.

`notes on how to open the pdf on AWS`

### Pymatgen doesn't work.

A solution
```shell
$ pip install "pymatgen==2019.7.2"
```
pip would not work behind proxy. In this case
```shell
$ export https_proxy=your.proxy.server:8888
$ pip install "pymatgen==2019.7.2"
```

### Port forwading of Xcrysden doesn't work on macOS & Xquartz

But this works on Quantum Mobile visual virtual machine.

### The sentence below may not be understood without code snippet by beginners.

Modify the python dictionary pw_dict so that the wave-function cutoff is now set to 20 Ry.

A solution: Add a line
```python
pw_dict['SYSTEM']['ecutwfc'] = 20
```

### Importing AiiDA database may fail behind proxy
1. Write `~/.wgetrc`
```shell
$ cat ~/.wgetrc
http_proxy=http://your.proxy.server:8888/
https_proxy=https://your.proxy.server:8888/
```
2. Download the file and import it
```shell
$ wget https://object.cscs.ch/v1/AUTH_b1d80408b3d340db9f03d373bbde5c1e/marvel-vms/tutorials/aiida_tutorial_2020_07_perovskites_v0.9.aiida
$ verdi import aiida_tutorial_2020_07_perovskites_v0.9.aiida
```

## Known problems of Sec. 3
### Section 3.4.1, the following command shows nothing.
```shell
$ verdi data structure list
```
If Si structure doesn't exist in database, it means the step "Defining a structure and storing it in the database" was forgotten to be performed in Sec. 2.3.4.2, which is

```python
StructureData = DataFactory('structure')
alat = 5.4
unit_cell = [[alat/2, alat/2, 0.], [alat/2, 0., alat/2], [0., alat/2, alat/2]]
structure = StructureData(cell=unit_cell)
structure.append_atom(position=(alat/4., alat/4., alat/4.), symbols="Si")
structure.append_atom(position=(0., 0., 0.), symbols="Si")
structure.store()
```

### Section 3.4.5, status of calculation when daemon is not started

"If the daemon is not running, the calculation will remain in the NEW state until you start the daemon."

Not "NEW". The correct status is "Created" for aiida-core v1.5.2 or later versions.

## Known problems of Sec. 4

```shell
$ verdi import https://object.cscs.ch/v1/AUTH_b1d80408b3d340db9f03d373bbde5c1e/marvel-vms/tutorials/aiida_tutorial_2020_07_perovskites_v0.9.aiida
********************************************************************************
|                                                                              |
|                             DEPRECATION WARNING!                             |
| This command has been deprecated. Please use 'verdi archive import' instead. |
|                                                                              |
********************************************************************************
```

This is because AiiDA v1.6.1.
```shell
$ verdi archive import https://object.cscs.ch/v1/AUTH_b1d80408b3d340db9f03d373bbde5c1e/marvel-vms/tutorials/aiida_tutorial_2020_07_perovskites_v0.9.aiida
```

### Section 4.1.2, the following command shows warning.

```shell
$ verdi group delete --clear my_group
/home/max/codes/aiida-core/aiida/cmdline/commands/cmd_group.py:114: AiidaDeprecationWarning: `--clear` is deprecated and no longer has any effect.
```

### Section 4.3.1.3, `get_json_compatible_queryhelp()` is deprecated.

Instead of
```python
generate_query_graph(qb.get_json_compatible_queryhelp(), 'query1.png')
```
use
```python
generate_query_graph(qb.queryhelp, 'query1.png')
```

### Section 4.3.1.3, SSSP may not be imported if data profile is used.

Import SSSP pseudopotentials following Section 2.3.4.4.
```shell
$ mkdir sssp_pseudos
$ wget 'https://archive.materialscloud.org/record/file?filename=SSSP_1.1_PBE_efficiency.tar.gz&record_id=23&file_id=d2ce4186-bf76-4e05-8b39-444b4da30273' -O SSSP_1.1_PBE_efficiency.tar.gz
$ tar -C sssp_pseudos -zxvf SSSP_1.1_PBE_efficiency.tar.gz
$ verdi data upf uploadfamily sssp_pseudos 'SSSP' 'SSSP pseudopotential library'
```

## Known problems of Sec. 5
### Sec. 5.3 cod.query may not work behind proxy

If following python code snippet does not work,
```python
results = cod.query(id='1526655')
structure = results[0].get_aiida_structure()
```
downloading the cif file from COD using wget,
```shell
$ wget "http://www.crystallography.net/cod/1526655.cif"
```
then import it into `StructureData` via pymatgen: 
```python
from pymatgen.io.cif import CifParser
parser = CifParser("1526655.cif")
pymatgen_structure = parser.get_structures(primitive=False)[0]
structure = StructureData()
structure.set_pymatgen(pymatgen_structure)
```

### Sec. 5.3 `rescale` method can raise `NameError`.

The following line can raise `NameError` if `calcfunction` is not imported.
```python
rescaled_structures = [rescale(initial_structure, Float(factor)) for factor in (0.98, 0.99, 1.0, 1.1, 1.2)]
```

To add `@calcfunction` to `rescale.py`, `calcfunction` has to be imported, otherwise `NameError: name 'calcfunction' is not defined`.
```python
from aiida.engine import calcfunction
```
## Known problems of Sec. 6

### Behind proxy, `CodDbImporter` doesn't work.

Instead download cif files:
```shell
$ wget http://www.crystallography.net/cod/9008460.cif
```
then import them
```python
def import_cod_cif(filename):
    from pymatgen.io.cif import CifParser
    parser = CifParser(filename)
    pymatgen_structure = parser.get_structures(primitive=False)[0]
    structure = DataFactory('structure')()
    structure.set_pymatgen(pymatgen_structure)
    structure.store()
    return structure

structure_Al = import_cod_cif("9008460.cif")
```

### Calculation crashes at the following step:

```python
results = run(
    PwBandStructureWorkChain,
    code=code,
    structure=structure_Al
)
```
This is due to a bug (version inconsistency with other packages) of `aiida-quantumespresso`. To solve this issue,
```shell
$ pip install git+https://github.com/aiidateam/aiida-quantumespresso@develop
$ reentry scan
```

You can write proxy setting for pip in `~/.bashrc`:
```
export HTTPS_PROXY=foo.bar
export HTTP_PROXY=foo.bar
```

If above `pip install git+https:...` doesn't work, then
```
cd codes
git clone https://github.com/aiidateam/aiida-quantumespresso.git
cd aiida-quantumespresso
pip install -e .
reentry scan
```
You can check if the installation was succeeded or not by
```
$ pip list
...
aiida-quantumespresso           3.4.1     /home/max/codes/aiida-quantumespresso
...
```
You see not only the version, but also the location of files cloned from github.

## Known problems of Sec. 7


# Quick setup to run Sec.5 and later

## In command line
Note that using wget behind proxy, proxy setting in .wgetrc is necessary.
```shell
$ verdi quicksetup
$ verdi profile setdefault quicksetup
$ verdi computer setup -L tutor -H localhost -T local -S direct -w `echo $PWD/work` -n
$ verdi computer configure local tutor --safe-interval 5 -n
$ verdi code setup -L add --on-computer --computer=tutor -P arithmetic.add --remote-abs-path=/bin/bash -n
$ wget http://phonondb.mtl.kyoto-u.ac.jp/aiida_tutorial_2020_07_perovskites_v0.9.aiida
$ verdi import aiida_tutorial_2020_07_perovskites_v0.9.aiida
$ mkdir sssp_pseudos
$ wget http://phonondb.mtl.kyoto-u.ac.jp/SSSP_1.1_PBE_efficiency.tar.gz
$ tar -C sssp_pseudos -zxvf SSSP_1.1_PBE_efficiency.tar.gz
$ verdi data upf uploadfamily sssp_pseudos 'SSSP' 'SSSP pseudopotential library'
```

## In `verdi shell`
Store Si primitive cell structure in `verdi shell`.
```python
alat = 5.4
unit_cell = [[alat/2, alat/2, 0.], [alat/2, 0., alat/2], [0., alat/2, alat/2]]
structure = StructureData(cell=unit_cell)
structure.append_atom(position=(alat/4., alat/4., alat/4.), symbols="Si")
structure.append_atom(position=(0., 0., 0.), symbols="Si")
structure.store()
```

2x2x2 k-point mesh in `verdi shell`.
```
KpointsData = DataFactory('array.kpoints')
kpoints = KpointsData()
kpoints.set_kpoints_mesh([2, 2, 2])
```

`computer.yml`
```yaml
---
description: "localhost"
label: "localhost"
hostname: "localhost"
transport: local
scheduler: "direct"
work_dir: "/home/max/.aiida_run"
mpirun_command: "mpirun -np {tot_num_mpiprocs}"
mpiprocs_per_machine: "2"
shebang: "#!/bin/bash"
prepend_text: " "
append_text: " "
```

```shell
$ verdi computer setup --config computer.yml
$ verdi computer configure local localhost
```

`code.yml`
```yaml
---
label: "qe-6.5-pw"
description: "quantum_espresso v6.5"
input_plugin: "quantumespresso.pw"
on_computer: true
remote_abs_path: "/usr/local/bin/pw.x"
computer: "localhost"
prepend_text: "ulimit -s unlimited"
append_text: " "
```

```shell
$ verdi code setup --config code.yml
```