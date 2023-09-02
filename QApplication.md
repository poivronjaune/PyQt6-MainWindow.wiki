### Step 0 - No window shows up 

Every PyQt6 that uses a QMainWindow Class requires a QApplication that will manage the diaplay, the interactions and the events your project through an event loop. All windows, widgets and other graphical user interfaces will be managed by this loop.

```python
app = QApplication()  
*Some winodw setup here*  
app.exec()  
```

As a best practice, the PyQt6 team suggests the following code the setup the event loop:  
```python
app = QApplication(sys.argv)  

*Some winodw setup here*  

try:
    sys.exit(app.exec())
except SystemExit:
    print('Closing PyQt6 Main Window...')  
```
This code initializes a PyQt6 application (app) with command-line arguments (sys.argv), sets up the application window, and enters the event loop to handle user interactions. If the application is exited by the user, it catches the SystemExit exception and prints a message indicating the PyQt6 main window is being closed.

This simple code will not display anything and will probably hang your command line terminal. We need to setup the window.  

[Prev](Home) | [Next](QMainWindow)