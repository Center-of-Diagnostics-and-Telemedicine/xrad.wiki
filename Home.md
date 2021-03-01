# XRAD #

XRAD is a C++ software library for:
- digital signal processing;
- digital image processing;
- signal and image analysis and visualization.

XRAD consists of several packages:
- XRADBasic;
- XRADSystem;
- XRADConsoleUI;
- XRADGUI;
- XRADDicom;
- XRADDicomGUI.



# XRADBasic #

XRADBasic is a library that contains math facilities and data containers for signal and image
processing.

This library doesn't have external dependencies.



# XRADSystem #

XRADSystem is a library that contains facilities to interact with file system.

This library depends on XRADBasic.



# XRADConsoleUI #

XRADConsoleUI is a library with startup-helper for console applications to support Unicode uniformly
under different operating systems (Windows and Linux).

This library depends on XRADBasic and XRADSystem.



# XRADGUI #

XRADGUI is a GUI library specialized for signal and image visualization and analysis,
signal processing algorithm parameter adjustment etc.

It contains startup code for GUI application.

This library depends on XRADBasic, XRADSystem, Qt and Qwt.



# XRADDicom #

XRADDicom is a library that contains facilities to read and write data in DICOM format.

This library depends on XRADBasic, XRADSystem, DCMTK and OpenJPEG.



# XRADDicomGUI #

XRADDicomGUI is a library that contains GUI facilities for handling data in DICOM format.

This library depends on XRADBasic, XRADSystem, XRADGUI, XRADDicom and DCMTK.
