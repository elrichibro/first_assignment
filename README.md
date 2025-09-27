# first_assignment
Repositorio per il primo assegno di Computing methods
-- L'obiettivo: 
Scrivere un programma in Python che fornisca in output la frequenza di ogni lettera dell'alfabeto (senza distinzione di maiuscole o minuscole) di un libro.

-- Specifiche:
- il programma deve avere un opzione "--help" che fornisca la documentazione necessaria per l'utilizzo del programma
- il programma deve acettare in input la direzione del file(libbro) dal terminale
- il programma deve fornire in output il tempo totale di esecuzione
- il programma deve printare un istogramma delle occorrenze di ogni carattere

- opzioniali:

-- Struttura:
Il codice è stato suddiviso in 3 sezioni. La prima si incarica di fornire le informazioni tramite l'imput "--help" e dello spacchettamento del file in una lista.
Nella seconda parte del codice viene creato un dizionario dove le "keys" sono le lettere del alfabeto e i "values" corrispondono alle occorrenze nel libbro. L'impostazione iniziale stabilisce il valore "0"
per tutte le chiavi. Dopodiche si applica un loop su tutti gli elementi della lista dunque di ordine O(n) in modo da, tramite operazioni booleane, aumentare il contatore di uno degli elementi del dizionario.
Una volta finito il ciclo for o while, nella terza parte del codice viene creato e riempito l'istogramma con la frequenza di ogni lettera.

