# Hurrican | Campagna 6809E

## Riferimento e adattamento

Il riferimento e Hurrican-master.zip in reference/hurrican. I file
Hurrican/src/Player.cpp, Tileengine.cpp, Projectiles.cpp e GegnerClass.cpp
hanno guidato la fisica, la griglia, il tiro e gli stati degli attori.
Tra le mappe in data/levels, jungle.map misura 650x256, cave.map 440x320,
spinnenfabrik.map 650x350 ed endboss.map 400x600. I cinque mondi sono
percorsi ridisegnati per il PC128 con il primo livello della precedente
edizione Jungle. Nessun codice SDL, OpenGL o C++ viene compilato.

Ogni settore usa 20x25 celle di 8x8, comprese due righe HUD. Il giocatore
avanza verso destra senza ritorno al settore precedente. La commutazione
e sincronizzata al VBL. La frequenza di aggiornamento dipende da quanti
attori e colpi sono in scena. Il timer conta 25 aggiornamenti per unita.

Il salto usa quota e velocita verticale 8.8. Impulso -4.5, gravita 48/256
o 132/256 rilasciando il tasto in salita, velocita terminale 4.5. Le pose
sono allineate a due pixel in X. Gli attori hanno hitbox rettangolari.
Il raggio usa otto direzioni con un massimo di 32 campioni. Gli avversari
condividono un colpo ostile in volo, oltre ai raggi ambientali.

## Organizzazione

- tools/assets.py genera la grafica comune e la prima missione.
- tools/worlds.py importa il generatore comune e produce per ogni nuovo
  mondo rock (tile), back (fondale), foes (sprite), layout (segmenti),
  actors (posizioni e avversari), pal (RGB444). I file stageN_S sono
  matrici diagnostiche. La cassetta contiene i segmenti compressi.
- tools/pack.py usa sequenze letterali o copie da una distanza precedente
  con fine flusso a zero. Il codice in src/campaign.asm trasferisce i dati
  su banco 4 prima di usare la finestra del caricatore come memoria video.
  I dati attivi sono decompressi solo al cambio di mondo.
- src/map.asm sovrappone al fondale le superfici. I valori 1-4 indicano
  solidi e punte. Dal secondo mondo 9 indica tetto, 15 ingresso riservato
  alla sfera e 16 segreto. La sfera deve attraversare il rombo con Giu
  premuto nel secondo settore. La ricompensa e unica per mondo.
- src/campaign.asm gestisce selettore, riepiloghi, ambiente e comportamenti.
  A 24, 16 e 8 punti vita The Machine adotta rispettivamente un movimento
  verticale, un'orbita e una traiettoria laterale accelerata.
- src/video.asm disegna su pagine alternate e ripristina le regioni in
  ordine inverso. Il limite conservativo e 997 byte su 1024 con quattro
  blocchi da 16 righe, protagonista e tutti i proiettili. I settori con
  raggi ambientali aggiungono fino a 128 byte e usano al massimo tre
  blocchi da 16 righe, restando sotto i 1024 byte.
- src/audio.asm realizza tema ed effetti tramite DAC a 6 bit.

## Memoria

| Finestra | Uso |
|---|---|
| $0000-$1FFF | Due piani della pagina 0 via $A7C0. Sprite del giocatore e dati attivi a $1B00 |
| $2000-$207F | Cache HUD delle due pagine |
| $2080-$20DE | Cinque record da 19 byte degli attori |
| $20DF-$20FE | Palette attiva |
| $21F0 | Stack discendente |
| $2200-$23F3 | Mappa di collisione e grafica |
| $2400-$2FFF | Nemici, boss, esplosioni e premi |
| $3000-$37FF | Due buffer da 1024 byte. Logo temporaneo durante i menu |
| $3800-$5894 | Motore, stato e dati comuni |
| $5E00-$5FFF | Segmenti della mappa attiva |
| $6000-$9FFF | Finestra $A7E5. Pagine 2 e 3 per il video, 4 per l'archivio |

Il registro $A7DC riceve $7B. Il cambio pagina tramite $A7DD attende
il fronte di discesa del bit 7 di $A7E7. Archivio compresso di 13432 byte
su un limite di caricamento di 16128. Il BIN parte a $3800. Il convertitore
verifica header, checksum, indirizzi e payload della cassetta.

## Collaudo

Dopo la build, per i soli test servono Pillow e il core libretro Theodore
Windows x64 esterno. Dalla root eseguire le prove seguenti e ripeterle
con MO6. Per --direct variare l'ultimo numero da 1 a 5.

    python tools/test.py PC128 percorso/theodore_libretro.dll
    python tools/test.py PC128 percorso/theodore_libretro.dll --loss
    python tools/test.py PC128 percorso/theodore_libretro.dll --direct 5

La prova usa comandi emulati e osserva la RAM senza scriverla. Verifica
la conservazione dei progressi tra i mondi, l'importo dei bonus, i quattro
segreti, le tre fasi finali e il ripristino dei fondali tramite copia
privata della pagina visualizzata. Vedi QA.txt per gli esiti. La verifica
non copre DCMOTO direttamente, la resa del DAC analogico o macchine fisiche.
