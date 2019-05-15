# Software upgrade specification 
## 1.Software upgrade description
### 1.1.Software upgrade background
After the Design Right software version 1.0 was completed, some defects and deficiencies have been discovered after a period of use, so the software is upgraded to fix these defects and deficiencies, and improve convenience according to user habits.
### 1.2.Software upgrade purpose
The purpose of the Design Right software upgrade is to improve the usability, reliability, and efficiency of the software.
# 2.Software upgrade instructions
## 2.1.Software interface upgrade
### 2.1.1. Add background color
Background color is added on the software window. The background color uses blue, which not only improves the aesthetics of the interface, but also helps to distinguish the position of the text when the user edits the text.
In order to keep the window color consistent, the background color of the three buttons at the bottom of the software window is also set to blue.
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_01.png)<br/>
### 2.1.2.Add review menu bar
A “Review” menu bar is added on the software window. Under the menu bar, there is an “Open Review Window” command. By checking or unchecking it, the review window is opened or closed.
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_02.png)<br/>
<br/>
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_03.png)<br/>
<br/>
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_04.png)<br/>
### 2.1.3. Add Chinese step hints
The step hints located under the step titles on the software window can display Chinese according to the selected language.
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_05.png)<br/>
### 2.1.4. Add Chinese display in right click menu 
After the software is started, if the current step allows some operations in the right click menu, the menu bar will be displayed when the right mouse button is clicked, and the command text on the menu bar will be automatically switched into the correct language according to the language selection.
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_06.png)<br/>
## 2.2.Software function upgrade
### 2.2.1. Add review function
After the software is started, if the current step uses the content saved in the previous step, the content saved in the previous step will be displayed in the newly opened window. The condition for opening this window is that the "Open Review Window" command under the "Review" menu bar must be checked. If this review window is closed, you can open the review window by unchecking the "Open Review Window" command under the "Review" menu bar and then re-checking this command.
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_07.png)<br/>
### 2.2.2. Add function to return the pre-step
After the software is started, if the current step will use the content saved in the previous step and the review window is opened, there is a “Go to this step” button at the bottom of review window. When this button is clicked, the current step will be changed to the step shown in the review window.
If the step after jump still uses the content saved in its previous step and the review window is still opened, the content saved in its previous step will be displayed in the review window.
With this function, as long as there is content saved in previous step and the review window is always opened, continuous jump can be realized until the current step does not use the content saved in the previous step, and then the review window will be closed.
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_08.png)<br/>
<br/>
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_09.png)<br/>
### 2.2.3. Add function to return the current step from the previous step
After using the review window to jump to the previous step, when right-click on the displayed main window, there is a “Go back to previous step” command. By clicking this command, return to the step before jumping.
If there are many jumps made through the review window, “Go back to previous step” command can be used to achieve continuous return.
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_10.png)<br/>
<br/>
![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%202.0/EN/EN_11.png)<br/>
<br/>