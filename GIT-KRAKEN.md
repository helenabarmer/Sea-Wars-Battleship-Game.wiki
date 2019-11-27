Så som jag förstår Git / Kraken:

När en task i Trello är lagt i "DONE"..:
* Gå in på Kraken
// Följande steg sker i LOCAL, ((( EJ remote! )))

* Välj MASTER (master)
* Pull
// Nu har du försäkrat om att DIN lokala MASTER version är uppdaterad med MASTER i remote.

* Välj DIN branch
* Merge "MASTER in to BRANCH" ((( Viktigt att det står "master to branch", INTE branch to master )))
// Nu har du lagt in info från MASTER till DIN branch.
// OM Merge från MASTER till DIN branch inte fungerar/finns som alternativ, prova vara Aktiv i Master.

* Lös konflikter om det uppstår.
* Pull ((( Aktiv i DIN branch )))
// Försäkran om att allt är i ordning.

* Push ((( Aktiv i DIN branch )))
// Nu pushar du innehåll från DIN branch till MASTER som ligger LOKALT på din dator

* Välj MASTER
* Merge DIN branch in till MASTER
* Pull ((( Aktiv i MASTER )))
// Försäkra om att du är uppdaterad med senaste versionen.
* Lös eventuella konflikter

* Push ((( Aktiv i MASTER )))

// Se nu om Kraken är uppdaterad med det som nyss gjordes.
// Se om IntelliJ har ändrat något oväntat eller om det är som det ska vara.
// Hoppas detta hjälper, fortfarande krångligt.
// KOM IHÅG !!! Hellre 50 PULL för mycket än 1 PULL för lite !!!
// Detta läggs även in på WIKI (GitHub.com) i Sea Wars repo.