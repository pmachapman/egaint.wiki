To compile EGAINT, you need to install [Borland Turbo Pascal 5.5](https://edn.embarcadero.com/article/20803) in a DOS environment. [DOSBox](https://www.dosbox.com/) is  sufficient if you are running Microsoft Windows or a Unix/Linux variant.

After installing Turbo Pascal to the default directory (C:\TP), and adding it to your path file, simply run `MAKE` to build EGAINT.

If you have not installed Turbo Pascal 5.5 to the default directory (C:\TP), build EGAINT by specifying the TURBO macro as the Turbo Pascal directory, i.e. `MAKE -DTURBO=C:\TP55`, where `C:\TP55` is your Turbo Pascal directory.

