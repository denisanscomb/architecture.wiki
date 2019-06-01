The Flux Capacitor is the scraping system that pulls parts of the gmails relating to the events into sheet 702 Flux Data.

It currently pulls data from the following gmails:

edwekkpmgindex@gmail.com -  pullMails: this is set to pull up to 10 gmails every 20 mins 
testymctestface() runs a test of number of unread mails (x) against mail number x to check (not absolutely) that no rogue mails had emerged late or were not "marked as read". This is a major driver of dupes.


denistest301116@gmail.com
cristianindexalerts@gmail.com - pullMails3 (and deduper2 every hour is there but in faint.??)

groupindex7@gmail.com - pullMails3() + testymctestface()

pullMails2() is run from denistest301116@gmail.com,  pullMails3() from cristianindexalerts@gmail.com and pullMails() from edwekkpmgindex@gmail.com.

currently sheet 3 is being cleaned by cristianindexalerts@gmail.com running deduper2() on this sheet https://script.google.com/d/1lBgLXMlM08PXQXkE2Joj6IKeX1K1pbSaOmZqZdfUC6_wpW42G7CTrgup/edit?pli=1

Then  wrangler2() in 701 pushes the events from Sheet2 to Sheet3 and adds the contact's details. THIS IS HOSTED IN EDWEKKPMGINDEX@GMAIL ***

update 1/6/19 - now driven by wrangler3() + transfer1() from denis@index.io in 701.
This was a fix to make sure we were getting all the contacts linked to all searches - EG a facebook search would go to the first contact with facebook. 

The transfer() pushes events from Sheet5 where events are swept from gmails to Sheet2. This is cron'd from denis@index.io from 701 (ie the old container).

***NOTE*** lots of the new Flux processing is driven from the OLD script sheet 701. I just switched out the sheet IDs between old flux and new. 