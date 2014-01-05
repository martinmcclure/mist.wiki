The bootstrap Mist code should run on any Pharo 3.0 platform, but the resulting compiled executables will run only on 64-bit Linux.

Start with Pharo 3.0 (still in beta as of this writing in early 2014):

   <http://www.pharo-project.org/pharo-download/beta-3-0>

Mist is loaded from GitHub using the Metacello scripting API, which is now included in Pharo. So loading Mist is now as simple as executing:

    Metacello new
      baseline: 'Mist';
      repository: 'github://martinmcclure/mist:master/packages';
      load: 'Tests'.

You now have Mist loaded.
If you now use the TestRunner to run the Mist tests, they should pass.

As of early 2014, the tests are in the package Mist-Tests. The tests are based on a series of primitive Mist methods that are on the class side of MistImageTests. Each program has a MistImageTests method that compiles the primitive into a small image and executes the image, and a disassembler test that makes sure the method disassembles correctly.