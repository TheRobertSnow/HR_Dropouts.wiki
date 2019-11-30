# Class diagram

## Að finna klasana
Til þessa að finna klasana var skoðað lýsinguna á verkefninu í pdf skjalinu _T-113-VLN1-2019.pdf_ sem gefið var á _canvas_. Úr lýsingunni fundum við sex klasa: Starfsmenn, Flugferð, Áfangastaður, Vinnuferð, Flugvélar og Flugmenn. Við notuðum enga hefðbundna aðferð til þess að finna eiginleika hvers og eins klasa. Skoðað var lýsingu verkefnis vel og vandlega og út frá því var fengið eiginleikana sem eru á mynd 1.1.
**Þetta er útlitið á fyrstu samantekt okkar á klösum.**  
__Mynd[1.1]__
![something](https://i.imgur.com/0MKlDmm.jpg "First conclusion")

## Uppfærsla á starfsmanna klasa
Við uppfærðum starfsmanna klasann þannig að við færum eiginleika klasans "flugmenn" yfir í "starfsmenn". Þá er engin þörf fyrir klasann flugmenn þannig að við losuðum okkur við hann. Hægt er að sjá breytinguna á mynd 1.2.  
__Mynd[1.2]__  
<img src="https://i.imgur.com/xpdUJYt.jpg" width="200"/>
 
## Teiknað upp tengingar í klasarit

__Mynd[1.3]__  
<img src="https://i.imgur.com/Jly70Ru.jpg"/>

## Endurbætt klasarit
Á mynd 1.4 er loka klasarit fyrstu uppfærslu (útgáfa 1.0).  
Við hönnun klasaritsins notuðum við þriggja laga hönnun þar sem að klasar eru flokkaðir eftir því hvort að þeir sjá um að vinna með gögn, skrifa gögn eða notendaviðmót. Þessi lög eru tengd saman í gegnum API. IO klasar sjá um allt sem tengist gögnum í skjölum. LL klasar eru fyrir “data crunching” og svo UI klasar sem sjá um það sem tengist notendaviðmóti (rauðir klasar).  
Það tók okkur u.þ.b. þrjá daga að hanna klasaritið. Fyrsta daginn komum við með hönnun sem kom fljótt í ljós að myndi ekki ganga upp samkvæmt upplýsingum frá Gylfa. En eftir að fá ágætar ráðleggingar frá Gylfa enduðum við með skárra klasarit. Mestu vandræðin sem við lentum í var tengingin milli klasana og hvaða functions ættu heima í hverjum klasa fyrir sig.  

__Mynd[1.4]__  
<img src="https://raw.githubusercontent.com/TheRobertSnow/HR_Dropouts/master/diaryPictures/Untitled%20Diagram%20(3).png"/>

