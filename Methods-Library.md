

Archiving / Value adding 
Taking some lines of a spreadsheet, then adding it to the top of another ss.
Good example in 1304
https://script.google.com/d/106uGR51P7Bakm_bHBMRE2Tg1IwK7DKi6S5WUqfvfRhOnWmsKYpgkkJSp/edit


Cleaning dupes in a spreadsheet*** the .join() is necessary even with a single unit of data in the array ***
Example in 1304
https://script.google.com/d/106uGR51P7Bakm_bHBMRE2Tg1IwK7DKi6S5WUqfvfRhOnWmsKYpgkkJSp/edit


Mailing
 MailApp.sendEmail("denis.anscomb@gmail.com","Oh dear",id + "701 Flux Capacitor" );

Length of a single column
var Avals = ss.getRange("A1:A").getValues();
var Alast = Avals.filter(String).length;

dealing with Dates
var time2 = lame.substring(pos2+9,pos2+48); // scrapes out the date
    var dt7 = new Date(time2); // puts the date into a structured form
    var dtform2 = dt7.valueOf(); // turns the date into milliseconds
    if((dtform2 - sdt)>0 && (edt - dtform2)>0){ 
This one (todo) also works: https://script.google.com/macros/d/MVg7AzIAAEtk1ZsklUBKiDgLB41PovyLh/edit?uiv=2&mid=ACjPJvF927qqtqaqq6keyT0hEkjr3cVsYmP-3OjbJRdof7UehF9-Vcum24NHRRIy6MUynSxIKymDe1jO4NoPE446-jZcuGdqv7iDiSUxhOxRkT_H-7KKLerAs7cbj-cuDy1mcn0AGg3qm0E

UI pop-up
SpreadsheetApp.getUi().alert("No URLs on record")

Add a button:
function onOpen(){  
var ui = SpreadsheetApp.getUi();
      ui.createMenu("Index")
       .addItem("1 Call Events", "pEv")
       .addItem("2 Write Event ID", "eventQA2")
       .addToUi();
}

Finding position on a sheet:

var sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  var row = sheet.getCurrentCell().getRow();
  var column = sheet.getCurrentCell().getColumn();
  
creating then printing an Array()
**must add each variable to the array as an OBJECT:
 var nom1 = data[i][0]; // variable set
 var nom = [nom1]; // variable to object
 name.push(nom) // push the object in
 ss6.getRange(2,8,name.length,name[0].length).setValues(name); 
