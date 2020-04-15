# Welcome to the Polynomial wiki!

## Description

* Small Practising project for finding roots of a fourth order polynomial.
* The Visual Studio solution Polynomial.sln is provided in the Repo and can be opened in MS Visual Studio (2019 works).
* The backend is a Dll project written in C++.
* The calculation doesn't use numerical algorithms, so this it is not recommended for high-performance or high-accuracy use.
* The backend rather uses the classical algebraic formulae for 2nd, 3rd and 4th order equations. 
* After splitting a lot of special cases Ferrari's method is used for the general case.
* There are two small graphical frontends one in C#/WPF, the other in Qt Widgets.

## The Visual Studio Solution

* **Polynomial.Dll** : The backend with all algebraic stuff and claculation methods.
* **Polynomial.Dll.Cli** : The wrapping CLI/C++ interface for use in C#/.Net.
* **Polynomial.Wpf** : The C#/.Net frontend. A small UI for input of the coefficients and small output window.
* **Polynomial.Qt** : The Qt Widgets frontend. Very similar to the WPF UI. Except, by first commit (15.04.2020) some things haven't been fixed yet and the code will be made more nice.

## Sources
* Polynomial.Wpf / MainWindow.xaml.cs / FillDictionary() method : Essentially the code is from the WalkVisualTree(...) method in T. C. Huber: _WPF - Das umfassende Handbuch_ (Rheinwerk, 2016), pp. 231 and 232.
* Polynomial.Wpf / NumericTextBox.cs : Essentially the code is from here: [https://entwickler.de/online/xaml-numeric-textbox-162980.html](https://entwickler.de/online/xaml-numeric-textbox-162980.html) The condition in e.Handled I have modified for my purposes.
* Polynomial.Dll / Polynomial.cpp / .h : The most usable form for implementing Ferrari's method I found here: [https://it.wikipedia.org/wiki/Equazione_di_quarto_grado](https://it.wikipedia.org/wiki/Equazione_di_quarto_grado) , this approach has been used for the implementation. The method of Cardano is common stuff, it can be found in many text books and Wikipedia.
