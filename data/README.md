No files should live at the root of ./ except this README.

01_input is specifically for incoming files. Sources of data given to us via internet, etc.
02_transform is for any scripts (python, R, bash) to transform input data to intermediate.
03_intermediate is for the output of scripts. It is for transformed data. If multiple stages are needed, feel free to make subdirectories. This is the busiest folder, so please try to keep it organized by making a subdir for whatever approach you are using, if it is clear there are multiple agents and approaches happening.
04_visualization is for visualization scripts. R is my prefered language, but python can be fast and easy. Both scripts and the output visualizations go here.
05_products is for finished products. In general, you will need clearance from the user to move something here, but if you finished the task very clearly and are confident in the results, you can move something here directly.


The general understanding is that no files get edited in place. If a file is being transformed, then the script used to do so should write to a different file. If you are manually doing edits, manually copy the file before making your edits. Nothing should be thrown away either.
