# This Section is Intended for Faculty at Classical Magnet School
**Anyone can read this section but it likely won't be very useful unless your Powerschool Reports are set up exactly like ours.**
**Find the document [here](https://docs.google.com/spreadsheets/d/1piTY0lNu0Yy2_CJQ-6e15e68tcEsZo4KJoe0YEP9Vpo/edit?usp=sharing). Either make a copy for yourself or if you want you can request edit permissions and I will give them if I think you won't break everything.**
***
## Bare Bones: How do I make this work?
This document is intended to be an easy process, hopefully it actually is.
### Step 1: Update the Gradebook (Optional)
1. First we have to sign into [Powerschool Admin](https://hartford.powerschool.com/admin/pw.html) -Use the same credentials as your PowerTeacher account
2. We need to create our selection of students. Since this is a living document, please make sure you select all of the high school to avoid issues for other teachers. Alternatively you can make a copy of the spreadsheet and only make the report for your students.
2b. To select the entire high school follow these steps:
Click on "Advanced"
![Step1](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/74848bb7-2339-4fb3-8840-5ce9d322d15e)

For each grade level click the number for the grade ie. 9. Then click the add button at the bottom
![Step2](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/335fd5b4-bfcd-4e06-8dec-f471410ee8cd)

Then hit the 'X' to close out of the advanced section
![Step3](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/ddf3522b-67ff-48ab-9e1b-b79320ae3b44)

### Step 2-Generating the Report
Now we will go to the PSCB Custom Reports
![Step4](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/067352ab-73b8-45ac-9e93-95e9097f85a9)

Navigate to the Grading Section
![Step5](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/8513d0e0-a686-4878-9768-7fb2f329423a)

Select 'Class- Student Assignment Status'
![Step6](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/171902ac-39b0-4cdb-a051-23459f4f2a01)

Make sure to change your 'Select Student(s)' to "Current Selection" 
![Step7](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/0194cb53-6cdd-4acb-8a3f-d39a7a5babe8)

And set the 'Grade Reporting Term' to whatever the current MP is. Right now its MP4, so I selected M4
![Step8](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/89a77cd4-f631-4180-87ec-7eca41d1bfe8)

You can leave the Status Code and Department values as the default. Then hit 'Submit'. (Note- This may take a while to load depending on how far into the term we are)

Once the button appears, press 'Export CSV'
![Step9](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/5733f2c5-af2c-4e1c-9898-d918aa6e9ed0)

2c. Add the new data from the report to the document
Once the file downloads, open the csv with Excel, Google Sheets, or any other CSV capable software.

When the file opens select everything with ctrl + a on windows, or cmd + a on mac. Then copy the selection. 

Navigate to the 'PSCB Student Assignment Status (M4)' Tab on the bottom of the document and click cell A1
![Step10](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/6083a168-da93-4bb0-abaf-480b2ee6ef28)

Then paste the data you copied from the report you ran into cell A1

If this worked you should see there is now new data in the spreadsheet! We're going to delete the first row by selecting the entire row by clicking '1' on the far left column and righting clicking '1'. Then just press the delete row button.
![Step11](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/a96df32e-bdf8-4a01-bdb9-de03df2938d3)

This should be all you need to do for updating the gradebook in the spreadsheet. I'll make sure to update the category weighting and overall student grade sections at the beginning of each MP as well as the week before Progress Reports and 2 weeks before the end of the MP.

***

### Step 3- Importing the Report

1. Navigate to the 'Execution Parameters' tab
2. Select the Advisory for the report your want to run from the Dropdown in Cell A2
3. Set the Folder ID for where you want the Reports to be put.

3a. Create a drive folder as the destination for the report

3b. Get the ID of that folder by copying everything after 'folders/' in the address bar when you have your folder open
![Step11](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/18d70cd8-685c-433c-b176-28abafc9a9af)

3c. Paste the ID you copied into cell C1

4. Press the Macro Button that says 'Yeah Um Run That'

4b. If this is your first time running the script you will need to authorize the application. 

5. When the script finishes you will get an alert at the top of the page. 
You can change the advisor and run the script again as many times as you'd like. You only need to change the folder ID if you want the new reports to go somewhere else. 

***

### Step 4- Finding the Reports
The reports should go to whatever folder you set the ID to in cell C1. If you didn't set that ID the files would default end up [here](https://drive.google.com/drive/u/2/folders/1Lf6yZMXAlVrFiijELX8gyRX3HKRUDn8R). Please don't flood this folder... 

The reports are generated with the Advisors' last name and the students' last name. You can combine the pdfs together in Adobe Acrobat if you want. 



