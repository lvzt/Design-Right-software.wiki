Software upgrade specification

# 

# **1. Software upgrade description**

## 1.1. Software upgrade background

After the Design Right software version 2.0 was completed, some defects
and deficiencies have been discovered after a period of use, so the
software is upgraded to fix these defects and deficiencies, and improve
convenience according to user habits.

## 1.2. Software upgrade purpose

The purpose of the Design Right software upgrade is to improve the
usability, reliability, and efficiency of the software.

# **2. Software upgrade instructions**

## 2.1. Software interface upgrade

### 2.1.1. Adjust software interface buttons 

The software interface buttons have been reduced from the original four
to three. Only two of the original buttons have been retained: "Next"
and "Previous," while two of the original buttons, "Save and Next" and
"Save and Previous," have been removed. Additionally, a new "Save"
button has been added.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_01.png)

### 2.1.2. Add tools menu bar

The "Tools" menu bar is added to the software interface. There is an
"Import from OCR" command under the menu bar. Clicking this command
opens the text recognition window.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_02.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_03.png)

### 2.1.3. Add text recognition setting and select recognition file window

After opening the text recognition window, you can set the text
recognition language in the new window. After the setting is complete,
you can select a file for text recognition.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_04.png)

### 2.1.4. Add display of text recognition model library download link

The text recognition window provides download link for the required text
recognition models. Clicking on this link can automatically open a web
browser and navigate to the respective web pages.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_05.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_06.png)

### 2.1.5. Add the function of selecting file for recognition

In the text recognition window, click the "Select a file to Recognize"
button to open a new window where you can choose a file to recognize.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_07.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_08.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_09.png)

### 2.1.6. Add preview window after table recognition

After selecting the file to be recognized in the text recognition
window, if the current step requires filling in a table, a window will
automatically be shown up to preview the text recognition results in
table format.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_10.png)

## 2.2. Software function upgrade

### 2.2.1. Add function of setting the model path for text recognition models

On the text recognition window, clicking the "Browse" button is to
select a folder in a new window, which contains the text recognition
models. After selecting the folder, click "Select Folder."

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_11.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_12.png)

### 2.2.2. Add function of text recognition model detection hint

After selecting the folder containing the required text recognition
models, the software will automatically detect the models in the folder.
If no models are detected, it will prompt that the folder does not
contain any valid model files.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_13.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_14.png)

### 2.2.3. Add function of selecting recognition language type

In the text recognition window, select the language type to be used
through the drop-down menu in the "Select a language(s) for recognition"
column.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_15.png)

### 2.2.4. Add function of downloading text recognition model

In the text recognition window, after selecting the language type to be
used in the "Select language(s) for recognition" column then clicking
“Download” button, the software will automatically download and
configure the corresponding language model.

During the download of the text recognition language model, the
"Download" button will be disabled, and it will be re-enabled after the
download is complete.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_16.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_17.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_18.png)

### 2.2.5. Add function of displaying hint for re-download 

The software will determine whether the model file of selected language
type already exists in the current text recognition model folder. If it
does exist, a hint will be displayed, asking if the user wants to
download it again. If the user clicks "Yes", the software will
re-download the language model file. If the user clicks "No", the
language model file will not be downloaded.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_19.png)

### 2.2.6. Add function of displaying hint for download failure

When the software is downloading the text recognition language model, if
the download is interrupted due to network or other problems, the
software will display an error message and remind the user to download
again.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_20.png)

### 2.2.7. Add function of language selection restriction

In the text recognition window, under the "Select the language for
recognition" section, the software will limit the options for the other
selection based on the chosen language. Specifically, when "English" is
selected for the first option, any language can be chosen for the second
option; but if a non-English language is chosen for the first option,
the only choice available for the second option is "English".

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_21.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_22.png)

### 2.2.8. Add function of text recognition

In the text recognition window, click on "Select a File to recognize."
In the new window, select the file to perform text recognition on, and
then click "Open."

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_23.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_24.png)

### 2.2.9. Add function of selecting calculation mode

In the text recognition window, click "GPU - Need CUDA or MPS" to use
GPU for text recognition. The software uses the "CPU" mode by default.
These two modes are exclusive so only one mode should be chose.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_25.png)

### 2.2.10. Add function of adjusting pixels in table recognition preview

In the table recognition preview window, you can use the "+" or "-"
buttons to adjust the row and column pixels of the table, or change the
corresponding pixel values by changing the sliders under the row and
column pixel value labels.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_26.png)

### 2.2.11. Add function of displaying pixel values in table recognition preview

In the table recognition preview window, after changing the row or
column pixel values, the values below the changed row or column pixel
value labels will automatically be changed.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_27.png)

### 2.2.12. Add function of regenerating table 

In the table recognition preview window, click "Regenerate table", the
software will calculate the recognition result based on the new pixel
value, regenerate the table, and then display it.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_28.png)

### 2.2.13. Add function of accepting the result of table recognition preview

In the table recognition preview window, click "Accept" to accept the
current result, and then the software will automatically close the
current window and display the result in the main window.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_29.png)

### 2.2.14. Add function of abandoning the result in the table recognition preview

In the table recognition preview window, click "Abandon" to abandon the
current result, and then the software will automatically close the
current window and redisplay the text recognition window.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_30.png)

### 2.2.15. Add function of automatic calculation of upper triangle

In the "Execution" section under "Establish task precedence
relationship", add the functionality to automatically transform the
table into an upper triangular form. Users can right-click on any cell
in the table to access the "Shape to Upper Triangular" command. After
left-clicking this command, the software will automatically convert the
table into an upper triangular form.

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_31.png)

![](https://github.com/lvzt/Design-Right-software/blob/master/pic/Version%203.0/EN_32.png)
