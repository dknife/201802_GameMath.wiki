### MatrixShow.py
``` python
import wx # requires wxPython package
from wx import glcanvas
from OpenGL.GL import *
from OpenGL.GLU import *
import numpy as np
import math

class MatrixShow:
    def __init__(self):
        self.time = 0
        self.R =np.array([
            [1,0,0],
            [0,1,0],
            [0,0,1]
        ])
        self.I = np.identity(3)

    def OnIdle(self):
        self.time = self.time + 0.1
        theta = self.time

        c = math.cos(math.radians(theta))
        s = math.sin(math.radians(theta))
        self.R = np.array(
            [
                [c, -s, 0],
                [s, c, 0],
                [0, 0, 1]
            ])


    def OnDraw(self):
        p1 = np.array([1, 0, 0.5])
        p2 = np.array([1, 1, 0.5])
        p3 = np.array([0.5, 0.5, 0.2])
        p4 = np.array([0.5, 0.25, 0.2])
        p5 = np.array([0.75, 0.5, 0.75])
        p6 = np.array([0.75, 0.75, 0.5])

        self.drawPoint(p1)
        self.drawPoint(p2)
        self.drawPoint(p3)
        self.drawPoint(p4)
        self.drawPoint(p5)
        self.drawPoint(p6)



        P1 = self.R.dot(p1)
        P2 = self.R.dot(p2)
        P3 = self.R.dot(p3)
        P4 = self.R.dot(p4)
        P5 = self.R.dot(p5)
        P6 = self.R.dot(p6)

        self.drawPoint(P1, [1,0,0])
        self.drawPoint(P2, [1,0,0])
        self.drawPoint(P3, [1,0,0])
        self.drawPoint(P4, [1,0,0])
        self.drawPoint(P5, [1,0,0])
        self.drawPoint(P6, [1,0,0])

        self.drawMatrix(self.R)

        print(np.linalg.det(self.R))

        return

    def drawPoint(self, p, color=[0,0,0]):
        glPointSize(10)
        glColor3fv(color)
        glBegin(GL_POINTS)
        if len(p) == 2 :
            glVertex2fv(p)
        else :
            glVertex3fv(p)
        glEnd()

    def drawLine(self, p0, p1, color=[0,0,0]):
        glLineWidth(2)
        glColor3fv(color)
        glBegin(GL_LINES)
        if len(p0) == 2 :
            glVertex2fv(p0)
        else :
            glVertex3fv(p0)
        if len(p0) == 2 :
            glVertex2fv(p1)
        else :
            glVertex3fv(p1)
        glEnd()


    def drawVector(self, v, color=[0,0,0]):
        glLineWidth(2)
        glColor3fv(color)
        glBegin(GL_LINES)
        glVertex3f(0,0,0);
        if len(v) == 2 :
            glVertex2fv(v)
        else :
            glVertex3fv(v)
        glEnd()

    def drawMatrix(self, M, color=[0.5,0.5,0.5]):
        if len(M[0]) == 2 :
            u = np.array([M[0, 0], M[1, 0]])
            v = np.array([M[0, 1], M[1, 1]])
            self.drawLine([0, 0], u, [0.5, 0, 0])
            self.drawLine([0, 0], v, [0,0.5, 0])
            self.drawLine(u, u + v, color)
            self.drawLine(v, u + v, color)
        else :
            u = np.array([M[0, 0], M[1, 0], M[2,0]])
            v = np.array([M[0, 1], M[1, 1], M[2,1]])
            w = np.array([M[0, 2], M[1, 2], M[2,2]])
            self.drawLine([0, 0, 0], u, [0.5, 0,0])
            self.drawLine([0, 0, 0], v, [0,0.5,0])
            self.drawLine([0, 0, 0], w, [0,0,0.5])
            self.drawLine(u, u+v, color)
            self.drawLine(v, u+v, color)
            self.drawLine(w, u+w, color)
            self.drawLine(w, v+w, color)
            self.drawLine(u+w, u + v+w, color)
            self.drawLine(v+w, u + v+w, color)
            self.drawLine(u, u + w, color)
            self.drawLine(v, v + w, color)
            self.drawLine(u+v, u + v+w, color)
```

### main.py
``` python
import wx # requires wxPython package
from wx import glcanvas
from OpenGL.GL import *
from OpenGL.GLU import *

import numpy as np
import math

import MatrixShow
matrixShow = MatrixShow.MatrixShow()

class MyFrame(wx.Frame) :
    def __init__(self):
        self.size = (1280, 720)
        wx.Frame.__init__(self, None, title = "Young-Min Kang's Lecuture Labs for Matrix", size = self.size,
                          style = wx.DEFAULT_FRAME_STYLE ^ wx.RESIZE_BORDER)
        self.panel = MyPanel(self)

class MyPanel(wx.Panel) :
    def __init__(self, parent):
        wx.Panel.__init__(self, parent)
        self.canvas = OpenGLCanvas(self)

        self.view2DButton = wx.Button(self, wx.ID_ANY, "View 2D",
                                      pos=(1030, 20), size=(100,40), style = 0)
        self.Bind(wx.EVT_BUTTON, self.OnView2DButton, self.view2DButton)

        self.camHeight = wx.StaticText(self, -1, pos=(1030, 150), style=wx.ALIGN_CENTER)
        self.camHeight.SetLabel("Camera Height")
        self.camHeightSlider = wx.Slider(self, -1, pos=(1030, 180), size=(200, 50),
                                     style=wx.SL_HORIZONTAL | wx.SL_AUTOTICKS,
                                     value=0, minValue=-50, maxValue=50)

        self.objectRotation = wx.StaticText(self, -1, pos=(1030, 250), style=wx.ALIGN_CENTER)
        self.objectRotation.SetLabel("Object Rotatation (Y)")
        self.objectRotationSlider = wx.Slider(self, -1, pos=(1030, 280), size=(200, 50),
                                     style=wx.SL_HORIZONTAL | wx.SL_AUTOTICKS,
                                     value=0, minValue=-90, maxValue=90)

        self.zoomLabel = wx.StaticText(self, -1, pos=(1030, 350), style=wx.ALIGN_CENTER)
        self.zoomLabel.SetLabel("Zoom")
        self.zoomSlider = wx.Slider(self, -1, pos=(1030, 380), size=(200, 50),
                                              style=wx.SL_HORIZONTAL | wx.SL_AUTOTICKS,
                                              value=10, minValue=1, maxValue=200)

        self.Bind(wx.EVT_SLIDER, self.OnCamHeightSlider, self.camHeightSlider)
        self.Bind(wx.EVT_SLIDER, self.OnRotationSlider, self.objectRotationSlider)
        self.Bind(wx.EVT_SLIDER, self.OnZoomSlider, self.zoomSlider)

    def OnView2DButton(self, event):
        self.canvas.objectAngle = 0.0
        self.canvas.camHeight = 0.0

    def OnCamHeightSlider(self, event):
        val = event.GetEventObject().GetValue()
        self.canvas.camHeight = val/10.0

    def OnRotationSlider(self, event):
        val = event.GetEventObject().GetValue()
        self.canvas.objectAngle = val

    def OnZoomSlider(self, event):
        val = event.GetEventObject().GetValue()
        self.canvas.zoom = val/10.0


class OpenGLCanvas(glcanvas.GLCanvas):
    def __init__(self, parent) :
        self.initialized = False
        self.size = (1024,720)
        self.aspect_ratio = 1

        self.objectAngle = 0.0
        self.zoom = 1.0
        self.camHeight = 1.0

        glcanvas.GLCanvas.__init__(self, parent, -1, size = self.size)
        self.context = glcanvas.GLContext(self)
        self.SetCurrent(self.context)
        self.Bind(wx.EVT_PAINT, self.OnDraw)
        self.Bind(wx.EVT_IDLE, self.OnIdle)

        self.InitGL()


    def InitGL(self):
        glMatrixMode(GL_PROJECTION)
        glLoadIdentity()
        self.aspect_ratio = float(self.size[0]) / self.size[1]
        gluPerspective(60, self.aspect_ratio, 0.1, 1000.0)
        glViewport(0,0,self.size[0], self.size[1])

        glClearColor(0.25, 0.25, 0.25, 1.0)


    def OnDraw(self, event):
        global matrixShow
        # clear color and depth buffers
        if not self.initialized :
            self.InitGL()
            self.initialized = True
        glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)

        # position viewers
        glMatrixMode(GL_MODELVIEW)
        glLoadIdentity()
        gluLookAt(0,self.camHeight*self.zoom,self.zoom, 0, 0, 0, 0,1,0)

        glRotatef(self.objectAngle, 0,1,0)

        self.drawAxis()

        matrixShow.OnDraw()

        self.SwapBuffers()

    def OnIdle(self, event):
        matrixShow.OnIdle()
        self.Refresh()

    def drawAxis(self):
        glLineWidth(2)
        glColor3f(0.25, 0.15, 0.25)
        glBegin(GL_LINES)
        for i in range(-10,11,1):
            glVertex3f(i, 0, -10)
            glVertex3f(i, 0,  10)
        for i in range(-10, 11, 1):
            glVertex3f(-10, 0, i)
            glVertex3f( 10, 0, i)
        glColor3f(0.2, 0.2, 0.25)
        for i in range(-10, 11, 1):
            glVertex3f(i, -10, 0)
            glVertex3f(i, 10, 0)
        for i in range(-10, 11, 1):
            glVertex3f(-10, i, 0)
            glVertex3f(10, i, 0)
        glColor3f(1,0,0)
        glVertex3f(0, 0, 0)
        glVertex3f(10, 0, 0)
        glColor3f(0, 1, 0)
        glVertex3f(0, 0, 0)
        glVertex3f(0, 10, 0)
        glColor3f(0, 0, 1)
        glVertex3f(0, 0, 0)
        glVertex3f(0, 0, 10)
        glEnd()




def main() :
    app = wx.App()
    frame = MyFrame()
    frame.Show()
    app.MainLoop()


if __name__ == "__main__" :
    main()
```
