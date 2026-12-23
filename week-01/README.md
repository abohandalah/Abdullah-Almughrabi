# Week 01 — Weekly Task
## Commands
- `mkdir ros2_workspace` to make directory named ros2_workspace
- `ls` to make a list of all the elements in home
- `cd ros2_workspace/` to change directory from home to ros2_workspace
- `touch README.md` to make a file named README.md
- `nano README.md` to write in the file named README.md
- `cat README.md` to read what is in the file named README.md
- `tree ros2_workspace/` to make a list of all the elements in ros2_workspace in tree theme
## Deliverables
### 1. The output of ```tree ~/ros2_workspace```

[workspace_structure.txt](workspace_structure.txt)
```
ros2_workspace/
├── config
│   └── setup_notes.txt
├── logs
├── README.md
└── src

4 directories, 2 files

```

### 2. The contents of ```~/ros2_workspace/README.md```

```
This workspace is prepared for ROS 2 development.
Ubuntu 24.04 LTS
ROS 2 Jazzy Jalisco
```

### 3. The contents of ```~/ros2_workspace/config/setup_notes.txt```

```Configuration files will be placed here.```

### 4. The screenshot of ```tree ~/ros2_workspace``` in the terminal

![tree output](screenshots/tree.png)

### 5. Self-validation checklist
- [x] ```tree ~/ros2_workspace``` shows ```src```, ```logs```, and ```config```, the file ```README.md```, and the file ```setup_notes.txt``` inside config.
- [x] ```cat ~/ros2_workspace/README.md``` prints the four lines of step 2 exactly.
- [x] ```cat ~/ros2_workspace/config/setup_notes.txt``` prints ```Configuration files will be placed here.```
- [x] ```cat ~/workspace_structure.txt``` prints the same tree as step 4.
- [x] The screenshot shows the ```tree ~/ros2_workspace``` command and its output.
- [x] Your repository is **Public**, is named with your full name, and has one ```week-01``` folder with ```README.md```, ```workspace_structure.txt```, and ```screenshots/```.
- [x] Your repository's root ```README.md``` has your name, the course title, a short description, and a link to ```week-01```.
- [x] The ```week-01``` link opens in a private browser window, and every file and the screenshot are visible.
- [x] No file or screenshot contains a password, a token, or other private information.
- [x] You submitted the ```week-01``` link on Google Classroom before the deadline.
