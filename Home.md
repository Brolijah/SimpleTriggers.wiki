Welcome to the SimpleTriggers wiki!  
Or rather... it's mainly a big giant text dump for exported triggers.  

The json string for exporting a lot of triggers can be really verbose. You can strip out some values if you don't mind them being set to their defaults after being imported. In the future, I want to re-approach the JSON export by cleaning out "default" values.

UCoB "NaelQuotes"-plogon style Triggers, makes nael quotes popup in the gimmick text.  
If you want, you can customize the response text to show what you want, for example "OUT -> IN"
```json
{"Name":"UCoB","enabled":true,"opened":true,"Triggers":[
{"expression":"O hallowed moon,  shine you the iron path!","response":"O hallowed moon, shine you the iron path!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"O hallowed moon,  take fire and scorch my foes!","response":"O hallowed moon, take fire and scorch my foes!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"Blazing path,  lead me to iron rule!","response":"Blazing path, lead me to iron rule!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"Take fire,  O hallowed moon!","response":"Take fire, O hallowed moon!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"From on high I descend,  the iron path to walk!","response":"From on high I descend, the iron path to walk!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"From on high I descend,  the hallowed moon to call!","response":"From on high I descend, the hallowed moon to call!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"Fleeting light!  Amid a rain of stars,  exalt you the red moon!","response":"Fleeting light! Amid a rain of stars, exalt you the red moon!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"Fleeting light!  'Neath the red moon,  scorch you the earth!","response":"Fleeting light! 'Neath the red moon, scorch you the earth!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"From on high I descend,  the moon and stars to bring!","response":"From on high I descend, the moon and stars to bring!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"From hallowed moon I descend,  a rain of stars to bring!","response":"From hallowed moon I descend, a rain of stars to bring!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"Unbending iron,  take fire and descend!","response":"Unbending iron, take fire and descend!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"Unbending iron,  descend with fiery edge!","response":"Unbending iron, descend with fiery edge!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"From hallowed moon I descend,  upon burning earth to tread!","response":"From hallowed moon I descend, upon burning earth to tread!","enabled":true,"doPopup":true,"popupStyle":1},
{"expression":"From hallowed moon I bare iron,  in my descent to wield!","response":"From hallowed moon I bare iron, in my descent to wield!","enabled":true,"doPopup":true,"popupStyle":1}]}
```