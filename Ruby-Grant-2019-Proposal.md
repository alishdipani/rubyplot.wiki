# Contact Information  
  
Name: Alish Dipani  

E-mail: [alish.dipani@gmail.com](mailto:alish.dipani@gmail.com)

Github: [alishdipani](https://github.com/alishdipani)  

Twitter: [Alu57202](https://twitter.com/Alu57202)

Blog: [https://alishdipani.github.io/](https://alishdipani.github.io/)

# Brief Biography

I am a final year computer science student at Birla Institute of Technology and Science, Pilani, K.K. Birla Goa Campus, currently pursuing my undergraduate thesis at [Institute of Molecular Genetics of Montpellier, CNRS, France](http://www.igmm.cnrs.fr/) working on Applications of Artificial Intelligence in Genetics.

I have been contributing to [Rubyplot](https://github.com/SciRuby/rubyplot) as a part of [Google Summer of Code(GSoC) 2019](https://summerofcode.withgoogle.com/projects/#4845188168548352) under the [Ruby Science Foundation](http://sciruby.com/), during this period apart from minor improvements I have added ImageMagick backend to Rubyplot and integrated it with IRuby notebook. My final report for GSoC 2019 can be found [here](https://alishdipani.github.io/gsoc2019/2019/08/22/Wrapping-up-GSoC-2019/)

# Project Title

Rubyplot: An advanced plotting library for Ruby

# Project Details
## Background
Rubyplot is a plotting library for ruby inspired from the library Matplotlib for Python. The aim of creating such a library is to create a platform-independent data visualization library to be used with Ruby for scientific computing and web development. For this library to be platform-independent, it should support multiple back-ends commonly used. The front-end should be back-end agnostic. Currently, Rubyplot has been designed in such a way that the front-end is back-end agnostic and currently, it supports two back-ends: [GR](https://gr-framework.org/) and [ImageMagick](https://imagemagick.org/index.php)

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

An overview of how the code works is that it first creates the canvas(figure) on which everything will be drawn, then the space for subplots is created in this figure and finally, the subplots are added. When a subplot is added, the type of the subplot (i.e. the plot in this particular subplot like bar plot, line plot, etc.), the properties of the subplot, the data for the plots in this subplot, the title for the X-axis, Y-axis and the subplot itself etc. are defined. After setting the properties of all the subplots, the write or show function is called to actually draw and save or show the figure. During this final step, everything is drawn including the Legendbox of the subplots.

Rubyplot has a back-end agnostic front-end and since the front-end of Rubyplot is set-up new back-ends can be easily added. It is also integrated with IRuby notebooks to allow easy debugging.

An explanation of the example code according to the steps mentioned is:
1. First, we import Rubyplot and set the back-end as ImageMagick:
```ruby
require 'rubyplot'
Rubyplot.set_backend :magick
```

2. Now the Figure(i.e. Canvas) is created on which everything will be drawn, the user can choose the size of the Figure and the unit of measurements too, here the Figure is 30cm x 30cm:
```ruby
figure = Rubyplot::Figure.new(width: 30, height: 30)
```

3. Now we define the properties of the subplots. By default, the Figure has only one subplot but the user can set any number of subplots. To set the properties of the subplots, first, we choose the subplot and then define the properties of the subplot. The user has the control over every aspect of the Figure.
```ruby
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
```

4. After setting all the properties, we finally call the write or the show function which saves or shows the Figure. All the actual drawing is done when the write or show function is called:
```ruby
figure.write('example1.png')
```

Thus, in just a few lines of code, the user can draw plots. A detailed explanation of the code can be found [here](https://alishdipani.github.io/gsoc2019/2019/06/10/The-Scatter-plot-example/)

## Codebase

[https://github.com/SciRuby/rubyplot](https://github.com/SciRuby/rubyplot)

# Project deliverables

The main aim is to develop Rubyplot so that it can be directly used by the users in any application. Since Rubyplot is inspired by Matplotlib, the goal is to add every functionality of Matplotlib to Rubyplot and even more functionality. Rubyplot should serve the users who would like to use it for data visualization by providing easy and gook-looking plots as well as for scientific computing and applications like Machine Learning by providing image loading, saving and processing. Rubyplot should also support other array types like Nmatrix and Numo.

## Major Deliverables
The Major deliverables are:
1. Improving the appearance of the plots.
2. Adding documentation.
3. Improving tests.
4. Adding new types of plots.
5. Integrate Rubyplot with XND.
6. Add support for Nmatrix and Numo.
7. Add Image saving and loading functionality.

## Timeline
A detailed timeline with deliverables is as follows:

### 24 October - 3 November
* Add more properties for ticks like minor tick size and improve tick front-end.
* Improve ticks for GR back-end.

### 4 November - 17 November
* Improving legends
* Improving the appearance of plots

### 18 November - 2 December
* Improving the appearance of plots
* Improving tests

### 3 December - 16 December
* Improving tests
* Improving documentation

### 17 December - 30 December
* Improving documentation
* Adding pie chart plot and dot plot

### 31 December - 14 January
* Adding voilin plot and radar chart
* Completing any remaining work and writing intermediate reports

### 15 January - 26 January
* Integrating Rubyplot with XND arrays

### 27 January - 9 February
* Integrating Rubyplot with Numo
* Integrating Rubyplot with Nmatrix

### 10 February - 23 February
* Adding Image loading to Rubyplot and conversion to arrays. 

### 24 February - 13 March
* Looking into interactive plots
* Looking into 3D plotting

## Future work
* Adding interactive plotting
* Adding 3D plotting

# Mentorship
I have asked my GSoC mentor [Sameer Deshmukh](https://github.com/v0dro) to advise me on the project. He is the co-author of Rubyplot and a part of Ruby Science Foundation, he is a two-time recipient of Ruby Grant. His details - [email]( sameer.deshmukh93@gmail.com), [website]( http://v0dro.in).