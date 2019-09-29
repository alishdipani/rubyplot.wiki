# Contact Information  
  
Name: Alish Dipani  

E-mail: [alish.dipani@gmail.com](mailto:alish.dipani@gmail.com)

Github: [alishdipani](https://github.com/alishdipani)  

Twitter: [Alu57202](https://twitter.com/Alu57202)

Blog: [https://alishdipani.github.io/](https://alishdipani.github.io/)

# Brief Biography

I am a final year computer science student at Birla Institute of Technology and Science, Pilani, K.K. Birla Goa Campus, currently pursuing my undergraduate thesis at [Institute of Molecular Genetics of Montpellier, CNRS, France](http://www.igmm.cnrs.fr/) working on Applications of Artificial Intelligence in Genetics.

I have been contributing to [Rubyplot](https://github.com/SciRuby/rubyplot) as a part of [Google Summer of Code(GSoC) 2019](https://summerofcode.withgoogle.com/projects/#4845188168548352) under the [Ruby Science Foundation](http://sciruby.com/), during this period apart from minor improvements I have added ImageMagick backend to Rubyplot and intergrated it with IRuby notebook. My final report for GSoC 2019 can be found [here](https://alishdipani.github.io/gsoc2019/2019/08/22/Wrapping-up-GSoC-2019/)

# Project Title

Rubyplot: An advanced plotting library for Ruby

# Project Details
## Background
Rubyplot is a plotting library for ruby inspired from the library Matplotlib for Python. The aim of creating such a library is to create a platform-independent data visualization library to be used with Ruby for scientific computing and web development. For this library to be platform-independent, it should support multiple back-ends commonly used. The front-end should be back-end agnostic. Currently, Rubyplot has been designed in such a way that the front-end is back-end agnostic and currently it supports two back-ends: [GR](https://gr-framework.org/) and [ImageMagick](https://imagemagick.org/index.php)

## Overview
Rubyplot is a library with which a user can visualize data easily with just a few lines of code while having full control over every aspect of the plot.

Any plot in Rubyplot can be created in 4 easy steps: 

1. Importing Rubyplot and set up important properties for Rubyplot i.e. backend, inline show, etc.
2. Create a Figure(i.e. Canvas) on which the graphs will be plotted
3. Choose the types of graphs and set their properties like data, title, colour, etc.
4. Display the graph or save the Figure

An example of Rubyplot is : 
```ruby
require 'rubyplot'
Rubyplot.set_backend :magick

figure = Rubyplot::Figure.new(width: 30, height: 30)

axes00 = figure.add_subplot! 0,0
axes00.plot! do |p|
  d = (0..360).step(5).to_a
  p.data d, d.map { |a| Math.sin(a * Math::PI / 180) }
  p.fmt = 'ok-'
  p.marker_fill_color = :white
  p.marker_size = 0.5
  p.line_width = 2
  p.label = "sine"
end

axes00.title = "A plot function example"
axes00.square_axes = false

figure.write('example1.png')
```
The output of the code is: 
![Example1](https://raw.githubusercontent.com/alishdipani/alishdipani.github.io/master/_posts/Resources/Wrapping_up_GSoC_2019/example1.png)

Tutorial for Rubyplot can be found [here](https://nbviewer.jupyter.org/github/alishdipani/rubyplot/blob/master/tutorial/magick/Rubyplot_Tutorial%28Magick%29.ipynb)

## History

Rubyplot started as two GSoC 2018 projects by Pranav Garg(@pgtgrly) and Arafat Dad Khan(@Arafatk) and the mentors from The Ruby Science Foundation(SciRuby), Sameer Deshmukh(@v0dro), John Woods(@mohawkjohn) and Pjotr Prins(@pjotrp). Pranav Garg worked on the GRRuby which had the GR backend and Arafat Dad Khan worked on Ruby Matplotlib which had the ImageMagick backend. The ultimate goal of combining both and creating Rubyplot. After GSoC 2018, Sameer Deshmukh combined both projects and created Rubyplot and he has maintained it ever since. Around April 2019, I started working on Rubyplot as a part of GSoC 2019.

## Implementation Details

# Project deliverables

# Mentorship