# Percorso C++ per studiare in autonomia

Il percorso parte dalle basi e usa **C++17**. Ogni file `.cpp` è un programma indipendente con il proprio `main`: compila un file alla volta.

## Come studiare

1. Leggi `teoria.md` nella cartella del modulo.
2. Leggi `esempio.cpp`, prevedi cosa farà e poi eseguilo.
3. Completa i TODO di `esercizio.cpp`: contiene consegna, suggerimenti e casi di prova. Lo scheletro compila ma non svolge ancora l'esercizio.
4. Confronta l'output con quello atteso e prova i casi limite.
5. Solo dopo apri `soluzioni/esercizio.cpp`. Se ti blocchi, leggi una parte, chiudi la soluzione e riprova.
6. Passa al modulo successivo quando sai spiegare il tuo codice e modificarlo senza copiare.

## Ordine consigliato

1. [Variabili, tipi e input/output](01_variabili_input_output/teoria.md)
2. [Condizioni e operatori](02_condizioni/teoria.md)
3. [Cicli e accumulatori](03_cicli/teoria.md)
4. [Funzioni, valore e riferimento](04_funzioni_riferimenti/teoria.md)
5. [Sequenze con std::vector](05_vector/teoria.md)
6. [Stringhe e lettura di righe](06_stringhe/teoria.md)
7. [Struct e dati composti](07_struct/teoria.md)
8. [Classi e incapsulamento](08_classi/teoria.md)

## Compilazione ed esecuzione

Installa un compilatore che supporti C++17, per esempio GCC/g++ o Clang. Un editor da solo non è un compilatore. Apri un terminale nella radice del repository.

Su Linux/macOS (con g++ disponibile):

```sh
g++ -std=c++17 -Wall -Wextra -Wpedantic esercizi/01_variabili_input_output/esempio.cpp -o /tmp/cpp-esempio
/tmp/cpp-esempio
```

Su Windows PowerShell, con MinGW/g++ installato e presente nel PATH:

```powershell
g++ -std=c++17 -Wall -Wextra -Wpedantic esercizi/01_variabili_input_output/esempio.cpp -o esempio.exe
.\esempio.exe
```

Per allenarti sostituisci `esempio.cpp` con `esercizio.cpp` e poi cambia il nome della cartella. Digita i valori di input separati da spazi oppure Invio. Per le stringhe scrivi una riga intera. Per la classe Salvadanaio non serve input.

Leggi il primo messaggio del compilatore e correggilo prima degli altri. Gli avvisi spesso segnalano errori: non ignorarli. Se i dati non rispettano la consegna, le soluzioni terminano con codice 1; i messaggi di errore possono variare e non fanno parte dell'output atteso.

### Errore «multiple definition of `main`» (Troubleshooting)

Se apri gli esercizi in un IDE e compili più file insieme, oppure esegui un comando come `g++ *.cpp`, la compilazione fallisce con un errore del linker simile a questo (i nomi dei file temporanei cambiano):

```text
/usr/bin/ld: /tmp/ccF25N2s.o: in function `main':
esempio.cpp:(.text+0x0): multiple definition of `main'; /tmp/ccJ6HZrd.o:esempio.cpp:(.text+0x0): first defined here
collect2: error: ld returned 1 exit status
```

Un programma C++ può avere un solo `main()`, e ogni esempio, esercizio e soluzione di questo percorso ne ha uno proprio. Il compilatore accetta ogni file da solo, ma quando il linker li unisce in un unico programma trova più funzioni `main` e si ferma. Poiché gli esempi hanno lo stesso nome, come `esempio.cpp`, il messaggio potrebbe non indicare quali due file sono in conflitto.

Per risolvere, compila un file alla volta con i comandi della sezione [Compilazione ed esecuzione](#compilazione-ed-esecuzione) (Linux/macOS o PowerShell). In un IDE, tieni un solo file sorgente per progetto, oppure escludi gli altri file dalla compilazione.

**English:** If you open the exercises in an IDE and build several files together, or run a command such as `g++ *.cpp`, the build fails with a linker error like the one above. A C++ program can have only one `main()`, and every example, exercise and solution in this course has its own. The compiler accepts each file on its own, but when the linker combines them into one program it finds several `main` functions and stops. Because the examples share file names such as `esempio.cpp`, the message may not even tell you which two files clash.

To fix it, build one file at a time with the commands in [Compilazione ed esecuzione](#compilazione-ed-esecuzione) (Linux/macOS or PowerShell). In an IDE, keep one source file per project, or exclude the other files from the build.

## Piccole sfide dopo gli esercizi

- Rettangolo: calcola anche il costo di una recinzione dato il prezzo al metro.
- Voti: conta quanti voti sono sufficienti usando un ciclo.
- Vector: calcola quanti elementi superano la media.
- Stringhe: conta separatamente ciascuna vocale.
- Studenti: calcola la media della classe.
- Salvadanaio: aggiungi un menu ripetuto con deposito, prelievo e uscita.
