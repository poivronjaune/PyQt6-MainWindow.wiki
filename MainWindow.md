### Step 2 - Classes   

To organize our code for maintainability and ease of use, let's keep our main() function as simple as possible and move our main_window initialization to a class that inherits from PyQt6.QMainWindow.  
In this class we will use the __init__() constructor to setup some parameters for our window.
  
Our code will now look like this:
```python
app = QApplication(sys.argv)  

main_window = MainWindow()
main_window.show()

try:
    sys.exit(app.exec())
except SystemExit:
    print('Closing PyQt6 Main Window...')  
```  
```python
class MainWindow(QMainWindow):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        self.setWindowTitle('Editor')
        self.setGeometry(100, 100, 500, 300)
        #self.showMaximized()       
```  
In this class, the constructor __init__(self) will call the parent (QMainWinsow) class' constructor to create a base MainWindow as defined by the PyQt6 package.  
Then we add our specific configuration commands. 

(Ignore the *args, **kwargs parameters. they are used as best practice in python syntax, they serve a purpose but explantion for this is out of scope for our example)

In object oriented programming, the keyword *self* is actually a pointer to the instance of our MainWindow and is required to access the instance's attributes and methods (that we will create later)  
> - **self.setWindowTitle('Editor')** calls the method setWindowTitle through the self keyword and changes the title of the MainWindow. this method is inherited from the QMainWindow class when we called super().__init().  
> - **self.setGeometry(100, 100, 500, 300)** calls another inherited method of QMainWindow and defines the default position and size of our Main Window (TOP, LEFT, WIDTH, HEIGHT)   
> - **self.showMaximized()** will display the MainWindow in full screen mode (remove the comment in fromt of it). It will keep the window's border visible (so the user can access the window controls to exit, reduce, or get out of full screen)  

![EmptyWindow](./images/MainWindowNewTitle.png)  
  
[Prev](QMainWindow) | [Next](MenuEmpty)