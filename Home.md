Welcome to the qmcpack_buddy wiki!


The base of the project is in the src/ directory. The db/ folder contains the database itself. The initial, fully functional, python scripts are "list_database.py", "put_in_database.py", "get_information.py", and "get_energy.py".

list_database.py: lists the database by run or element (taking additional arguments) and will also create histograms for this data.

put_in_database.py: takes the data you provide and inserts it into the database

get_energy.py: outputs tables of energies (and will take arguments to narrow results)

get_information.py: can list geometries available for a given element (and vice versa), lists multiplicity, can create an xyz file, and more. 

For help in using the files type: 
./filename.py --help


Additional Functionality is planned: It will be a database for retrieving and adding results generated via qmcpack (including the input files). Also generating qmcpack input using quantum package. 
