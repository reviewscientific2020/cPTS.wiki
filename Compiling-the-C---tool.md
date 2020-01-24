Welcome to the cPTS wiki!

## Compiling on MacOS
The c++ source code can be compiled using this command after installing all dependencies.
***

`g++ -std=c++11 -o cPTS anyoption.cpp main.cpp -I /usr/local/include/date` 
***

You may need to include mio if it does not compile.
`g++ -std=c++11 -o cPTS anyoption.cpp main.cpp -I /usr/local/include/date -I /usr/local/include/mio`  

## Dependencies on MacOS
You need to install XCode and the command line tools. Use the command:
`xcode-select --install`

## Common Dependencies
You will need to install cmake. If you having trouble installing it, please read the help [here](https://riptutorial.com/cmake/example/4459/cmake-installation). 

The anyoption source codes can be added to the main source directory. They can be found at [https://github.com/hackorama/AnyOption](AnyOption).

Use cmake to install the [Date](https://github.com/HowardHinnant/date) library, and the memory map library [mio](https://github.com/mandreyel/mio).