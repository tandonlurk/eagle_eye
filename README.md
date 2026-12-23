# eagle_eye

View the camera (press q to quit):

```
.venv\Scripts\python -c "import cv2;c=cv2.VideoCapture(0,cv2.CAP_DSHOW);c.set(3,1920);c.set(4,1080);c.set(6,cv2.VideoWriter_fourcc(*'MJPG'));[cv2.imshow('cam',c.read()[1]) for _ in iter(lambda:cv2.waitKey(1)!=ord('q'),False)]"
```
