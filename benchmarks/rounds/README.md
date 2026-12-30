# Score tables of accuracy rounds

Tables of rounds defined in [colabfold-agents-foldbench/rounds](https://github.com/sokrypton/colabfold-agents-foldbench/tree/main/rounds),
as its README asks for them: the run folders without the structures.

| file | round | card | builds | models, mode | targets | seeds |
|---|---|---|---|---|---|---|
| `R3-l40-s156-161-tables.tgz` | R3, sparse pair attention on Ada (`LF_SPARSE_GRID80_WIDE_SM89=1`, #1302) | six NVIDIA L40 (sm_89, 142 SMs), one seed a card | colabfold-cuda `41f3cd07`, `bash build.sh af3 --archs=89`, arm n with `--define=LF_SPARSE_GRID80_WIDE_SM89=1`; CUDA 12.8.1, g++ 13.3.1 | Boltz-2 and RoseTTAFold3, `--no-fp8 --approx=2` | `rounds/subset-961.txt` | 156 to 161 |

`R3-l40-s156-161-tables.tgz` holds `runs/R3-{o,n}-{boltz2,rosettafold3}-nofp8-s{156..161}`, 24 runs scored with the kit at `05dfd7f`:
`run.json`, `status.csv`, `run.out`, `summary.csv`, `coverage.csv`, `eval/` and `eval-self/` without the structures (no `pred`, no
`eval/post`). Absolute paths of the machine that scored them are rewritten to the kit's relative ones (`runs/…`, `data/…`, `scorer/…`).
The kit's `compare.py` and `ligands.py` print the same from these folders as from the full runs.
