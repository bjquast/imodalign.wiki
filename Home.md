# Welcome to the imodalign wiki!

## Image registration with imodalign
This software is only a small User Interface for the image alignment programs of the great [IMOD](http://bio3d.colorado.edu/imod/) package. Thanks to David Mastronade, Rick Gaudette, Sue Held, Jim Kremer, Quanren Xiong, and John Heumann as well as the funding institutions for making IMOD available [IMOD copyright notice](http://bio3d.colorado.edu/imod/COPYRIGHT.txt))
##Installation
Windows:
* Download and install [IMOD](http://bio3d.colorado.edu/imod/download.html). Install it with python and psutil as described on the IMOD-Download page.
* After Python / IMOD installation download and [install imagemagick](http://www.imagemagick.org/script/binary-releases.php), [strawberry perl](http://strawberryperl.com/|strawberry perl).
* Install the perl modules: **Image::ExifTool** and **Tk** by using the **CPAN Client** that comes with Strawberry perl. Enter ''install ExifTool'', into the CPAN Client command line, wait until installation is finished, enter ''install Tk'', wait and enjoy the widget test during Tk installation. 
* Reboot computer.
* Download imodalign script from [[http://www.evolution.uni-bonn.de/mitarbeiter/bquast/software]].
* Put script in the same folder as data or at least on the same disk drive. Run imodalign script.
Linux:
* Install Perl with modules Image::Exif-tool, Tk with package manager (or from source).
* Install ImageMagick.
* Download and install [IMOD](http://bio3d.colorado.edu/imod/download.html).
* Download imodalign script from [[http://www.evolution.uni-bonn.de/mitarbeiter/bquast/software]].
* Make imodalign script executable and run from command line.
