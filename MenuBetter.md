### Step 4 - Menus and Actions

SOME INTRO HERE from EmptyMenu Page

**A Better Way**

A menu is only as useful as the action it trigers.  
With this chained syntax [ ***self.menuBar().addMenu("MenuOne")*** ] we create a MenuBar object, then add a Menu Item to it and stick the menuBar to the ***self*** keyword (self is a pointer to our MainWindow class's instance.)

We have no simple way of adding an action function to this menu item. Let's refactor our code using a _create_top_menu() method inside our MainWindow class.
```python
class MainWindow(QMainWindow):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        self.setWindowTitle('Editor')
        self.setGeometry(100, 100, 500, 300)
        #self.showMaximized()       

        self._create_top_menu()

    def _create_top_menubar(self):
        top_menu = menuBar()
        
        tomenuBar().addMenu("MenuOne")

```





