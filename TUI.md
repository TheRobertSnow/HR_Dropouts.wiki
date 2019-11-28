## Valmyndir
TUI okkar hefur verið hannað í kringum CRUD hönnunar hugmyndinni sem okkur var sýnt á fyrirlestri og skissuðum við upp hvað væri hægt að gera í hverju sub menu.  
__Hérna er búið að skrifa upp alla valmöguleika fyrir valmyndir__

![pic](https://i.imgur.com/SynjzVp.jpg "Valmyndir og lið")  

Framework myndirnar eru unnar í net tólinu [Figma](https://www.figma.com/) og hefur hópurinn ákveðið að við myndum vinna með scroll based TUI en ekki fake-window kerfi.  Ástæðan fyrir því að við viljum scroll based er útaf því að við teljum ekki þurfa hafa dálka hægra megin á skjánnum og væri því frekar þægilegara að geta skoðað hvað maður hefur verið að gera með að geta scrollað upp og athugað.
  
Grunn teikningar af kerfinu voru hannaðar af Arnari og Berg og sýna Menus, Sub Menus og hvernig aðgerðir myndu prenta út eða biðja um upplýsingar.  
  
  
# Login -
Ekki hefur verið ákveðið hvort við ætlum að hafa landing page en ef það væri bætt við sem C krafa myndu kostarnir vera að við getum læst ákveðnum virknum í kerfinu út frá hvaða ID er slegið inn.  
![1st Revision of Login/Landing ](https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Log%20in.png?raw=true)

# Menu -  
Við teikningu var ákveðið að hanna sub menus út frá 3 aðal aðgerðum, Create (búa til), Update (uppfæra) og View (skoða/prenta). Við teljum það vera skírara og henta líka hugsanlegri lausn okkar á að læsa ákveðni virkni, t.d. ef það væri krafa um að flugmenn eiga að geta skoðað öll flug og þess háttar (View), þá getum við læst hann út úr hinum flokkunum þar sem hann á ekki að geta haft aðgang að þeim.  
![main menu, 1st edition](https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Main_menu.png?raw=true)
  
# View Data Submenu -
  
View Data flokkurinn telst undir Read í CRUD virknin í honum væri í raun bara að skrifa upplýsingar út frá hvað notandi slær inn. Þessi undirflokkur er í raun einfaldastur því hann hefur minnsta virkni hjúpað bakvið hann.  
Fyrri myndin sýnir alla möguleika.  
Seinni myndin sýnir dæmu um útprentun.  
![View Data Submenu, 1st edition](https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/View%20Data%20Submenu.png?raw=true)
![output idea, 1st edition](https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/View_data_submenu.png?raw=true)  
  
# Create Data Submenu - 
  
Create Data flokkurinn væri með alla virkni sem tengist því að búa til nýtt tilvik af eitthverju, t.d. að búa til nýann starfsmann eða nýtt flug. Allir möguleikar innan hans eru ólíkir en virknin á þeim öllum er svipuð. Notandi velur eitthvað af möguleikum og þá er alltaf eitthvað ákveðið format sem myndi sjá til þess að allar upplýsingar sem tilvikið þarfnast myndu vera settar með.
![Create wireframe 1st edition](https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Create_data_1.png?raw=true)  
__ákveðið ferli myndi koma eftir að það væri valið, ekki er búið að ákveða hvort við treystum notenda til að slá rétt inn eða hvort við myndum þurfa checka á öllum inputs áður en tilvikið er búið til...__
![create data format 1st edition](https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Create_data_2.png?raw=true)


# Update Data Submenu -

Update Data flokkurinn er með alla þá virkni sem kemur því við að uppfæra gögn sem eru nú þegar til í kerfinu, t.d. er hægt að breyta ákveðnum upplýsingum um starfsmenn, flugvélar og fleira. Í þessum flokk er einnig hægt að breyta upplýsingum um flugferðir, þ.e.a.s. hætta við flugferð eða breyta tímanum á flugferðum. Það er ekki hægt að breyta öllum upplýsingum t.d. er ekki hægt að breyta kennitölu starfsmanns.
![yes](  https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Update_data_submenu_1.png)

Þegar yfirmaður vill breyta upplýsingum um t.d. starfsmann að þá þarf notandi að setja inn ssn hjá starfsmanni og þá getur hann skoðað það sem hann getur breytt.

![kukur](  https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Update_data_submenu_2.png)

Að því loknu er hægt að sjá optionin sem sá notandi má breyta

![kukur](  https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Update_data_submenu_3.png)

Gömlu upplýsingarnar sem notandi vill breyta og nýju upplýsingarnar sem hann vill setja inn kemur að neðan eins og sést á mynd hér að neðan

![kukur](  https://github.com/TheRobertSnow/HR_Dropouts/blob/master/diaryPictures/WireFrame/Update_data_submenu_4.png)
