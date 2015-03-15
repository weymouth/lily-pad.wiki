# Getting started with Lily Pad

![LilyPad](http://weymouth.github.io/img/lily.png)

### Introduction

This wiki is intended to help users get started with the code. If you are interested in the code and want to keep up to date, please "watch" or "fork" the prject, and join the [google group](https://groups.google.com/group/lily-pad). If you think there is an additional step missing from this wiki, please add it.

Further documentation includes
* Numerical methods
* Non-dimensionalization

### Getting Started

The code is written in Processing and uses Git for version control. Before working with Lily Pad you will need to get these two programs (both of these are cross platform, so get the flavor you need) :
 * Get a copy of [Processing](http://processing.org/). They have an excellent [wiki](http://wiki.processing.org/).
 * Get a copy of [Git](http://git-scm.com/). There are many nice git [introductions](http://git-scm.com/documentation).

Now you can download the Lily Pad program.  You can use the buttons to the right to [fork](https://guides.github.com/activities/forking/) the Lily Pad project, making a clone of it in your own github account, or just download the Lily Pad source as a zipfile. Alternatively, open a command terminal and type

`$ git clone https://github.com/weymouth/lily-pad LilyPad`

Note that this names the directory `LilyPad`. If you use one of the other methods, you may need to rename the directory - a Processing quirk. 

That's it! You're ready to run.


### Running

Open the code in Processing and click the _play_ button. The default set-up (a cylinder in a free stream) will run automatically. You can drag the cylinder around in the default set-up as well. 

The main Processing file is `LilyPad.pde` and this file controls what happens when you click play. Each of the files in the `LilyPad` folder has an example code section commented out at the top. By replacing the contents of the `LilyPad.pde` file with these example code sections you can run a wide variety of simulations and explore the types of geometries, flow conditions, and visualizations available.


### Contributing

However, soon enough you will probably want to do something which isn't coded up yet. 

Great! This is an active and growing project and we love seeing how people are using it. And as you contribute, don't worry too much about making a mistake or putting up ugly code. We can always fix/clean it. Even better, we can suggest how you can fix/clean it yourself. 

IF YOU HAVE PROBLEMS with LilyPad, go to the [google group](https://groups.google.com/group/lily-pad) and ask a question!

If you have never contributed to a github repository, look through this [introduction page](https://guides.github.com/activities/forking/).


### Best practises

The basic guideline is to add code which is general and friendly enough to be useful for other users. This means: 
  * Creating and pushing test case files (such as `AudreyTest.pde`) is especially useful since it gives everyone a chance to run and play with a new test case out-of-the-box!
  * Let users run your code through *high-level* interfaces, and only dig down into the guts of the methods if they choose.
  * Reuse as much existing code as possible. i.e. add a new capability by making a new class which *extends* a current class.
  * If you change low level routines, do so in a way which does not break compatibility. i.e. trigger your change with an *optional* argument.
  * Completely document and test all changes. 
  * Add a minimum working example at the top of any new files.

Good luck!