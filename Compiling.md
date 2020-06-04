# Supported Environments
EGAINT has been compiled and tested on the following platforms:

## Borland Turbo Pascal 5.0 and 5.5
To compile EGAINT, you need to install [Borland Turbo Pascal 5.5](https://edn.embarcadero.com/article/20803) in a DOS environment. [DOSBox](https://www.dosbox.com/) is  sufficient if you are running Microsoft Windows or a Unix/Linux variant.

After installing Turbo Pascal to the default directory (C:\TP), and adding it to your path variable, simply run `MAKE` to build EGAINT.

If you have not installed Turbo Pascal 5.5 to the default directory (C:\TP), build EGAINT by specifying the TURBO macro as the Turbo Pascal directory, i.e. `MAKE -DTURBO=C:\TP55`, where `C:\TP55` is your Turbo Pascal directory.

## Borland Turbo Pascal 6.0 and 7.0
To compile with Turbo Pascal 6.0 or 7.0, the TURBO macro must point to your BGI directory, for example: `MAKE -DTURBO=C:\TP\BGI`

# Unsupported Environments
EGAINT will not compile out of the box on the following platforms:

## Borland Turbo Pascal 4.0 and below
EGAINT is not compatible with Borland Turbo Pascal 1.0, 2.0, 3.0 due to the lack of support for:

 - Missing Turbo Make executable
 - No EGA/VGA or Hercules driver modules

EGAINT may compile after some source modification with Turbo Pascal 4.0, but this is untested.

## Microsoft Quick Pascal
EGAINT will not compile with Microsoft Quick Pascal without some modifications, at minimum:

 - Removal of `driver` module and associated functions
 - Split the main Pascal unit file (`EG9413.PAS`) into two files