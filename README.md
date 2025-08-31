# EyeControlledMouse_Py

import cv2
import mediapipe as mp
import pyautogui

cam = cv2.VideoCapture(0)

face_mesh = mp.solutions.face_mesh.FaceMesh(refine_landmarks=True)  #Face Detection

screen_w, screen_h = pyautogui.size()                              
while True:
    ret, frame = cam.read()
    frame = cv2.flip(frame, 1)                            
    RGB_color = cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)           
    output = face_mesh.process(RGB_color)                         
    landmark_points = output.multi_face_landmarks
    frame_h, frame_w,_ = frame.shape
    #print(landmark_points)
    if landmark_points:
        landmarks = landmark_points[0].landmark
        for id, landmark in enumerate(landmarks[474:478]):
            x = int(landmark.x * frame_w)                        
            y = int(landmark.y * frame_h)                        
            cv2.circle(frame, (x, y), 3, (0, 255, 0))
            if id == 1:
                screen_x = screen_w/frame_w * x                   
                screen_y = screen_h/frame_h * y
                pyautogui.moveTo(screen_x,screen_y)
        left_eye = [landmarks[145], landmarks[159]]
        for landmark in left_eye:
            x = int(landmark.x * frame_w)
            y = int(landmark.y * frame_h)
            cv2.circle(frame, (x, y), 3, (0, 255, 255))
            if ( left_eye[0].y -left_eye[1].y) < 0.006 :
              print("Click")
              pyautogui.click()
              pyautogui.sleep(1)


  cv2.imshow("EyeControlledMouse", frame)
  if cv2.waitKey(1) & 0xFF == ord('q'):
        break


cam.release()
cv2.destroyAllWindows()
