# AiiDA virtual hands-on tutorial in 2021 Spring

# Hands-on environment of combination-1

* https://aiida-tutorials.readthedocs.io/en/latest/pages/2020_Intro_Week/index.html
* https://quantum-mobile.readthedocs.io/en/latest/releases/versions/21.03.18-qe.html

## Known problems of combination-1

### Pymatgen doesn't work.

A solution
```
pip install "pymatgen==2019.7.2"
```
From https://github.com/aiidateam/aiida-core/issues/4797, maybe the following is better?
```
pymatgen>=2019.7.2,<=2022.02.03,!=2019.9.7
```