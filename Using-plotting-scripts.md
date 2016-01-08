The following plotting Python scripts are included in the [`<Decond>/python/plot/`](https://github.com/decond/decond/tree/master/python/plot) directory:
   * [`plot-corr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-corr.py):  
     plots [`/nCorr`](Correlation-data-file-(corr.c5)#explaining-the-datasets) data, that is Fig. 2 of the paper [\[1\]][Tu2014].

   * [`plot-rdf-D-ecdec.py`](https://github.com/decond/decond/blob/master/python/plot/plot-rdf-D-ecdec.py):  
     plots Fig. 1 of the paper [\[1\]][Tu2014].

   * [`plot-sdcorr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-sdcorr.py):  
     plots [`/spatialDec/decCorr`](Correlation-data-file-(corr.c5)#explaining-the-datasets), that is Fig. 3 of the paper [\[2\]][Tu2014a].

   * [`plot-edf-D-ecdec.py`](https://github.com/decond/decond/blob/master/python/plot/plot-edf-D-ecdec.py):  
     plots the figure that is similar to Fig. 1 in the paper [\[1\]][Tu2014] but with energy decomposition.

   * [`plot-edcorr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-edcorr.py):  
     plots [`/energyDec/decCorr`](Correlation-data-file-(corr.c5)#explaining-the-datasets), that is the figure similar to Fig. 3 in the paper [\[2\]][Tu2014a] but with energy decomposition.

Users are suggested to use these scripts (`plot-*.py`) with the following steps:

   1. Read the help message and check the available options for the script  
      ```
      plot-*.py -h
      ```

   2. Provide the appropriate data file and plot the figure with the default settings 
      ```
      plot-*.py <corr.c5 or decond.d5>
      ```
      The output `.eps` files at this step may look weird; users have to do some customization in the next step.

   3. Examine the output `.eps` files to have an idea about the data ranges and then modify the plotting script accordingly. In the script, a code block has been marked for the user, for example, at line 20 of [`plot-corr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-corr.py#L20):  
      ```python
# ===================== customization =======================
# set usetex to False
# if UnicodeDecodeError occurs or the output eps is blank
usetex = True

# e.g. label = ['cation', 'anion']
label = None
...
...
...
# ===========================================================
      ``` 
      This block is the starting place for the users to do some customization, such as the plotting label, color, and axis range. The scripts utilize the Python package [Matplotlib](http://matplotlib.org/). Thus users may do more advanced modification by referring to the [Matplotlib documents](http://matplotlib.org/devdocs/contents.html).

   4. After the customization, run the script again with the option `-c`, which tells the script to use the conditions provided in the `customization` code block to plot the figure
      ```
      plot-*.py <corr.c5 or decond.d5> -c
      ```

\[1\] [J. Chem. Phys. 141, 044126 (2014)][Tu2014]  
\[2\] [J. Chem. Phys. 141, 244507 (2014)][Tu2014a]

[Tu2014]: http://dx.doi.org/10.1063/1.4890741
[Tu2014a]: http://dx.doi.org/10.1063/1.4904382

## Note
If this error message shows up
```
UnicodeDecodeError: 'utf-8' codec can't decode byte 0xc5 in position 43: invalid continuation byte
```
it is likely that the TeX distribution is too old on the machine. In that case please set `usetex` to False as described in the script:
```
# ======= customization ========
# set usetex to False if UnicodeDecodeError occurred
usetex = True
```
