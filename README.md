# ds-portfolio
This is my root file, not yet sure how to set up my portfolio, but I will be making dated notes here to help keep track of the changes made.

Thur: 02/10/25'
So far, I've learned:
  1. Why do we require isolated environments for projects?
    1.1. Venv allows isolation of projects, resulting in no package version clashes if certain projects run on different package versions
    1.2. Plus, they allow for undisturbed/non-interference in sensitive projects, the venv keeps all the work secured in that venv from external interference 
  2. Find your spot
     2.1. Where to locate your project files in your PC, mine is in Desktop\Poppy\My Portfolio\ds-portfolio-main
       2.1.1. All my Data Science files will be located in this folder 
  3. Venv
     3.1. Create a venv 
       3.1.NB. Not yet sure if I have it done correctly, but I will learn from the mistakes.
       3.1.1. I created a venv called ds using the miniconda cmd 
          "conda create -n ds python=3.11 -y" 
     3.2. Activated the venv
          "conda activate ds"   
        -It moved from base to ds environment 
     3.3. I installed the packages for that venv
          "conda install jupyterlab pandas numpy seaborn scikit-learn ipykernel -y"
       3.3.1. Registered a DS kernelspec
          'python -m ipykernel install --user --name ds --display-name "Python (ds)"'
     -This saves the specific packages installed as a selectable kernel in the kernel list, so you have pre-packaged library packages in your kernel options
     3. NB. I was lost and tried to create a venv my-env inside ds, which failed to activate
  4. Jupyter Notebook
     4.1. I opened a Jupyter notebook
        "Jupyter Notebook"
     -It took a little while before it started loading the connection and then opening a browser page with a README file 
     -I haven't coded anything yet, but I still want to make sure I know how to get to and close my work 
 5. Closing current Venv
    5.1. Run in the shell
        "conda deactivate"
      -This returns you to the base environment 
6. Reactivate the venv
   6.1. Always remember the venv name you want to activate
      "conda activate ds"
    -You'll move from shell to venv command
7. Base project
   7.1. When you have a base environment with base packages installed in it, you can  clone it when creating a new venv. This allows your project to be created with the base packages in the base project if you use the same packages in your projects.


        
        
