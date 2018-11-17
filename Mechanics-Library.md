

Archiving / Value adding 
Taking some lines of a spreadsheet, then adding it to the top of another ss.
Good example in 1304
https://script.google.com/d/106uGR51P7Bakm_bHBMRE2Tg1IwK7DKi6S5WUqfvfRhOnWmsKYpgkkJSp/edit


Cleaning dupes in a spreadsheet
Example in 1304
https://script.google.com/d/106uGR51P7Bakm_bHBMRE2Tg1IwK7DKi6S5WUqfvfRhOnWmsKYpgkkJSp/edit


Mailing
 MailApp.sendEmail("denis.anscomb@gmail.com","Oh dear",id + "701 Flux Capacitor" );

Length of a single column
var Avals = ss.getRange("A1:A").getValues();
var Alast = Avals.filter(String).length;

