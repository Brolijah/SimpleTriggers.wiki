Welcome to the SimpleTriggers wiki!  
Or rather... it's mainly a big giant text dump for exported triggers.  

UCoB "BigNaelQuotes"-plogon style Triggers, makes nael quotes popup in the gimmick text.  
If you want, you can customize the response text to show what you want, for example "OUT -> IN"  
I haven't been in UCoB in a while, so I need to test if this is right. Nael quotes are weird cuz they have linebreaks (`\n`) in the raw string. The plugin replaces linebreaks with spaces before checking for matches.  
```json
{"Name":"UCoB","Triggers":[
{"expression":"O hallowed moon,  shine you the iron path!","response":"O hallowed moon, shine you the iron path!","doPopup":true,"popupStyle":1},
{"expression":"O hallowed moon,  take fire and scorch my foes!","response":"O hallowed moon, take fire and scorch my foes!","doPopup":true,"popupStyle":1},
{"expression":"Blazing path,  lead me to iron rule!","response":"Blazing path, lead me to iron rule!","doPopup":true,"popupStyle":1},
{"expression":"Take fire,  O hallowed moon!","response":"Take fire, O hallowed moon!","doPopup":true,"popupStyle":1},
{"expression":"From on high I descend,  the iron path to walk!","response":"From on high I descend, the iron path to walk!","doPopup":true,"popupStyle":1},
{"expression":"From on high I descend,  the hallowed moon to call!","response":"From on high I descend, the hallowed moon to call!","doPopup":true,"popupStyle":1},
{"expression":"Fleeting light!  Amid a rain of stars,  exalt you the red moon!","response":"Fleeting light! Amid a rain of stars, exalt you the red moon!","doPopup":true,"popupStyle":1},
{"expression":"Fleeting light!  'Neath the red moon,  scorch you the earth!","response":"Fleeting light! 'Neath the red moon, scorch you the earth!","doPopup":true,"popupStyle":1},
{"expression":"From on high I descend,  the moon and stars to bring!","response":"From on high I descend, the moon and stars to bring!","doPopup":true,"popupStyle":1},
{"expression":"From hallowed moon I descend,  a rain of stars to bring!","response":"From hallowed moon I descend, a rain of stars to bring!","doPopup":true,"popupStyle":1},
{"expression":"Unbending iron,  take fire and descend!","response":"Unbending iron, take fire and descend!","doPopup":true,"popupStyle":1},
{"expression":"Unbending iron,  descend with fiery edge!","response":"Unbending iron, descend with fiery edge!","doPopup":true,"popupStyle":1},
{"expression":"From hallowed moon I descend,  upon burning earth to tread!","response":"From hallowed moon I descend, upon burning earth to tread!","doPopup":true,"popupStyle":1},
{"expression":"From hallowed moon I bare iron,  in my descent to wield!","response":"From hallowed moon I bare iron, in my descent to wield!","doPopup":true,"popupStyle":1}]}
```

Forlorn Maidens and The Forlorn  
I *think* the second one is right. I know the first one is. But I haven't seen a larger "The Forlorn" in a while.  
If you want it to be just a single trigger, you could remove everything after "drawn" and it would match both.  
```json
{"Name":"Fates","Triggers":[
{"expression":"The smell of death has drawn a Forlorn maiden to the battlefield!","response":"Forlorn Maiden spotted!","doResponseTTS":true,"doPopup":true,"popupStyle":1},
{"expression":"The smell of death has drawn the Forlorn to the battlefield!","response":"The Forlorn spotted!!","doResponseTTS":true,"doPopup":true,"popupStyle":1}]}
```


This one's a joke trigger idea some friends gave me...  
The Tyrant, Foot Connoisseur  
```json
{"Name":"Foot Meister","Triggers":[
{"expression":"Show me your footwork","response":"Show me your feet!","doPopup":true,"popupStyle":1},
{"expression":"It's Tyranny Time, folks! He knows no mercy, and he's never tasted defeat!","response":"He's never tasted your feet!","doPopup":true,"popupStyle":1}]}
```
