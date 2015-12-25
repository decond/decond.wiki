# `dec`

`dec` is a Python script that wraps several subcommands: `new`, `add`, `fit`, `window`, and `report`. It is used to analyze the [`corr.c5`](Correlation data file (corr.c5)) files and to manipulate the [`decond.d5`](Processed correlation data file (decond.d5)) files.

Typing `dec -h` shows the help message of `dec` itself:
```
usage: dec [-h] {report,add,new,window,fit} ...

Decond analysis tool, use subcommands to perform tasks

optional arguments:
  -h, --help            show this help message and exit

subcommands:
  dec subcommand -h for more specific help. Note that all the subcommands
  will create new output instead of overwriting existing data

  {report,add,new,window,fit}
    new                 new decond analysis from corr.c5 data
    add                 add corr.c5 data to existing decond.d5
    fit                 change fit ranges of existing decond.d5
    window              change binning window of existing decond.d5
    report              show an overall report to standard output
```

Typing `dec <subcommand> -h` shows the help message of the corresponding subcommand.


## Subcommands

### `new`
Creates a new `decond.d5` from the given `corr.c5` file(s) with the Cesàro fitting[\[1\]][Tu2014] ranges given by the `-f` option. Note that one can use `-f` option for multiple times in one command.
```
usage: dec new [-h] -f BEGIN END [-o OUT] corr [corr ...]

positional arguments:
  corr                  correlation data file. <corr.c5>

optional arguments:
  -h, --help            show this help message and exit
  -f BEGIN END, --fit BEGIN END
                        fitting range in ps. Multiple ranges are allowed, ex.
                        -f <b1> <e1> -f <b2> <e2> ...
  -o OUT, --out OUT     output decond file, default <decond.d5>
```

The created `decond.d5` contains the averaged data of the given `corr.c5` files, as well as the Cesàro summed data and the fitted results.


### `add`
Adds the given `corr.c5` file(s) to the existing data of the `decond.d5` and outputs the results to a new `decond.d5` file. One can choose to change the fitting ranges or not; the `-f` argument is optional. Note that `dec` will refuse to overwrite any file, please ensure the input and output decond files have different filenames.
```
usage: dec add [-h] [-f BEGIN END] [-o OUT] decond corr [corr ...]

positional arguments:
  decond                decond analysis file. <decond.d5>
  corr                  correlation data file. <corr.c5>

optional arguments:
  -h, --help            show this help message and exit
  -f BEGIN END, --fit BEGIN END
                        fitting range in ps. Multiple ranges are allowed, ex.
                        -f <b1> <e1> -f <b2> <e2> ...
  -o OUT, --out OUT     output decond file, default <decond.d5>
```

### `fit`
Changes the fitting ranges of the given `decond.d5` and outputs the results to a new `decond.d5`. Note that `dec` will refuse to overwrite any file, please ensure the input and output decond files have different filenames.
```
usage: dec fit [-h] -f BEGIN END [-o OUT] decond

positional arguments:
  decond                decond analysis file. <decond.d5>

optional arguments:
  -h, --help            show this help message and exit
  -f BEGIN END, --fit BEGIN END
                        fitting range in ps. Multiple ranges are allowed, ex.
                        -f <b1> <e1> -f <b2> <e2> ...
  -o OUT, --out OUT     output decond file, default <decond.d5>
```

### `window`
Changes the decomposition window sizes of the given `decond.d5` and outputs the results to a new `decond.d5`. Note that `dec` will refuse to overwrite any file, please ensure the input and output decond files have different filenames.
```
usage: dec window [-h] [-s WINDOW] [-e WINDOW] [-o OUT] decond

positional arguments:
  decond                decond analysis file. <decond.d5>

optional arguments:
  -h, --help            show this help message and exit
  -s WINDOW, --spatial WINDOW
                        spatial window, default = 1.
  -e WINDOW, --energy WINDOW
                        energy window, default = 1.
  -o OUT, --out OUT     output decond file, default <decond.d5>
```

`WINDOW` should be an integer, when being set the corresponding bin size (`-s` for spatial `-e` for energy) will be scaled by this factor.

### `report`
Prints several numerical results of the given `decond.d5` to the standard output, including the diffusion constants, the total and decomposed electrical conductivities, and their standard errors. 
```
usage: dec report [-h] decond

positional arguments:
  decond      decond analysis file. <decond.d5>

optional arguments:
  -h, --help  show this help message and exit
```

## Examples
1. 10 MD simulations have been run and 10 `corr.c5` are obtained in the directories `md0`, `md1`, ... `md9`. One can now run `dec new` to create `decond.d5`. To avoid future name collision, one can name the output filename to `decond-0-9.d5`. The following command also sets two fitting ranges, one is from 60 ps to 80 ps and the other from 80 ps to 100 ps.  
   ```
   dec new -f 60 80 -f 80 100 md[0-9]/corr.c5 -o decond-0-9.d5
   ```

2. 10 more MD simulations have been performed with `corr.c5` in the directories `md10`, `md11`, ... `md19`. To add these 10 new samples into account, one can use `dec add` by providing the old `decond-0-9.d5` and the new `corr.c5` files:  
   ```
   dec add decond-0-9.d5 md1[0-9]/corr.c5 -o decond-0-19.d5
   ```

   Of course, one can choose to create the `decond-0-19.d5` from the beginning by using `dec new`:  
   ```
   dec new -f 60 80 -f 80 100 md[01][0-9]/corr.c5 -o decond-0-19.d5
   ```
   However, this approach will take longer time since `dec` has to process both the old and new data files.

3. Users may choose to change the fitting range later (50 ps to 100 ps in this case):  
   ```
   dec fit -f 50 100 -o decond-0-19-changefit.d5
   ```

4. Users may also change the data bin size windows:
   ```
   dec window -s 3 decond-0-19.d5 -o decond-0-19-s3.d5
   ```
   If the original spatial bin size is 0.1 nm, it will become 0.3 nm in the new `decond-0-19-s3.d5` file.

5. To examine the diffusion constants and conductivities:  
   ```
   dec report decond-0-19.d5
   ```

## Reference:
\[1\] [J. Chem. Phys. 141, 044126 (2014)][Tu2014]  

[Tu2014]: http://dx.doi.org/10.1063/1.4890741