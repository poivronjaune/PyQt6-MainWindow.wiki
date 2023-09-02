### Step 4 - Menus and Actions

As mentionned previously, we will try to organize our code in 4 main groups inside our MAinWindow class.  
- Initialization (this will call all our setup methods)
- Action creation and linkage to our callback functions
- Menu creation and linking to our defined actions
- Toolbar creation and links to our defined actions (In the Next Step of our Wiki explanation)

**MainWindow Methods**

As we have seen previously, Actions need to be created and linked to callback methods.  
In python a class method that starts with an "_" (underscore) means it is private method.  
We will define our Actions in a method called _define_actions()

```python
class MainWindow(QMainWindow):
    def _define_actions(self):
        self.action1 = QAction('Menu One')
        self.action1.triggered.connect(self.close)
```
This code will create new attributes (variables) in our MainWindow class instance. By using the **self** keyword our action objects (action1) will be accessible by any method defined inside the class MainWindow.  
  
Now we add the _create_top_menu() method
```python
class MainWindow(QMainWindow):
    def _create_top_menu(self):
        top_menu = self.menuBar()   
        top_menu.addAction(self.action1)

```

Now instead of quitting the application when we press on our menu item, let's create a callback function that will print something out in the console. 
```python
class MainWindow(QMainWindow):
    def do_action1(self):
        print('Menu One pressed...')

```
This callback will replace the ***self.close*** method currently linked in ***action1.triggerd.connect(self.close)***  

Now let's put it all together in our __init__() method
```python
class MainWindow(QMainWindow):
   def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        self.setWindowTitle('Editor')
        self.setGeometry(100, 100, 300, 200)
        #self.showMaximized()

        self._define_actions()
        self._create_top_menu()

    def _define_actions(self):
        self.action1 = QAction('Menu One')
        self.action1.triggered.connect(self.do_action1)

    def _create_top_menu(self):
        top_menu = self.menuBar()   
        top_menu.addAction(self.action1)
    
    def do_action1(self):
        print('Menu One pressed...')

```  


See the full code in script step4.py  
  
Our code is now well organized and will be easier to maintain, add toolbars with teh same actions as our menus and implement new features.  

[Prev](MenuEmpty) | [Next]()
