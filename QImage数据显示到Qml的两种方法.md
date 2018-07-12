# 1.这里使用了两种方法将QImage数据显示在Qml上:
## (1)以导入控件的方式qmlRegisterType<PaintedItem>("CustomModel", 1, 0, "PaintedItem");
## (2)以导入ImageProvider的方式addImageProvider．
main.cpp
```
#include "VideoOutput.h"
#include <QApplication>
#include <QQmlApplicationEngine>
#include <QtQml>
#include <QQuickWidget>

int main(int argc, char *argv[])
{
    QCoreApplication::setAttribute(Qt::AA_EnableHighDpiScaling);

    QApplication app(argc, argv);
    qmlRegisterType<PaintedItem>("CustomModel", 1, 0, "PaintedItem");

    QQuickWidget *m_view = new QQuickWidget();
    m_view->engine()->addImageProvider("colors", new ColorImageProvider());
    m_view->setSource(QUrl("qrc:/main.qml"));
    m_view->show();
    return app.exec();
}
```
# 2.在Qml上使用这两种用法:
## (1)导入控件的方式PaintedItem { };
## (2)addImageProvider导入方式Image { source: "image://colors/red" }
```
main.qml
import QtQuick 2.0
import CustomModel 1.0

Rectangle {
    visible: true
    width: 640
    height: 480
    color: "lightblue"

    Column {
        Image { source: "image://colors/red" }

        Image { source: "image://colors/yellow" }

        PaintedItem { }
    }
}
```
# 3. 具体写法
## (1) 导入控件的方式,继承QQuickPaintedItem类再重写void paint(QPainter *painter)即可;
```
class PaintedItem : public QQuickPaintedItem
{
    Q_OBJECT
public:
    PaintedItem(QQuickItem *parent = 0) :
        QQuickPaintedItem(parent)
    {
        setWidth(800);
        setHeight(800);
        setRenderTarget(QQuickPaintedItem::FramebufferObject);

        this->setVisible(true);
    }

    void paint(QPainter *painter)
    {
        painter->setRenderHint(QPainter::Antialiasing);
        painter->drawImage(0, 0, QImage(":/Screen/main_cpp.png"));
    }
};
```
## (2) 使用AddImageProvider方式是继承QQuickImageProvider类，重写requestPixmap或requestImage方法即可．
注: 系统使用那一方法取决于QQuickImageProvider::Pixmap或QQuickImageProvider::Image的使用．
```
class ColorImageProvider : public QQuickImageProvider
{
public:
    ColorImageProvider()
        : QQuickImageProvider(QQuickImageProvider::Pixmap)
    {
    }

    QPixmap requestPixmap(const QString &id, QSize *size, const QSize &requestedSize) override
    {
        int width = 100;
        int height = 50;

        if (size)
            *size = QSize(width, height);
        QPixmap pixmap(requestedSize.width() > 0 ? requestedSize.width() : width,
                       requestedSize.height() > 0 ? requestedSize.height() : height);
        pixmap.fill(QColor(id).rgba());

        return pixmap;
    }
};
```
# 4. 运行效果
![运行效果](https://github.com/QtDemo/ImageProvider/blob/master/Screen/main_cpp.png?raw=true)
