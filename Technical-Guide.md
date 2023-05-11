# Purpose and Scope of Documentation
### This is not meant to be a full Google Sheets tutorial, but rather an explanation of how you could make a project similar to this one. You can find the sample project as a view only file [here](https://docs.google.com/spreadsheets/d/1MfqIipo677HdGMw6Zoe-lFsJfxcoiIkj2FHQcrb4XR8/edit?usp=sharing).

This guide serves to explain how Powerschool or other SIS reports can be utilized to provide a concise and actionable snapshot of a students' progress to better communicate with students and families. The main purpose for using Google Sheets is to parse these otherwise hard to read SIS reports into something more accessible. Google Sheets is nearly universally accessible for staff, faculty, and administrators alike. This document will explain the tools you need to create a project like this one for your own staff, students, and families. 

***
# Section 1- Reports
## This is likely the most difficult part of the process if you do not already have reports set up in your SIS. If you do not have any reports that provide the information you need you will have to reach out directly to your SIS administrator for your district. If you are that administrator, you likely have the technical knowledge to skip this section entirely. 

Note- This documentation will only be looking at Powerschool as it is widely used and what this project was based off. 

The first step will be finding a report that has the information that you need in it. For this project that information was found across 3 different reports. For this project, the reports needed to contain each students' grade for each marking period, the entire gradebook for the current marking period, and how the grading for each class worked (total points or category weighting). 

These reports must generate a csv or equivalent file, a pdf is not going to be very useful. This means that the reports you are looking for will likely either be sql reports or PSCB reports. 

Note- I've made projects like these quite a bit, take my advice and make a tab for each of these reports in your spreadsheet and name those tabs the name of the report you ran. It will make it easier to upkeep in the future.
***

# Section 2- Spreadsheet Magic
## For the sake of brevity this document will not be a full technical tutorial on how each and every sheets function works. Though I will give the syntax for a couple of very useful functions. 

The difficult part with reports like this is that they likely aren't designed to be used for tools like what we're building. That is to say that the format you get the data in may not be entirely clean. This can happen for a lot of reasons, but unless we clean our data we will be in for a world of hurt down the line. 

I suggest leaving the reports alone in the separate tabs so that it will be easier to update the sheet in the future. If you edit the report directly in the spreadsheet you will have to be sure you make the same exact edits in the future, so best practice here will be cleaning the raw reports into a new tab. 

I will give one example of what this may look like:
### The Problem
When getting data from the gradebook some teachers may have assignments in but no grades for them. This may look like  '/20' in our data. Say we need to find the points earned and the points possible for this assignment. If we used a split function like this: =split([/20],"/",true) we would be returned a single cell that is just '20'. But if we used that same formula on a typical assignment score like 17/20 we would be returned two cells like this [17][20]. For this case it would be totally fine to redact any assignments that don't have a score posted yet since they aren't effecting the grade anyways.

### The Solution
In the sample project included in this repository this problem is addressed by filtering the assignment report to only included assignments that have a '%' in the grade. This can be done because if an assignment is scored like /20, the accompanying percent grade is '0' instead of '0%'

##The functions you'll need
I just talked about the filter function, this function will be your bread and butter for this project. The filter function allows us to return an array where only specified conditions are met. 

Let's say we have some sample data:
[A]   [B]    [C]   [D]
[ID][Name][Class][Grade]
[1][Name1][Math][72]
[2][Name2][Math][52]
[3][Name3][English][88]

The syntax for this function is as follows: =filter([Range to Return],[Condition 1],{Condition 2}… )
You only need 1 condition, any further conditions are optional. Know that all conditions must be true to return a value. But you can nest an or() function as a conditional if need be. 

Using the filter function we can pick out all sorts of things. Let's say we want the names of students with a grade below a 60. The function could be written like this:
=filter(B:B, D:D < 60) 
This would return like this
[Name2] 

Let's say we also want the class in our return. We could re-write the function to look like this:
=filter(B:C, D:D < 60 )
and we would be returned this
[Name2][Math]

Using the filter function will allow you to get just the information you need where you need it. Honestly, 90% of this project is just filtering the data based on key terms. I heavily leaned on student name/id and course codes for the sample project. 

### Niche functions to use in your filters or elsewhere
=unique([Range]) returns each value that appears in the range 1 time. Useful to create a roster of all your students
=regexmatch([text],[regular_expression]) returns a boolean based on the regular expression you listed. 
=regexreplace([text],[regular_expression],[String to Replace with]) selectively replace specific parts of a text with something else. In the sample this is used to parse the category weights to remove special characters or everything but letters. This `[^A-z]` regular expression selects everything that isn't a letter. It's used to isolate the name of the category weight from it's define weight. The regular expression `"\d+"` is used in a regexextract to isolate just the digits from the category weight.
=split([text],[delimiter],{split by each}) used to split values in one cell into multiple cells based on a delimiter. The delimiter is where the split will happen, and the delimiter character is removed. This is used in this project to split the category weights from 1 cell to multiple cells. 

To see the official documentation for all Google Sheet functions see [the google support forum](https://support.google.com/docs/table/25273?hl=en&ref_topic=3105625&sjid=4380671893009420248-NA)
***
# Section 3- Architecture
I'm going to keep this section brief, but there are few very important thigs to keep in mind when setting up the layout of your spreadsheet. 

The most important thing to do is make your report sheet entirely responsive to a single cell. In the sample this cell is the students name. 
The sample is set up almost like a hierarchy of information. Look at the report sheet in the sample:
![Sample Output](https://github.com/benjamindobbs/Google-Sheets-Outreach/assets/54630929/9dba41d5-44dd-4741-b8e2-72bf09244542)

The classes and class codes listed in this section are filtered from the full gradebook by the students name. This means if the name changes, the class would change as well. The categories are filtered from the category weighting report by class code. The assignments are filtered from the total assignment list by class code and student name. The total points and earned points are filtered from the gradebook by student name, class code, assignment name or assignment category.

By referencing the values in cells that are dynamic and based off the name we get a flow of data that will responsively pull the information we want. If the name changes, the class changes, the assignments change, and the scores change. 

When outlining the architecture for your project make sure that you are setting everything up to dynamically reference a single value. That will ensure that when that value changes, that everything will fall into place neatly. 
***

# Section 4- App Script and Automation
Google App Script is like java script with some added functionality to work with the google suite. We will use app script to generate PDFs of our reports and can additionally be used to automatically send emails with the PDF or a custom message to families, students, or anyone else. 

Here is the function I wrote to generate the pdf:
```
function makePDF() {
  var ss = SpreadsheetApp.getActiveSpreadsheet(); //get the active spreadsheet
  var token = ScriptApp.getOAuthToken(); //get the OAuth token required to generate a pdf
  var sheet = ss.getSheetByName('M4 Grade Calculation'); //get the sheet that will be turned into a pdf
  var paramSheet = ss.getSheetByName('Execution Parameters'); //get the sheet with information for the file name (advisors name)
  var date = Utilities.formatDate(new Date(), "GMT+1", "MM-dd-yyyy") //get todays date in a MM-dd-yyyy format
  var advisorName = paramSheet.getRange("B2").getValue(); //get the name of the advisor for the filename


  var url= "https://docs.google.com/spreadsheets/d/SS_ID/export?".replace("SS_ID",ss.getId()); //this is the same for everyone, this builds the url to fetch the pdf later
  var folderID = paramSheet.getRange("C1").getValue(); //get the ID of the folder the report will go in 
  var folder = DriveApp.getFolderById(folderID); //get the folder object 
  var studentName= sheet.getRange("I7").getValue(); //get the name of the current student for the filename
  var pdfName =  advisorName + "-M4-Progress-Report" + "-" + studentName + "-" + date; //make the name of the file 

  var url_ext = 'exportFormat=pdf&format=pdf' //set the parameters of the pdf
  + '&size=letter' //set the paper size to letter
  + '&portrait=true' //set the orientation to portrait
  + '&scale=4' //set the scale to fit to page
  + '&sheetnames=false&printtitle=false' //don't include the title of the tab
  + '&pagenumbers=false&gridlines=false' //don't show gridlines
  + '&fzr=false' //include this regardless of your setup
  + '&gid='; //include this regardless of your setup

  var response = UrlFetchApp.fetch(url + url_ext + sheet.getSheetId(), { //create the pdf blob
    headers: {
      'Authorization': 'Bearer ' + token
    }
  });

  var blob= response.getBlob().setName(pdfName + '.pdf'); //set the name of the blob 
  folder.createFile(blob); // turn the blob into an actual file and save it to the folder object
}
```



And here is the function I wrote to loop through the students each advisor has:
```
function main() {
  var ss = SpreadsheetApp.getActiveSpreadsheet(); //get the active sheet
  var reportSheet = ss.getSheetByName('M4 Grade Calculation'); //get the tab the report is in
  var paramSheet = ss.getSheetByName('Execution Parameters'); //get the tab with the roster and other information
  var sectionEntrollment = paramSheet.getRange("A3:A").getValues(); //get all of the values that could be in the roster
  var sectionTotal = sectionEntrollment.filter(String).length; //find the number of students in the roster
  var nameRange = reportSheet.getRange("I8"); //get the range of where the students name goes in the report

  for(var i=0; i<sectionTotal; i++){ //loop for the number of students in the section
    if(sectionEntrollment[i]==""){ //catch incase we hit the end of the roster 
      break;
    }
      
      nameRange.setValue(sectionEntrollment[i]); //change the name in the report sheet to the next students name
      makePDF(); //make the pdf for that student
      Utilities.sleep(i*1000); //Google will cancel the script if it receives too many calls to make a pdf. You have to wait 1 second longer everytime you make a new pdf within the same function. This pauses the functions for a linearly increasing amount of time as the function runs. It's best to run many small rosters instead of 1 large roster to save time.
  }
}
```
***
If you have any additional questions feel free to open an issue on this repository or email me at dobbb001@hartfordschools.org 
