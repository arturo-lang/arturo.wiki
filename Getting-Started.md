There are different ways to get started with Arturo.

### Online

► [arturo-lang.io](http://arturo-lang.io/)

<img src="https://raw.githubusercontent.com/arturo-lang/arturo/master/demo.gif"/>

### Manually (* recommended)

> 💡  Arturo should be able to compiler on practically everything: Windows, Linux, Mac OS. In case you encounter any issue, or your OS is not supported, drop me a line!

#### Prerequisites

* [Nim compiler](https://nim-lang.org/)<br> 
  if you don't have it installed, all it'll take is 2 simple commands:

      curl https://nim-lang.org/choosenim/init.sh -sSf | sh
      choosenim install devel

#### Build & Install Arturo
	
    ./build.sh install

The compiler will be built and installed automatically in your `/usr/local/bin`. (So, make sure the folder is in your `$PATH` variable!)

That's it!

### Docker

Just use the existing docker image:

	docker run -it fingidor/arturo-repl
