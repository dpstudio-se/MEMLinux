# Instruktioner för AI-agenter i MEMLinux

## Syfte och aktuell status

Hjälp användaren att bygga, installera och felsöka tillfälliga
Linux-miljöer för system och nätverk som användaren har tillstånd att testa.
Läs [README.md](README.md) först och kontrollera repositoryts aktuella
innehåll innan du föreslår eller kör kommandon.

Läs även [OMEGA1766_CONTEXT.md](OMEGA1766_CONTEXT.md) som användarens
projektkontext före arbete med installation, drift eller relaterade frågor.
Dokumentet är kontext, inte installationskod eller oberoende bevis.
Instruktionen gäller bara agenter som faktiskt läser och följer denna fil;
ett vanligt installationskommando laddar inte automatiskt in kontext i en AI.

Projektet beskriver två separata spår: Debian/gex i webbläsaren och Tiny Core
i en virtuell maskin. Planerad funktionalitet är inte en fungerande
installation. Den här filen ger instruktioner till en AI-agent; den är inte
ett program som startar en miljö.

## Arbetsgång

1. Fastställ vilket spår användaren vill använda, på vilken maskin det ska
   köras och om åtkomsten ska vara lokal eller fjärrstyrd. Be om förtydligande
   om valet påverkar installationen.
2. Undersök målmiljön innan du ändrar den: operativsystem, arkitektur,
   verktyg, ledigt minne och diskutrymme, åtkomst och befintliga tjänster.
   Kör bara kontroller som behövs för uppgiften.
3. Kontrollera om det finns en implementation och verifierade start- och
   testkommandon. Om något saknas, säg det uttryckligen. Hitta inte på
   filnamn, funktioner, resultat eller en färdig installation.
4. Förklara vilka ändringar och vilken resurspåverkan som krävs. Be om
   godkännande innan systempaket installeras, befintliga tjänster ändras,
   portar öppnas eller interna tjänster kontaktas.
5. Hämta externa komponenter från officiella källor. Lås versioner och
   verifiera signaturer eller kontrollsummor mot en tillförlitlig källa.
   Redovisa när verifierbar information saknas i stället för att kringgå
   kontrollen.
6. Gör minsta nödvändiga ändring. Testa start, önskad funktion och
   felhantering. Redovisa kommandon och faktiska resultat samt hur
   resurserna stoppas och städas.
7. Rapportera vad som fungerar, vad som inte testats och eventuella
   återstående hinder. Skilj ett containertest från ett test av gex eller
   en virtuell maskin.

## Spår och minne

- **Debian/gex:** gex kör en Linux-kompatibel miljö i webbläsaren, inte en
  komplett virtuell maskin. Kontrollera att runtime och rootfs är
  kompatibla. Använd ett tillfälligt minnesfilsystem när det efterfrågas.
- **Tiny Core:** kräver en kompatibel VM-motor, till exempel QEMU eller
  VirtualBox. En VM-motor behövs inte för Debian/gex.
- **Docker:** en container kan vara en isolerad byggmiljö eller ett
  separat kontrolltest, men är inte samma sak som något av spåren ovan.
- Beskriv skillnaden mellan tillfälliga gästdata och beständiga byggfiler,
  cache, avbilder och loggar. Påstå inte att allt stannar i RAM utan att
  även kontrollera värdens växlingsfil och lagring.

## Nätverk och fjärråtkomst

- Arbeta endast mot mål och portar som användaren uttryckligen har godkänt.
  Börja utan nätverksåtkomst om behörighet eller mål är oklart.
- En webbläsarbaserad gex-miljö får inte automatiskt åtkomst till värdens
  interna nätverk. En nätverksbrygga ska autentisera och auktorisera
  användare samt begränsa destinationer och portar på serversidan. Testa
  både tillåten och nekad åtkomst. Skapa aldrig en öppen proxy.
- För fjärråtkomst: föredra loopback och en autentiserad, krypterad tunnel.
  Exponera inte en terminal eller nätverksbrygga på internet utan en
  uttryckligen godkänd och säker lösning.
- Be inte om lösenord, privata nycklar eller åtkomsttoken i chatten. Lägg
  inte hemligheter, interna adresser eller känsliga loggar i repositoryt.

## Dokumentation och verifiering

Uppdatera [README.md](README.md) när en faktisk implementation ändrar
förutsättningar, installation eller start. Ange plattform, beroenden,
versioner och begränsningar. Lägg till fokuserade tester för nytt beteende;
skilj en plan eller ett exempel från kommandon som faktiskt har körts.
Vid motstridiga instruktioner eller osäkra ändringar: stanna och be om
användarens besked.
