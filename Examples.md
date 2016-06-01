This page is for example plots.  If you have a nice plot made with `prima.py` that would add something to this collection, feel free to add it (you need a GitHub account).

## A simple oxide heterostructure

![pseudocubic LaVO₃|SrTiO₃ heterostructure](http://i.imgur.com/AOlShL5.png)

A “toy” oxide heterostructure made of one cubic unit cell of LaVO₃ stacked on one cubic unit cell of SrTiO₃.  Created using the options
```
prima.py V:dxy&dxz&dyz:3,0,0:3:V-t2g Ti:dxy&dxz&dyz:0,0,3:3:Ti-t2g -L -o prima.ps --scf prima_sample.scf2 -X 300 -Y 400
```

## Antiferromagnetic NiO

![AFM NiO in GGA (U=0)](http://i.imgur.com/Aip8ENV.png)![AFM NiO in GGA+U (U=7eV)](http://i.imgur.com/QYmtUf8.png)

Antiferromagnetic nickel oxide (one spin channel) in GGA and GGA+U with U=7eV (Fermi level shifted for better comparison).

Created using the options
```
prima.py -OHelvetica -T5 -t0 -S14 -KLu -e -10.5 -E 11.5 Ni1:tot:0,1.5,0 Ni2:tot:.1,.2,2:.5 O:tot:1.5,0,0 -D2.5 -A1 -X340 -Y550
```

## Combining spins

To illustrate the two [spin-combination options](https://github.com/eassmann/prima.py#mixing-spins) `--mix-spins` and `--join-spins`, we use ferromagnetic Fe.  Here, `--join-spins` shows both ↑ and ↓ bands, while `--mix-spins`, which shows only the ↓ bands, is quite meaningless.

![FM Fe with --join-spins](http://i.imgur.com/d0PN24c.png)
![Fm Fe with --mix-spins](http://i.imgur.com/Z4GXZtg.png)

Created using the options (for `--join-spins`)
```
prima.py -j all↑:tot:1,0,0:1:up all↓:tot:-1,0,0:-1:dn --join-spins -e -9 -E 10 -D 1 -X 260 -Y 300
```