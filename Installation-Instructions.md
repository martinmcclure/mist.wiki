The bootstrap Mist code should run on any Pharo 2.0 platform, but the resulting compiled executables will run only on 64-bit Linux.

Start with Pharo 2.0:

   <http://www.pharo-project.org/pharo-download/release-2-0>

Mist is loaded from GitHub using the Metacello scripting API, currently in preview. To load the preview Metacello, use the instructions at <https://github.com/dalehenrich/metacello-work>, which as of 2013-11-05 are...

First doIt:

    "Get the Metacello configuration (for Pharo users)"
    Gofer new
      gemsource: 'metacello';
      package: 'ConfigurationOfMetacello';
      load.
        
Second doIt. As this loads you will be presented with several warnings that you are loading a new version of a package with unsaved changes. In each case, press "Load" to continue:

    "Bootstrap Metacello Preview, using mcz files (#'previewBootstrap' symbolic version"
    ((Smalltalk at: #ConfigurationOfMetacello) project 
      version: #'previewBootstrap') load.

Third doIt:    

    "Load the Preview version of Metacello from GitHub"
    (Smalltalk at: #Metacello) new
      configuration: 'MetacelloPreview';
      version: #stable;
      repository: 'github://dalehenrich/metacello-work:configuration';
      load.

Now you can load the latest Mist:

    Metacello new
      baseline: 'Mist';
      repository: 'github://martinmcclure/mist:master/packages';
      load: 'Tests'.

You now have Mist loaded.
If you now use the TestRunner to run the Mist tests, they should pass.

As of late 2013, the tests are in the package Mist-Tests. The tests are based on a series of standalone Fog programs that are on the class side of MistImageTests. Each program has a MistImageTests method that compiles the program into a small image and executes the image, and a disassembler test that makes sure the program disassembles correctly.