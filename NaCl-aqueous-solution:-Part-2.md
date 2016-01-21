Part 2
======
In [[part 1|NaCl-aqueous-solution:-Part-1]], we have obtained several `corr.c5` files. In part 2, we use [`dec`](https://github.com/decond/decond/wiki/Using-dec) to analyze those data, and use the included [[Python plotting scripts|Using plotting scripts]] to visualize the results.

Visualizing data helps us to determine various parameters needed for analyzing data, such as the fitting range. It is thus common to use the plotting scripts and `dec` alternatively in the workflow, as described below.

Before we start, let's make sure we are in the `~/nacl-tutorial/5-md-nve` directory.
```
cd ~/nacl-tutorial/5-md-nve
```

1. Copy the `plot-corr.py` script  
   It is recommended to copy the plotting script out first, so that we can modify it freely without losing the original one. In this tutorial, let's copy the script to our current directory

   ```
   cp ~/local/decond/python/plot/plot-corr.py .
   ```

   > If you installed Decond in a different place, remember to change the path accordingly.
   
2. Plot `md0/corr.c5` with `plot-corr.py`  
   Run the plotting script by
   ```
   ./plot-corr.py corr.c5
   ```

   You should now obtain a file called `corr.eps`, which looks like this:  
   ![nacl-corr1.png](assets/nacl-corr1.png)

   > **NOTE:**
   > If error occurs or the `corr.eps` is blank, it is likely that the problem is from TeX. So please modify the plotting script by changing  
   > ```
   > usetex = True
   > ```
   > to
   > ```
   > usetex = False
   > ```


2. [`dec new`](Using dec#new)

3. [`dec report`](Using dec#report)

4. [`plot-rdf-D-ecdec.py`](https://github.com/decond/decond/blob/master/python/plot/plot-rdf-D-ecdec.py)

5. [`plot-sdcorr.py`](https://github.com/decond/decond/blob/master/python/plot/plot-sdcorr.py)

6. [`dec add`](Using dec#add)

7. [`dec fit`](Using dec#fit)

8. [`dec window`](Using dec#window)