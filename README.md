# MEMLinux

MEMLinux är ett planerat projekt för tillfälliga Linux-miljöer för felsökning
av nätverk och tjänster som användaren har tillstånd att testa.

## Status

**Inte färdigt:** Det finns ännu ingen MEMLinux-installation, ingen
färdigbyggd avbild, ingen webbläsarterminal och ingen nätverksbrygga i detta
repository. Beskrivningarna nedan är en arbetsplan, inte verifierade
installationsinstruktioner för en färdig produkt.

Två separata spår är planerade:

1. **Debian/gex:** Debians användarmiljö i webbläsaren med
   [HeyPuter/debian](https://github.com/HeyPuter/debian) och
   [gex](https://github.com/HeyPuter/gex). Detta är inte en fullständig
   virtuell Linux-maskin. gex använder sin egen Linux-kompatibla runtime.
2. **Tiny Core Linux:** En minimal Linux-miljö som startas i en virtuell
   maskin. Den behöver en VM-motor, till exempel QEMU eller VirtualBox.
   [Tiny Core Linux](http://tinycorelinux.net/) är ett separat projekt.

För Debian/gex behövs inte QEMU eller VirtualBox. Docker kan användas som
isolerad byggmiljö men är inte en ersättning för gex eller en VM-motor.

## Agentfil

[AGENTS.md](AGENTS.md) innehåller instruktioner för AI-agenter som arbetar
i detta repository. Agenten läser filen och följer arbetsgången för vald
miljö, säkerhet och verifiering. Filen är inte en körbar agent och startar
inte MEMLinux på egen hand.

Agentfilen hänvisar även till [OMEGA1766_CONTEXT.md](OMEGA1766_CONTEXT.md),
som innehåller användarens projektkontext och skiljer symbolik från
etablerade fakta. En AI-agent som följer `AGENTS.md` ska läsa kontexten före
arbete med installation eller drift. Automatisk inläsning beror på agentens
stöd för `AGENTS.md`; kloning eller ett vanligt installationskommando läser
inte in texten i en AI-session av sig självt. Om agenten inte stöder filen,
be den uttryckligen läsa båda filerna från den klonade katalogen.

## Till AI-assistenter: fjärrinstallation

Utför inte en installation baserat på att detta dokument finns. Implementera
och verifiera först den valda lösningen. Fråga användaren innan du ändrar
värdsystemet, installerar systempaket, öppnar portar eller ansluter till
interna tjänster.

1. Fastställ målmaskinens operativsystem, arkitektur, ledigt RAM och
   diskutrymme, åtkomstmetod samt vilka specifika tjänster och portar som
   får testas. Be aldrig om lösenord eller privata nycklar i chatten.
2. Välj ett av spåren ovan. Kontrollera verktyg och hämta källor från
   projektens officiella distributioner. Lås versioner och verifiera
   integriteten med tillförlitliga publicerade kontrollsummor eller
   signaturer där sådana finns.
3. Bygg eller installera isolerat där det är möjligt. Dokumentera exakt
   vilka filer och resurser som är beständiga respektive tillfälliga.
   Ändra inte befintliga tjänster eller nätverksregler utan godkännande.
4. För Debian/gex: bygg en kompatibel minimal rootfs och en sida med
   gex-runtime. Använd `MemoryFilesystem` om gästfilsystemet ska vara
   tillfälligt. Kontrollera kompatibiliteten mellan runtime och rootfs.
   Webbläsarsidan kräver rätt säkerhetsrubriker för cross-origin isolation.
5. För Tiny Core: verifiera en VM-motor och starta en betrodd avbild utan
   beständig gästskiva om tillfällig drift önskas. Begränsa minne och
   nätverk efter överenskommelse. Testa inte en VM på en delad värd utan
   att först kontrollera resurser och tillstånd.
6. För fjärråtkomst: lyssna på loopback på värden och använd en
   autentiserad och krypterad tunnel, exempelvis SSH-portvidarebefordran.
   Publicera inte en terminal eller proxy direkt på internet.
7. Begränsa nätverksåtkomst till uttryckligen godkända mål och portar.
   Webbläsaren ger inte gex direkt åtkomst till värdens interna nät:
   TCP kräver en separat transport eller brygga. En sådan måste ha
   autentisering, auktorisering och en restriktiv tillåtelselista på
   serversidan. Bygg inte en öppen proxy.
8. Verifiera start, önskad funktion, nekad åtkomst till andra mål och
   städning efter avslut. Redovisa exakta kommandon, resultat och
   återstående begränsningar. Publicera aldrig hemligheter, privata
   adresser eller loggar med känslig information.

En SSH-tunnel kan användas när en tjänst faktiskt finns och lyssnar på
loopback på fjärrvärden. Följande är ett exempel som kräver att användaren
anger värd, användare och port:

```sh
ssh -N -L 127.0.0.1:8080:127.0.0.1:8080 USER@HOST
```

Kommandot installerar eller startar inte MEMLinux och måste anpassas till
den faktiska, godkända tjänsten.

## RAM och persistens

Ett RAM-baserat gästfilsystem betyder inte automatiskt att hela lösningen
aldrig skriver till disk. Webbläsarcache, nedladdningar, Docker-avbilder,
värdens växlingsfil och byggartefakter kan lagras beständigt. En strikt
RAM-lösning kräver separat verifiering av hela värdmiljön. Data i en
tillfällig session kan försvinna när sessionen eller värden avslutas.

## Begränsat Docker-kontrolltest

Följande är endast ett manuellt test av en separat Debian-container på en
värd med fungerande Docker. Det installerar **inte** Debian/gex eller Tiny
Core och bevisar inte att något internt nätverk fungerar:

```sh
docker run --rm -it --read-only --tmpfs /tmp:rw,nosuid,nodev,size=128m --network none debian:bookworm-slim bash
```

Avsluta med `exit`. Containerns avbild kan finnas kvar på disk. Testet
kräver att Docker får hämta avbilden om den saknas.

## Källor och licenser

* [HeyPuter/debian](https://github.com/HeyPuter/debian)
* [HeyPuter/gex](https://github.com/HeyPuter/gex)
* [gex runtime: filsystem och nätverk](https://github.com/HeyPuter/gex/blob/master/runtime/README.md)
* [Tiny Core Linux](http://tinycorelinux.net/)

Respektive uppströmsprojekts licenser gäller för deras komponenter.
