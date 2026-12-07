# face-recognition-attendance-system

A webcam face-recognition attendance system, in one notebook.

## What the notebook does

`selfDriving_arabTech.ipynb` installs `cmake`, `dlib`, `face_recognition` and `numpy`, then:

1. Reads a folder of known faces, taking the file name as the person's name.
2. Converts each image to RGB and stores its `face_recognition` encoding.
3. Opens the webcam with OpenCV, resizes each frame to a quarter (`frame_resizing = 0.25`) for speed, and finds faces and encodings in it.
4. Compares each detected face against the known encodings with `compare_faces` and `face_distance`.
5. For a match not already in the file, appends `name,HH:MM:SS` to `Attendance.csv`.

## Run it

The notebook expects the known faces at a local path (it is set to a Windows folder, `D:\Projects\Attendance_system\AttendanceImages`), an `Attendance.csv` next to the working directory, and a webcam.

Note the file name: the notebook is called `selfDriving_arabTech`, but the code inside is the attendance system, not anything self-driving.

---

Elsayed Elmandoh - NLP/LLM Engineer - [elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
