A PyQt6 Main Window offers some out of the box functionality to add some basic components.  

![QMainWindow](./images/MainWindowLayout.png)  


A PyQt6 QMainwindow can hold:
- A Menu Bar  
- One or more Toolbars that can be dragged to each side of float with being anchored  
- A Central Widget that encapsulates your app interface  

The other components of the QMainWindow are not used in this simple boiler plate. 
*See the [PyQt6 Documentation QMainwindow](https://www.riverbankcomputing.com/static/Docs/PyQt6/api/qtwidgets/qmainwindow.html#QMainWindow) for more details*
  
Our app code will be divided in 3 parts:
- main() function to launch the app and display the Main Window  
- MainWindow Class to setup the components that will be created on startup  
- CentralWidget Class to host the main interface of the app  
  
Let's build it step by step...  
  
Prev | [Next](QApplication)