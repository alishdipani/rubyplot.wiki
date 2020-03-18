# Ruby Association Grant 2019 Final Report
Author: Alish Dipani  
Email: [alishdipani@gmail.com](mailto:alishdipani@gmail.com)  
Github: [alishdipani](https://github.com/alishdipani)  

## Contents
- Overview
- Code
- Installation
- Usage
- Results
- Conclusion
- More resources
- Future Work
- Acknowledgements

## Overview

Rubyplot is a plotting library for Ruby inspired from the library Matplotlib for Python. The aim of creating such a library is to create a platform-independent data visualization library to be used with Ruby for scientific computing and web development. For this library to have ruby-like behaviour the front-end is back-end agnostic while having multiple back-ends. The advantage of such an architecture is that it enforces ruby-like behaviour rather than backend-like behaviour while being compatible with multiple platforms.  
  
Currently, Rubyplot supports two back-ends: [GR](https://gr-framework.org/) and [ImageMagick](https://imagemagick.org/index.php)

The main objectives for Rubyplot are:
1. Provide a large variety of good looking plots which can be used for real-world applications.
2. Be compatible with multiple backends.
3. Provide Image loading, saving and Manipulation functionality for Machine Learning applications.
4. Support different types of arrays for Data visualization and Machine Learning applications.

## Code

Main Repository : [https://github.com/SciRuby/rubyplot](https://github.com/SciRuby/rubyplot)  
My Repository : [https://github.com/alishdipani/rubyplot](https://github.com/alishdipani/rubyplot)    

## Installation

Rubyplot is still in development and hence the installation has to be done through source.

- Install [rmagick](https://github.com/rmagick/rmagick) and GR from [here](https://gr-framework.org/c.html)
- Create a symbolic link for GR:  
```console
sudo ln -s <GR path> /usr/local/gr
```
GR is usually installed in '/usr/gr/'.
- Clone and install rubyplot:
```console
git clone https://github.com/SciRuby/rubyplot
cd rubyplot
rake compile
gem build rubyplot.gemspec
gem install ./rubyplot-0.1.pre.a1.gem
```
- Set environment variables before using:  
```console
export GRDIR="/usr/local/gr"
export GKS_FONTPATH="/usr/local/gr"
# Set Backend, for gr use "GR" and for magick use "MAGICK"
export RUBYPLOT_BACKEND="MAGICK"
```
These can also be added to `.bashrc` to avoid declaring them each time.
## Usage

### Plotting

### Image

## Results

This work has been done to improve Magick backend and general architecture.

### Minor Improvements

- Improvements in Appearance (Fixed Bugs)
- Added opacity to area plot
- Added width and color options to error bar plot
- Added median width to box plot
- Improvements in ticks
- Improvements in legends

### Major Improvements & New Features

- Added Documentation
- Improved tests
  - Every property of every plot is tested
  - Added image viewing option to tests
- Added Image class:
  - Rubyplot can now load, show and write images
  - Images can be converted into other formats
  - Pixels can be extracted from images
  - Images can be created by providing values for each map (R = red, G = green, B = blue, A = alpha, C = cyan, Y = yellow, M = magenta, K = black, or I = intensity (for grayscale))  
  - Added a tutorial for Image class
  - Pixels can be given as a Ruby Array or Numo array
  - Images also support inline plotting in IRuby notebooks
- Added Support for Numo array
  - Data can be provided as Numo arrays to Rubyplot
  - Pixels can be provided as a Numo Array to Rubyplot

### Image Examples

#### 1. Copying a part of an image

#### 2. Changing channels of an image

#### 3. Manipulating an image

## Conclusion

Major deliverables have been completed and Rubyplot can now be used for various applications. XND array support, adding more plots and some minor improvements have been postponed for later. This is a very brief report but any clarifications or any suggestions for improvement are always very welcome.

## More resources

### GsoC 2018
- GSoC 2018 project GRRuby by Pranav Garg can be found [here](https://github.com/pgtgrly/GRruby-extension)
- GSoC 2018 project Ruby Matplotlib by Arafat Dad Khan can be found [here](https://github.com/Arafatk/magick-rubyplot)
- A talk on Rubyplot by Pranav Garg in RubyConf 2018 can be found [here](https://youtu.be/7QBkckZ1aNQ)
  
### GSoC 2019
- Daily updates can be found [here](https://discourse.ruby-data.org/t/gsoc-2019-project-rubyplot-discussion/57)
- Proposal can be found [here](https://github.com/alishdipani/rubyplot/wiki/GSoC-2019-Proposal)
- Tutorial notebook can be found [here](https://github.com/alishdipani/rubyplot/blob/master/tutorial/magick/Rubyplot_Tutorial(Magick).ipynb) and can be viewed online(rendered) [here](https://nbviewer.jupyter.org/github/alishdipani/rubyplot/blob/master/tutorial/magick/Rubyplot_Tutorial%28Magick%29.ipynb)
- Rubyplot Github Repository can be found [here](https://github.com/SciRuby/rubyplot)
- All my work can be found in these PRs: [PR#45](https://github.com/SciRuby/rubyplot/pull/45) and [PR#52](https://github.com/SciRuby/rubyplot/pull/52)
- Other blogs can be found here:
  1. [GSoC 2019 project introduction](https://alishdipani.github.io/gsoc2019/2019/06/08/GSoC-2019-project-introduction/)
  2. [Rubyplot installation guide](https://alishdipani.github.io/gsoc2019/2019/06/09/Rubyplot-installation-guide/)
  3. [The Scatter plot example](https://alishdipani.github.io/gsoc2019/2019/06/10/The-Scatter-plot-example/)
  4. [Simple Plots in Rubyplot](https://alishdipani.github.io/gsoc2019/2019/06/28/Simple-Plots-in-Rubyplot/)
  5. [Multi plots in Rubyplot](https://alishdipani.github.io/gsoc2019/2019/07/13/Multi-plots-in-Rubyplot/)
  6. [The show and the plot functions](https://alishdipani.github.io/gsoc2019/2019/07/26/The-show-and-the-plot-functions/)
  7. [IRuby integration and ticks](https://alishdipani.github.io/gsoc2019/2019/08/22/IRuby-integration-and-ticks/)

### Ruby Grant 2019
- Proposal : [Link](https://github.com/alishdipani/rubyplot/wiki/Ruby-Grant-2019-Proposal)
- Pull Request : [PR#56](https://github.com/SciRuby/rubyplot/pull/56)

## Future Work

- Adding Image functionality for GR backend
- Adding Image processing functionality
- Adding support for interactive plotting
- Adding support for 3D plots

## Acknowledgements

I would like to thank my mentor Kenta Murata for his mentorship during the project.  
I am very thankful to the Ruby Association for funding the development of this project.  
I would also like to thank Sameer Deshmukh and the SciRuby community for their support and guidance.

