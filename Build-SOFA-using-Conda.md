1. create a conda environment
2. install SOFA
  - install builder tools and Cmake
  - install Dependencies
3. install pybind11: on conda: `conda install -c conda-forge pybind11` [FLAG].
4. prepare source and build directories
5. checkout SOFA and its plugins (fetchables can be done later, or not) [BE CAREFUL TO TAKE THE SAME BRANCH VERSIONS FOR ALL!!![FLAG]]    
  example:
  `git clone -b v23.06 https://github.com/sofa-framework/sofa.git`
  `git clone https://github.com/SofaDefrost/SPLIB.git`
  `git clone -b v23.06 https://github.com/SofaDefrost/STLIB.git`
  `git clone -b v23.06 https://github.com/SofaDefrost/SoftRobots.git`
  `git clone -b v23.06 https://github.com/SofaDefrost/SoftRobots.Inverse.git`
  `git clone -b v23.06 https://github.com/SofaDefrost/ModelOrderReduction.git`
  `git clone -b v23.06 https://github.com/SofaDefrost/Cosserat.git`
6. cmake-gui from conda environment
7. confirm cmake
  - set source to Sofa source folder
  - set direction to build directory
  - In Environment, add the key/value: PYTHON_EXECUTABLE/[path to your conda's python(.conda/bin/python3)] [FLAG]????
  - run "configure" a first time (select options as explained in the tutorial)
  - check Values for fetchable plugins if you haven't previously checked them out (`SOFA_FETCH_XXX` with XXX BEAMADAPTER and SOFAPYTHON3)
  - Add an entry for the Cmake compiler path in CMAKE_PREFIX_PATH (example: .../qt/6.6.0/gcc_64)
  - Add an entry `SOFA_EXTERNAL_DIRECTORIES` with the path of all the sources of the modules previously checked out (separated by ;) (can also be in "CMAKE_EXTERNAL_DIRECTORIES"???)
  - run "configure" a second time
  - activate the desired plugins in PLUGIN_XXX by setting the value to TRUE (mainly BEAMADPTER and SOFAPYTHON3)
  - run "configure" one last time
8. click on "Generate" (I get lots of "QmlIntegration" errors, but it doesn't block the rest...[FLAG])
9. continue installation with SofaGym requirements on conda environment
  - install colorama [FLAG]
10. checkout SofaGym, and install it ("python setup.py bdist_wheel" then "pip install -v -e .")
11. export the new path to the build and its python :
  `export SOFA_ROOT=/sofa/build_dir/`
  `export PYTHONPATH=/sofa/build_dir/lib/python3/site-packages:$PYTHONPATH`
12. go to the build folder and run "make" (it's going to take a while!)
(maybe reverse 11 and 12, I don't know if it matters?)
13. Done! we can go to the SofaGym folder, and run the example files.