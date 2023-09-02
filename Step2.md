**MainWindow - Our first class**  
---------------------------------------------  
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
In this class, the constructor __init__() will call the parent (QMainWinsow) class' constructor to create a base MainWindow as defined by the PyQt6 team. Then we add our specific configuration commands.  
The keyword *self* is a pointer to the instance of our MainWindow and is required to access the instance's attributes and methods (that we will create later)  
> - self.setWindowTitle('Editor') changes the title of the MainWindow  
> - self.setGeometry(100, 100, 500, 300) defines the default position and size of our Main Window (TOP, LEFT, WIDTH, HEIGHT)  
> - self.showMaximized() will dispaly the MainWindow full screen but keep the border (to access the window controls to exit, reduce, or get out of full screen)  

![EmptyWindow](./images/README/MainWindowNewTitle.png)