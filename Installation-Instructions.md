The bootstrap Mist code should run on any Pharo 1.4 (Summer) platform, but the resulting compiled executables will run only on 64-bit Linux.

Get the Mist code:

    cd <someDirectory>
    git clone git://github.com/martinmcclure/mist.git

Start with Pharo 1.4 (Summer):

   <http://gforge.inria.fr/frs/download.php/31258/Pharo-1.4-14557-OneClick.zip>


Install FileTree using the instructions at 
   <https://github.com/dalehenrich/filetree>.
As of 2012-10-02, this has been simplified to:

    Gofer new
      url: 'http://ss3.gemstone.com/ss/FileTree';
      package: 'ConfigurationOfFileTree';
      load.
    ((Smalltalk at: #ConfigurationOfFileTree) project version: #'stable') load.


In a Monticello Browser, add a repository of type filetree://, with path

     <someDirectory>/mist/packages.

Open the repository. Select Mist>Mist.package, load. You now have Mist loaded.


If you want to run the SUnit tests, you'll also need to load OSProcess. In a workspace, execute:

    Gofer new
      squeaksource: 'MetacelloRepository';
      package: 'ConfigurationOfOSProcess';
      load.
    (Smalltalk at: #ConfigurationOfOSProcess) project bleedingEdge load.

If you now use the TestRunner to run the Mist tests, they should pass.

As of 2012-10-02, the tests consist of a series of standalone Fog programs that are on the class side of FogTests. Each program has a FogTest method that compiles and executes the program, and a disassembler test that makes sure the program disassembles correctly.