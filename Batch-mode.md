If you need to run large analysis you may be interested to use the batch mode. For this purpose you just have to create a **ubatch.ufr** file. This **ubatch.ufr** file is just a text file with the following instruction:

path my_analysis_directory
job my_analysis.dat

Note that your **ubatch.ufr** file may contain several jobs to perform. 

Then you just have to run the **Ubatch.m** script in the directory where you put your **ubatch.ufr** file. This can thus be run in batch mode on HPC clusters. 