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

----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Tuesday: 07/10/25'

I noticed I couldn't deactivate my venv due to a missing file from mamba, which I installed along with miniforge.
I uninstalled everything and will be using Anaconda for my package installer today, and confirm the steps I've learned so far. 

1. Installed Anaconda
2. Storage
  2.1. I'll be using the same folder destination and trying to keep everything as similar as possible.
   Desktop\Poppy\My Portfolio\ds-portfolio-main
3. Base
   3.1. Open Anaconda Prompt
   3.1.1. Navigate to the folder in my-ds-portfolio
         dir
         cd %userprofile%
         cd desktop/poppy/my portfolio/portfolio/ds-portfolio-main/my-ds-portfolio
   3.1.2. Create a Vevn
         conda create -n ds-main python=3.11 -y
    - to activate the venv
          conda activate ds-main
    - to deactivate the venv
           conda deactivate
   3.1.3. Activate the ds-main vevn
           conda activate ds-main
    - now you'll be working from the venv ds-main instead of the Base.
   3.1.4. Install Packages to be used in this venv
           conda install jupyterlab pandas numpy seaborn scikit-learn ipykernel -y
    - This may take a while
      3.1.4.1. JupyterLab: for the browser UI or frontend presentation of the Python data.
      3.1.4.2. Pandas: for math modules,
      3.1.4.3. Numpy: for modules,
      3.1.4.4. Seaborn: for plotting modules,
      3.1.4.5. scikit-learn:
      3.1.4.6. ipkernel: for interpreting Python language.
   3.1.5. Register the kernel
      - This way, you can find it in the UI, should you want to switch between interpreters
            python -m ipykernel install --user --name ds-main --display-name "Python (ds-main)"
      - You have a kernelspec installed with the name ds-main, saved under jupyter\kernels folder
   3.1.6. Clone the repository locally
            git clone https://github.com/KePoppy/ds-portfolio.git my-ds-portfolio
   3.1.7. VS Code
      - You can view the current directory in your installed VS Code.
            code .
     3.1.7.1. You'll see the portfolio and all files under there. I just realised this exact file is located under the folder 'my-ds-portfolio'; I'm still not sure where I wanted to keep this diary update.
   3.1.8. Commit changes
      - For now, I will commit to the GitHub UI I am the only contributor.

I'll deactivate the venv dis-main so I can watch a Python lesson, so I can start practising with the files I downloaded from Stats SA.
      
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

