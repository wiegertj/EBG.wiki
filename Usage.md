EBG is used as a command line tool. After installation via conda or pip call `ebg -h` from the command line to get an overview over the parameters of EBG:
```
usage: ebg [-h] -msa MSA -tree TREE -model MODEL [-o O] [-t T] [-raxmlng RAXMLNG] [-redo]

Educated Bootstrap Guesser

options:
  -h, --help        show this help message and exit
  -msa MSA          PATH absolute path to the MSA file in .fasta format
  -tree TREE        PATH absolute path to the tree file in newick format (.bestTree)
  -model MODEL      PATH absolute path to the raxml-ng model file (.bestModel)
  -o O              VALUE output folder name, overwrites all files if already existing default: EBG_output
  -t T              c | r | b type of prediction: (c)lassification, (r)egression, (b)oth default: b
  -raxmlng RAXMLNG  PATH path to RAxML-NG default: raxml-ng
  -redo             if set, all existing results will be overwritten

```

The tree file has to be in newick, and the MSA file in fasta format. Please provide the **absolute** paths to the files as input.
The model file must be a model file produced by RAxML-NG (i.e. _.bestModel_).\
By default EBG assumes that the raxml-ng command is available. If thats not the case please provide the **absolute** path to the raxml-ng executable.

