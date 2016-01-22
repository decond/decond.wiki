Part 2. Analyzing
=================
In [[part 1|NaCl-aqueous-solution:-Part-1.-Sampling]], we have obtained several `corr.c5` files. In part 2, we use [`dec`](https://github.com/decond/decond/wiki/Using-dec) to analyze those data and use the included [[Python plotting scripts|Using plotting scripts]] to visualize the results.

Visualizing data helps us to determine various parameters needed for analyzing, such as the fitting range. It is thus common to use the plotting scripts and `dec` alternatively in the workflow, as shown below.

Before we start, let's make sure we are in the `~/nacl-tutorial/5-md-nve` directory.
```
cd ~/nacl-tutorial/5-md-nve
```

1. Copy `plot-corr.py`  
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

   This figure shows the correlation for the whole time range. However, the strong correlation only persists for a short time, so it is not informative to plot like this. Let's do some modification in the next step.

   > **NOTE:**
   > If error occurs or the `corr.eps` is blank, it is likely that the TeX system on your machine does not behave nicely with Python. In that case, please modify the plotting script by changing  
   > ```
   > usetex = True
   > ```
   > to
   > ```
   > usetex = False
   > ```
   > 
   > However, it is just a workaround. It is recommended to find another machine, such as your own laptop, to run the plotting scripts for production purpose.

3. Customize `plot-corr.py`  
   Edit the file `plot-corr.py` and change the three variables `label`, `color`, and `xmax` from `None` to
   ```
   label = ['Na$^+$', 'Cl$^-$']
   color = ['b', 'g', 'b', 'r', 'g']
   xmax = 1
   ```
   and run the script again
   ```
   ./plot-corr.py corr.c5
   ```

   You should now see the new `corr.eps` look like this  
   ![nacl-corr2.png](assets/nacl-corr2.png)


4. Get `.d5` file  
   From the `corr.eps` obtained in the previous steps, we know the strong correlation persists for only a few 0.1 ps. So it is safe to choose the fitting range as, say, 80 to 100 ps. Run [`dec new`](Using dec#new) to fit the data and get `.d5` file
   ```
   dec new -f 80 100 md[0-9]/corr.c5 -o decond-0-9.d5
   ```
   Here we explicitly set the output filename as `decond-0-9.d5`.


5. Get diffusion constant and conductivity  
   With the `d5` file, it is easy to get the diffusion constant and conductivity by running [`dec report`](Using dec#report)
   ```
   dec report decond-0-9.d5
   ```
   You should see the results in the standard output:
   ```
   Diffusion
   =========
   Fit (ps)        Diffusion (m$^2$ s$^{-1}$)
   [  80.  100.]      [  1.88536636e-09   2.18164519e-09]
                   +/-[  1.23301379e-11   1.25389984e-11]


   Electrical conductivity
   =======================
   Fit (ps)        Electrical conductivity (S m$^{-1}$)
   [  80.  100.]      [ 6.70049071  7.75344976 -0.51314763 -2.18849956  0.1176902 ]
                   +/-[ 0.04382065  0.04456293  0.12871413  0.11096887  0.24601412]
                   Total: 9.68016048199 +/- 0.178669087836
   ```


6. Copy `plot-rdf-D-ecdec.py`  
   Similar to step 1
   ```
   cp ~/local/decond/python/plot/plot-rdf-D-ecdec.py .
   ```


7. Run `plot-rdf-D-ecdec.py`  
   ```
   ./plot-rdf-D-ecdec.py decond-0-9.d5
   ```
   The output file is `rdf-D-ecdec.eps` and looks like  
   ![nacl-rdf-D-ecdec-1.png](assets/nacl-rdf-D-ecdec-1.png)


8. Customize `plot-rdf-D-ecdec.py`  
   Improve the previous figure by modifying the following variables in `plot-rdf-D-ecdec.py`

   ```
   label = ['Na$^+$', 'Cl$^-$']
   color = ['b', 'g', 'b', 'r', 'g']
   threshold = 0.1
   rdf_top = 6
   D_top = 0.3
   D_bottom = -0.1
   sig_top = 12
   sig_bottom = 2
   D_yticks = np.arange(-0.1, 0.31, 0.1)
   sig_yticks = np.arange(2, 12.1, 2)
   ylabel_coord = (-0.15, 0.5)
   ```

   Run the script again
   ```
   ./plot-rdf-D-ecdec.py decond-0-9.d5
   ```

   The new `rdf-D-ecdec.eps` should look like:  
   ![nacl-rdf-D-ecdec-2.png](assets/nacl-rdf-D-ecdec-2.png)


9. Copy `plot-sdcorr.py`  
   Similarly
   ```
   cp ~/local/decond/python/plot/plot-sdcorr.py .
   ```


10. Run `plot-sdcorr.py`  
   ```
   ./plot-sdcorr.py decond-0-9.d5
   ```
   The output file is `sdcorr.eps` and looks like  
   ![nacl-sdcorr-1.png](assets/nacl-sdcorr-1.png)

   The figure does not give us much information, because the strong correlation occurs within only several 0.1 ps as shown in step 3. We have to customize the script to plot only the relevant data.

11. Customize `plot-sdcorr.py`  
   Improve the previous figure by modifying the following variables in `plot-sdcorr.py`

   ```
   label = ['Na$^+$', 'Cl$^-$']
   threshold = 0.1  # e.g. threshold = 0.1
   tmin, tmax = 0, 0.8
   rmin, rmax = 2, 8
   xticks = np.arange(0, 0.8, 0.2)
   cbounds = np.arange(-0.2, 2.001, 0.05)
   colorbar_ticks = np.arange(0, 2.001, 0.5)
   crange = 2
   ```

   Run the script again
   ```
   ./plot-sdcorr.py decond-0-9.d5
   ```

   The new `sdcorr.eps` should look like:  
   ![nacl-sdcorr-2.png](assets/nacl-sdcorr-2.png)


### Exercise
- Run more simulations and `decond` to get more `md*/corr.c5`, and then use [`dec add`](Using dec#add) to add those new data into existing `decond-0-9.d5`.

- Use [`dec fit`](Using dec#fit) to change/add fitting ranges, and then run `dec report` to see the differences.

- Use [`dec window`](Using dec#window) to enlarge the spatial bin size of `decond-0-9.d5`, and then plot `rdf-D-ecdec.eps` to see the difference.