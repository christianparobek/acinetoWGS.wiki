Webpage [here](http://circos.ca/).
Useful installation guide [here](http://davetang.org/muse/2012/05/08/installing-circos/).

Downloaded most recent version of `circos` to Desktop. Perhaps could also use `sudo apt-get install circos`.

Change the shebang on `bin/circos` and `bin/gddiag` within the downloaded `circos` directory to reflect Ubuntu's default `perl` location, `/usr/bin/perl`.

Determine whether all dependencies are installed: `./circos -modules`. Any missing modules can be installed using `sudo cpan Module::Name`.

Next, put the `circos` directory somewhere and add the `bin/` folder to `PATH`.

For now, BLAST our contigs as 