The trick to creating programs that do not require installation is taking advantage of the modules loaded onto the SCC as well as the shared file storage system. 

It is likely that your code will require loading some module of software. Your batch script should include these loads directly like [here](https://github.com/Boston-University-Microbiome-Initiative/BUfqdump/blob/cf328817ccfc9461f76148667f829b7a28b78c67/fqdump.qsub#L17).

If your batch script requires an input file, you can also place module loads there, like with the [16s pipeline inputs file](https://github.com/Boston-University-Microbiome-Initiative/BU16s/blob/d23a2477fa3f83f81869844705f706ba874fc11e/TEST_inputs.sh#L22-L23). In this case, modules are loaded when the [inputs file is sourced in the batch script](https://github.com/Boston-University-Microbiome-Initiative/BU16s/blob/d23a2477fa3f83f81869844705f706ba874fc11e/bu16s.qsub#L17-L23)

The 16s pipeline is interesting in that it uses a specific conda environment. Because of the shared file system on the SCC, specific conda environments can be loaded by providing the full path to the conda environment:

```bash
module load miniconda
conda activate /path/to/.conda/envs/conda_env
```
If a package is not available as a module and cannot be conda installed, the SCC team should be able to help you out with creating a module for it. Ultimately, scripts should be able to be written so that SCC users never need to worry about installation.
