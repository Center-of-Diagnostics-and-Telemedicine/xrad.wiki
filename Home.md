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

For library sources documentation, the primary language is Russian, the secondary language is
English.



# XRADBasic #

XRADBasic is a library that contains math facilities and data containers for signal and image
processing.

This library depends on VLD (Windows only).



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

This library is not aimed at providing flexible and reach GUI means for constructing sophisticated
UI. On the contrast, it provides minimal but convenient and sufficiently reach enough interface for
vizualization and analysis of digital signals and images and for setting up and adjusting data
processing algorithm parameters.
It is designed as an intermediate layer between data processing application and a GUI library used
(currently, Qt), it isolates the application from percularities of the GUI library.
The library design allows changing if necessary base GUI library without changing interface
provided for applications.

This library depends on XRADBasic, XRADSystem, Qt and Qwt.



# XRADDicom #

XRADDicom is a library that contains facilities to read and write data in DICOM format.

This library depends on XRADBasic, XRADSystem, DCMTK and OpenJPEG.



# XRADDicomGUI #

XRADDicomGUI is a library that contains GUI facilities for handling data in DICOM format.

This library depends on XRADBasic, XRADSystem, XRADGUI, XRADDicom and DCMTK.



# Build Instructions #

- Build instructions for Linux: [[Build - Linux]]
- Build instructions for Windows: TODO
