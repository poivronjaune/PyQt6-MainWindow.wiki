### Step 3 - First Menu Item   

In this step we will add a simple menu item to the Main Window's toolbar section.  
  
![QMainWindow](./images/MainWindowMenuToolbar.png)  
  
To add a menu item we first need to Create a Menu Bar, then add a Menu Item to it.  
This can be accomplished easily inside our MainWindow class's constructor (__init__)  

```python
class MainWindow(QMainWindow):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        self.setWindowTitle('Editor')
        self.setGeometry(100, 100, 500, 300)
        #self.showMaximized()       

        self.menuBar().addMenu("MenuOne")
```  
If we run this code, our MainWindow will display a nice Top Menu Bar with the label "Menu One".  
No action is associated to it and does not react when triggered with the mouse click.  
![MenuOne](./images/MenuOneNoAction.png)  
  
**Let's Trigger an Action**  
  
Our code ***self.menuBar().addMenu("MenuOne")*** simply adds a label to our MenuBar. This is useful when we want to create submenus, but if we want something to execute when we click the menu, we need to use an Action.  

In PyQt6, an action is defined using the QAction method (see our imports).  
1- Create an Action() object by setting it's name (an icon could also be displayed besides the menu text)  
2- Attach a function that will be triggered when clicked by the mouse  
```python
action1 = self.action_exit = QAction('&Exit')  
action1.triggered.connect(self.do_shut_down)  
```
We will now replace the **addMenu()** method by the **addAction()** method to insert our new Menu Item linked to a real action.
```python
class MainWindow(QMainWindow):
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)

        self.setWindowTitle('Editor')
        self.setGeometry(100, 100, 500, 300)
        #self.showMaximized()       

        action1 = self.action_exit = QAction('&Exit')  
        action1.triggered.connect(self.close)          
        top_menu = menuBar().addAction(action1)

```
As you can see, this code will get very messy if we create many menu items with their corresponding actions.  
In the next step we will propose a more organized code structure...  

[Prev](MainWindow) | [Next](MenuBetter)
