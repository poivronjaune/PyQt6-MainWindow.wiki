### Step 1 - Display an empty window 

We need to create at least one window to be displayed in the event loop. The main window will be an instance of the class QMainWindow.  
```python
app = QApplication(sys.argv)  

main_window = QApplication()
main_window.show()

try:
    sys.exit(app.exec())
except SystemExit:
    print('Closing PyQt6 Main Window...')  
```
This is the MINIMAL python code needed to display an empty window.  
![EmptyWindow](./images/MainWindowEmpty.png)

[Prev](QApplication) | [Next](MainWindow)