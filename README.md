# Zealand Zoo eventsystem (Case 1) – backup

Dette repo er en kopi af gruppens kode med hele historikken (alle commits og branches) fra gruppens repo [LucasPKonrad/case-1-event-eksamen](https://github.com/LucasPKonrad/case-1-event-eksamen). Det er lavet 15/12-2026 af Emil (Emil28) til re-eksamen, med hjælp fra AI (Claude), så koden stadig findes, hvis gruppens repo eller database bliver lukket.

Kodeord i appsettings.json er erstattet med `SKRIV-KODEORD-HER` (database) og `SKRIV-APP-KODE-HER` (Gmail) i alle commits. Derfor har commits her andre ID'er end i gruppens repo. Ellers er filer, forfattere, datoer og beskeder de samme.

- **master**: gruppens kode. Gruppens sidste commit er fra 28/5-2026. Kun denne README er tilføjet.
- **azure-backup**: samme kode. Kun forbindelsen i appsettings.json er ændret, så den peger på en 1:1-kopi af databasen i Azure SQL på Emils egen studiekonto. Kodeordet til Azure er sat ind, og databasen tager imod forbindelser fra alle, så denne branch kan hentes og køres direkte. Test-login: admin@test.dk / 123456 (admin) og student@test.dk / 123456 (studerende).
- **Testing** og **LucasK-Testing**: gruppens andre branches.
