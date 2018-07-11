# QMessageBox
- 1 。 连环确认

```
msg=QMessageBox.warning(self, '请确认', '已满10条，是否重新开始？',
                    QMessageBox.Yes|QMessageBox.No, QMessageBox.No)
if msg==QMessageBox.Yes:
    #ToDo

elif msg==QMessageBox.No:
    msg=QMessageBox.warning(self, '生成脚本', '开始生成脚本。',
                    QMessageBox.Yes|QMessageBox.No, QMessageBox.Yes)
                    
    if msg==QMessageBox.Yes:
        #ToDo
    elif msg==QMessageBox.No:
        #ToDo
```        
- 2 。 弹窗报错装饰器

```
import traceback
from PyQt5 import  QtGui, QtWidgets
from PyQt5.QtCore import *
from PyQt5.QtGui import *
from PyQt5.QtWidgets import *

def showERROR():
    def _doWhat(fun)
        try:
            func()
        except:
            errmsg = traceback.format_exc()      
            QMessageBox.warning(QWidget(), '请确认', errmsg,
                        QMessageBox.Ok)
    return _doWhat()
```

# QAbstractItemView
```
        self.setEditTriggers(QAbstractItemView.NoEditTriggers);  #只读
```

## QTableWidget
- 1 。充满行/列宽

header 1 | header 2 | header 3 | header 4
---|---|---|---
QHeaderView::Interactive |0 | 可拉伸，默认 | 用户可设置，也可被程序设置成默认大小
QHeaderView::Fixed | 2 | 不可拉，等宽 | 用户不可更改列宽
QHeaderView::Stretch | 1 | 不可拉 |根据空间，自动改变列宽，用户与程序不能改变列宽
QHeaderView::ResizeToContents| 3| 不可拉，根据内容调整 | 根据内容改变列宽，用户与程序不能改变列宽

```
self.horizontalHeader().setSectionResizeMode(3)#列宽设置

self.horizontalHeader().setStretchLastSection(True); #充满列宽    

self.verticalHeader().setSectionResizeMode(1)#行高设置          

self.verticalHeader().setStretchLastSection(True); #充满行高   
```
- 2 。行选择模式
![效果图](https://upload-images.jianshu.io/upload_images/10769157-f62b8373d5053b76.gif?imageMogr2/auto-orient/strip)

```
self.tableWidget.setSelectionBehavior(QTableWidget.SelectRows)#行选择模式
self.tableWidget.setSelectionMode(QAbstractItemView.SingleSelection);#无法拖拽选择
```


# Spacer
```
self.spacer.changeSize(100, 20, QtWidgets.QSizePolicy.Preferred, QtWidgets.QSizePolicy.Minimum)#改变弹簧长度
self.Layout.invalidate()# 重新布局

```

# Style
```
app = QtWidgets.QApplication(sys.argv)
```
- 1。qt自带
```
app.setStyle(QStyleFactory.create("Fusion"))
```
- 2。三方库
```
import qdarkstyle
app.setStyleSheet(qdarkstyle.load_stylesheet_pyqt5()) 
```
- 3。自定义qss
```
ui = MainWindow()
styleFile = './style.css'
qssStyle = CommonHelper.readQss( styleFile )  
ui.setStyleSheet( qssStyle )     
ui.show()   
```

# QStatusBar
```
self.statusBar.showMessage(" 菜单选项被点击了", msec=5000)
self.statusBar.addWidget(*QWidget)#加到左下角
self.statusBar.addPermanentWidget(*QWidget)#加到左下角
```