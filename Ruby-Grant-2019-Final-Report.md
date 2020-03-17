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
- More resources
- Future Work
- Acknowledgements

## Overview


## Code

Main Repository : [https://github.com/SciRuby/rubyplot](https://github.com/SciRuby/rubyplot)  
My Repository : [https://github.com/alishdipani/rubyplot](https://github.com/alishdipani/rubyplot)  
Pull Request : [https://github.com/SciRuby/rubyplot/pull/56](https://github.com/SciRuby/rubyplot/pull/56)  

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
  - Pixels can be given as a Ruby Array or Numo array
  - Images also support inline plotting in IRuby notebooks
- Added Support for Numo array
  - Data can be provided as Numo arrays to Rubyplot
  - Pixels can be provided as a Numo Array to Rubyplot

### Image Examples

#### 1


## More resources

## Future Work

## Acknowledgements

