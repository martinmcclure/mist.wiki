The bootstrap Mist code should run on any Pharo 1.4 (Summer) platform, but the resulting compiled executables will run only on 64-bit Linux.

Start with Pharo 1.4 (Summer):

   <http://gforge.inria.fr/frs/download.php/31258/Pharo-1.4-14557-OneClick.zip>

Mist is loaded from GitHub using the Metacello scripting API, currently in preview. To load the preview Metacello, use the instructions at <https://github.com/dalehenrich/metacello-work>, which as of 2013-06-13 are:

    "Get the Metacello configuration (for Pharo users)"
    Gofer new
      gemsource: 'metacello';
      package: 'ConfigurationOfMetacello';
      load.
    
    "Get the Metacello configuration (for Squeak users)"
    Installer gemsource
        project: 'metacello';
        addPackage: 'ConfigurationOfMetacello';
        install.
    
    "Bootstrap Metacello Preview, using mcz files (#'previewBootstrap' symbolic version"
    ((Smalltalk at: #ConfigurationOfMetacello) project 
      version: #'previewBootstrap') load.
    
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

As of mid-2013, the tests consist of a series of standalone Fog programs that are on the class side of FogTests. Each program has a FogTest method that compiles and executes the program, and a disassembler test that makes sure the program disassembles correctly.