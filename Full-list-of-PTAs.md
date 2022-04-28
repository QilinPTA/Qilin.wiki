Note that the symbol <em>k</em> used in the table should be replaced with a concrete small constant like 1 or 2.

| PTA patterns/commands  | Description  | Reference  |
|---|---|---|
| -pta=<em>insens</em> | Andersen's context-insensitive analysis | https://link.springer.com/chapter/10.1007/3-540-36579-6_12 |
| -pta=<em>k</em>c   | <em>k</em>-callsite-sensitive pointer analysis (denoted <em>k</em>CFA). | https://www.cse.psu.edu/~trj1/cse598-f11/docs/sharir_pnueli1.pdf|
| -pta=<em>k</em>o   | <em>k</em>-object-sensitive pointer analysis (denoted <em>k</em>OBJ).     | https://dl.acm.org/doi/abs/10.1145/1044834.1044835 | 
| -pta=<em>k</em>t   | <em>k</em>-type-sensitive pointer analysis (denoted <em>k</em>TYPE).      | https://dl.acm.org/doi/abs/10.1145/1926385.1926390 |
| -pta=<em>k</em>h   | hybrid <em>k</em>-object-sensitive pointer analysis. | https://dl.acm.org/doi/10.1145/2499370.2462191 |
| -pta=<em>k</em>ht   | hybrid <em>k</em>-type-sensitive pointer analysis. | https://dl.acm.org/doi/10.1145/2499370.2462191 |
| -pta=B-2o | BEAN-guided 2OBJ. Only k=2 is supported. | https://link.springer.com/chapter/10.1007/978-3-662-53413-7_24 |
| -pta=D-2o | Data-driven 2OBJ. Only k=2 is supported. | https://dl.acm.org/doi/10.1145/3133924 |
| -pta=D-2c | Data-driven 2CFA. Only k=2 is supported. | https://dl.acm.org/doi/10.1145/3133924 |
| -pta=M-<em>k</em>o | MAHJONG-guided <em>k</em>OBJ. | https://dl.acm.org/doi/10.1145/3062341.3062360 |
| -pta=M-<em>k</em>c | MAHJONG-guided <em>k</em>CFA. | https://dl.acm.org/doi/10.1145/3062341.3062360 |
| -pta=E-<em>k</em>o | EAGLE-guided <em>k</em>OBJ. | https://dl.acm.org/doi/10.1145/3360574 |
| -pta=T-<em>k</em>o | TURNER-guided <em>k</em>OBJ. | https://drops.dagstuhl.de/opus/volltexte/2021/14059/ |
| -pta=Z-<em>k</em>o | ZIPPER-guided <em>k</em>OBJ. | https://dl.acm.org/doi/10.1145/3276511 |
| -pta=Z-<em>k</em>c | ZIPPER-guided <em>k</em>CFA. | https://dl.acm.org/doi/10.1145/3276511 |
| -pta=Z-<em>k</em>o -cd | The context debloated version of ZIPPER-guided <em>k</em>OBJ. | https://doi.org/10.1109/ASE51524.2021.9678880 |
| -pta=<em>k</em>o -cd | The context debloated version of <em>k</em>OBJ. | https://doi.org/10.1109/ASE51524.2021.9678880 |
| -pta=s-<em>k</em>c | SELECTX-guided <em>k</em>CFA. | https://doi.org/10.1007/978-3-030-88806-0_13 |

