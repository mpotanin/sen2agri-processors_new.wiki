# Install

## Prerequisites 

### **Ubuntu Server 18.04 LTS, x64-bit(x86)**

### python 3.8
- `sudo apt update`
- `sudo apt install software-properties-common`
- `sudo add-apt-repository ppa:deadsnakes/ppa`
- `sudo apt update`
- `sudo apt install python3.8`
- `nano ~/.bash_aliases` (add two line: "alias python=python3.8" and "alias python3=python3.8", save and exit nano)
- `source ~/.bash_aliases`
- `sudo update-alternatives --install /usr/bin/python python /usr/bin/python3.8 10`


Check that python3.8 is installed and alias is correct, run: `python --version`

### pip, numpy, python-dev
- `sudo apt install python3-pip`
- `sudo apt install libpython3.8-dev`
- `sudo apt-get install python-setuptools`
- `sudo apt-get install -f`
- `sudo dpkg --configure -a`
- `sudo apt-get install -f`
- `python -m pip install Cython`
- `python -m pip install numpy`

### cmake3x
- `sudo apt-get install cmake`
- `sudo apt-get upgrade`

### Orfeo ToolBox 7.1.0
- `curl https://www.orfeo-toolbox.org/packages/archives/OTB/OTB-7.1.0-Linux64.run --output OTB-7.1.0-Linux64.run`
- `chmod +x ~/OTB-7.1.0-Linux64.run`
- `./OTB-7.1.0-Linux64.run`

!!! Don't pay attention to warning: ModuleNotFoundError: No module named 'numpy' 

## Install libraries (pip, numpy, GDAL, boost, OpenGL  etc)
- `sudo add-apt-repository ppa:ubuntugis/ppa`
- `sudo apt-get install gdal-bin` (check gdal is installed ``gdalinfo --version``)
- `sudo apt-get install libgdal-dev`
- `export C_INCLUDE_PATH=/usr/include/gdal`
- `export GDAL_DATA=/usr/share/gdal`
- `export CPLUS_INCLUDE_PATH=/usr/include/gdal`
- `gdalinfo --version`
- **`python -m pip install GDAL==2.4.2`** (!specify GDAL version from gdalinfo)
- `python -m pip install lxml`
- `sudo apt-get install libgl1-mesa-dev` (OpenGL dev libs)
- `sudo apt-get install freeglut3-dev` 
- `sudo apt-get install libboost-all-dev`
- `python -m pip install psutil`

## Clone and Build
- `cd ~`
- `git clone https://github.com/mpotanin/sen2agri-processors_new`
- `. ~/OTB-7.1.0-Linux64/otbenv.profile` (sets PATH and path for cmake)
- `cd sen2agri-processors_new`
- `cmake ./CMakeLists.txt`
- `make`

## Copy Artifacts into OTB folder:
- `cp otbapp_* ~/OTB-7.1.0-Linux64/lib/otb/applications`
- `cp lib* ~/OTB-7.1.0-Linux64/lib`
- `cp bin/* ~/OTB-7.1.0-Linux64/bin`

## Check
- `. ~/OTB-7.1.0-Linux64/otbenv.profile`
- `otbcli_CropMaskImageClassifier -help` - app help info must be printed



# Convert AWS format to SciHub format +.jp2 to .tif files:  
- `cd ~`
- `git clone https://github.com/mpotanin/common_utils`
- `git clone https://github.com/mpotanin/run_cropmask`
- `export PYTHONPATH=~`
- `python ~/run_cropmask/aws2scihub.py -i [INPUT_FOLDER] -p [CPU_COUNT] -skip aws_to_scihub`

Примечание: значение параметра **-p** можно задать константой (1, 2, 3 ...) или в виде выражения: CPU_COUNT + 1, CPU_COUNT - 2, ...

# run_sen2agri python script
- `. ~/OTB-7.1.0-Linux64/otbenv.profile`
- `python ~/dev/run_cropmask/run_sen2agri.py -i [INPUT_FOLDER] -o [OUTPUT_FOLDER] -refp [REFERENCE_JSON] -ntrees [NUMBER_OF_TREES] -mtd [MAX_TREE_DEPTH] -ratio [TRAIN_VS_VALIDATION_RATIO]`

Где:
- INPUT_FOLDER - папка с сконвертированными сценами (обязательный)
- OUTPUT_FOLDER - папка с выходными результатами (обязательный)
- REFERENCE_JSON - эталоны в формате geojson (обязательный)
- NUMBER_OF_TREES - количество деревьев в модели Random Forest (default=100)
- MAX_TREE_DEPTH -максимальная глубина дерева (default=15)
- TRAIN_VS_VALIDATION_RATIO - соотношение полигонов для обучения и валидации (default=0.75)
