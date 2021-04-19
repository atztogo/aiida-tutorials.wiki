AiiDA virtual hands-on tutorial in 2021 Spring

# Data mirrors

* http://phonondb.mtl.kyoto-u.ac.jp/aiida_tutorial_2020_07_perovskites_v0.9.aiida
* http://phonondb.mtl.kyoto-u.ac.jp/SSSP_1.1_PBE_efficiency.tar.gz

# Hands-on environment of combination-1

* https://aiida-tutorials.readthedocs.io/en/latest/pages/2020_Intro_Week/index.html
* https://quantum-mobile.readthedocs.io/en/latest/releases/versions/21.03.18-qe.html

## Known problems of Sec. 1 with combination-1

### We will not use AWS.
### Windows setup

## Known problems of Sec. 2 with combination-1

### The sentence below will be updated.

`notes on how to open the pdf on AWS`

### Pymatgen doesn't work.

A solution
```
pip install "pymatgen==2019.7.2"
```
From https://github.com/aiidateam/aiida-core/issues/4797, maybe the following is better?
```
pymatgen>=2019.7.2,<=2022.02.03,!=2019.9.7
```

### `Int(6)` may be better than `pk=4`. 
`pk=4` is not a unique identifier, which may confuse participants. Replacing by `Int(6)` will not break the logic of the documentation.
```
builder.x = load_node(pk=4)
```

### Xcrysden is not installed

A solution: Remove document related to Xcrysden.

### The sentence below may not be understood without code snippet by beginners.

Modify the python dictionary pw_dict so that the wave-function cutoff is now set to 20 Ry.

A solution: Add a line
```
pw_dict['SYSTEM']['ecutwfc'] = 20
```

## Known problems of Sec. 3 with combination-1

## Known problems of Sec. 4 with combination-1

## Known problems of Sec. 5 with combination-1

## Known problems of Sec. 6 with combination-1

## Known problems of Sec. 7 with combination-1

## Known problems of Sec. 8 with combination-1

## Known problems of Sec. 9 with combination-1

