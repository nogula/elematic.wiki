<h1 align='center'> elematic </h1>

Welcome to elematic's wiki, serving as the documentation for the package. elematic is a materials information management package in Python using the MatML schema from NIST.

# Overview
1. `elematic.api.MatML_api`: forms the basic classes and data structure for interacting with MatML data.
1. `elematic.api.io`: provides means to import and export MatML data from XML and other files.
1. `elematic.api.utilities`: provides helper functions to streamline the interaction of materials information.
1. `elematic.gui`: (not yet implemented) provides a means of visually inspecting and editing MatML data.

# Credits & Acknowledgements
- This project utilizes the MatML schema as the data structure architecture, originally developed by NIST.
- The initial API was created by conversion of the MatML 3.1 schema to a Python data structure via [generateDS](http://www.davekuhlman.org/generateDS.htm) by Dave Kuhlman.

# See Also
- [MatEditor](https://docs.welsim.com/mateditor/mateditor_overview/): a free material editor software program for engineers.
- [BT-MatML-Editor](https://github.com/P-McG/BT-MatML-Editor): a text editor for the MatML 3.1 XML Schema.
- [matml](https://www.mathworks.com/matlabcentral/fileexchange/19686-matml): converts between MATLAB and MatML data.

# License
Copyright is released under the [MIT](https://choosealicense.com/licenses/mit/) license.