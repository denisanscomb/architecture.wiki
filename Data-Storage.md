1. Archiving event data and generating reporting on it.


All events are stored as strings in 1301 Data Storage. Lots of information is mapped to the event.
Initially:
User,Account,Contact,Snippet,URL,Label,Event Notes,BAU,IMPACT,Date,ID,Home,Individual LinkedIn,ACCOUNT SIZE,CONTACT TYPE,RELATIONSHIP TYPE,CONTACT TERRITORY,Source,,Last bMail,Label,Note,URL,Copy,Last Event,Label,Note,URL,Company,Contact Email,User Email,Role,User Story,,Pulled?,Archived?,,

In 1302 Sweeper (container to 1301), pullingmachine() sweeps all non-archived events from 702 Flux into 1301.

deduper3() takes out any duplicates that make it to archiving
cleanup() deletes any empty rows resulting from deduplication.

pullingmachine(), deduper3() & cleanup() are all triggered every hour.

Then at the iProcessor stage, if the event is labelled as a Non-Event or No Change, any non-labelled items with the source id of the event (source id is the unique email id of the source of the event) AND the same contact and account, are labelled Non-Event or No Change + "indexed1". 

QA then adds QA and the label and 'indexed2' which is part of the function uHop2() which is in 003 cpQA2

909 backfill for 1301 is a script that retro fixed labels that hadn't been added to the archives.

****Note - 16/9 we are currently archiving sent emails with 909 - backup2()

30/10/18 - added Ghettotest which checks that all events in 1301 sheet 3 have been archived by testing to see if they are still marked with a 'no' in the archived column. Probably not fool proof....



