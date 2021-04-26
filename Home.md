AiiDA virtual hands-on tutorial in 2021 Spring

# Data mirrors

* http://phonondb.mtl.kyoto-u.ac.jp/aiida_tutorial_2020_07_perovskites_v0.9.aiida
* http://phonondb.mtl.kyoto-u.ac.jp/SSSP_1.1_PBE_efficiency.tar.gz

# Windows SSH client
To access the linux system in the virtual machine, we need an SSH client. For macOS and linux users, the unix-terminals are built in their systems. But Windows users have to prepare it. Unfortunately I don't use Windows, it's difficult for me to choose the best one. So if somebody is familiar with Windows SSH client, I appreciate your help in testing and documenting on Windows SSH client. Otherwise we will maybe prepare documentation to recommend WSL or WSL2.

# Quantum mobile
We are considering using the following release of Quantum mobile.
https://quantum-mobile.readthedocs.io/en/latest/releases/versions/21.03.18-qe.html
or
https://quantum-mobile.readthedocs.io/en/latest/releases/versions/20.11.2a.html
21.03.18-qe is made for QE (quantum espresso) workshop. But I guess this is fine for the above tutorial material. In addition, AiiDA v1.5.2 is the same one as that I currently use for my daily research.
20.11.2a contains an AiiDA a little bit older than that in 21.03.18-qe, but I think this version has no difference from AiiDA v1.5.2 to perform the tutorial material.
If these Quantum mobile releases are not suitable, we will create a virtual machine following the procedure https://quantum-mobile.readthedocs.io/en/latest/developers/customize.html.

# Hands-on environment of combination-1

* https://aiida-tutorials.readthedocs.io/en/latest/pages/2020_Intro_Week/index.html
* https://quantum-mobile.readthedocs.io/en/latest/releases/versions/21.03.18-qe.html

## Known problems of Sec. 1 with combination-1

`~/.ssh/config` should be modified as follows,
```
Host aiidatutorial
    Hostname 127.0.0.1
    Port 2222
    User max
    ForwardX11 yes
    ForwardX11Trusted yes
    LocalForward 8888 localhost:8888
    LocalForward 5000 localhost:5000
    ServerAliveInterval 120
```

### We will not use AWS.
### Windows setup

## Known problems of Sec. 2 with combination-1

### The sentence below will be updated.

`notes on how to open the pdf on AWS`

### Pymatgen doesn't work.

A solution
```
% pip install "pymatgen==2019.7.2"
```
pip would not work behind proxy. In this case
```
% export https_proxy=your.proxy.server:8888
% pip install "pymatgen==2019.7.2"
```

From https://github.com/aiidateam/aiida-core/issues/4797, maybe the following is better?
```
pymatgen>=2019.7.2,<=2022.02.03,!=2019.9.7
```

### Port forwading of Xcrysden doesn't work on macOS & Xquartz

But this works on Quantum Mobile visual virtual machine.

### The sentence below may not be understood without code snippet by beginners.

Modify the python dictionary pw_dict so that the wave-function cutoff is now set to 20 Ry.

A solution: Add a line
```
pw_dict['SYSTEM']['ecutwfc'] = 20
```

### Importing AiiDA database may fail behind proxy
1. Write `~/.wgetrc`
```
$ cat ~/.wgetrc
http_proxy=http://your.proxy.server:8888/
https_proxy=https://your.proxy.server:8888/
```
2. Download the file and import it
```
% wget http://phonondb.mtl.kyoto-u.ac.jp/aiida_tutorial_2020_07_perovskites_v0.9.aiida
% verdi import aiida_tutorial_2020_07_perovskites_v0.9.aiida
```

## Known problems of Sec. 3 with combination-1

## Known problems of Sec. 4 with combination-1

## Known problems of Sec. 5 with combination-1

## Known problems of Sec. 6 with combination-1

## Known problems of Sec. 7 with combination-1

## Known problems of Sec. 8 with combination-1

## Known problems of Sec. 9 with combination-1

