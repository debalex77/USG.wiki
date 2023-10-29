### 1. INTRODUCERE
USG - Evidența examinărilor ecografice - este o aplicație gratuită și deschisă, pentru evidența pacienților ce au trecut investigații ecografice, cu memorarea datelor de contact a pacienților, stocarea datelor investigațiilor ecografice, atașarea imaginelor, fișiere, link-uri etc. Stocarea datelor se efectuează cu ajutorul bazei de date [SQLite](https://ro.wikipedia.org/wiki/SQLite) sau [MySQL](https://ro.wikipedia.org/wiki/MySQL).   
    - [SQLite](https://ro.wikipedia.org/wiki/SQLite) necesită zero-configurare și este folosită pentru uz personal.  
    - [MySQL](https://ro.wikipedia.org/wiki/MySQL) necesită să fie instalată pe server specializat, configurare de un administrator al serverului și este folosită în centre medicale ce au secția de ultrasonografie cu mai mulți medici din domeniul ecografiei.  
  
<u>Scopul creării aplicații:</u>
* Formarea bazei de date independente a pacienților deserviți (din domeniul ecografiei)
* Stocarea datelor investigațiilor ecografice
* Atașarea imaginelor (în caz de formațiuni de volum, calculi etc.)
* Formarea istoriei pacienților ce au trecut investigațiile ecografice
* Generarea șabloanelor de tipar unice a investigațiilor efectuate.
* Generarea rapoartelor atât statistice din domeniul ecografiei, cât și financiare (în caz de contract comercial)  

Aplicația se află în dezvoltare activă.  

### 2. INSTALARE  
<u>**_USG - Evidența examinărilor ecografice_**</u> - disponibilă pentru sisteme de operare:  
* Linux(64bit) – testat Ubuntu, Debian  
* Windows(64bit) – testat Windows 7, Windows 8.1, Windows 10, Windows 11  
Testarea aplicației a fost efectuată cu 3200 de pacienți, 3500 de documente și 250 de imagini atașați la documente.  

### 3. STRUCTURA APLICAȚIEI
* Cataloage:  
     - Centre medicale - *persoane juridice*
     - Doctori - *lista cu doctori*  
     - As.medicale - *lista asistentelor medicale*  
     - Pacienți - *lista pacienților*  
     - Utilizatori - *lista utilizatorilor*  
     - Investigații - *clasificatorul investigațiilor* 
     - Tipul prețurilor - *tipul prețurilor*

* Documente: 
     - Programarea pacienților - documentul pentru programarea pacienților.  
     - Formarea prețurilor - documentul pentru formarea prețurilor (comerciale, reducere, asigurate etc.)  
     - Comanda ecografică - documentul pentru comenzi investigațiilor ecografice.  
     - Raport ecografic - raport ecografic cu atașarea imaginelor.  
 
* Generatorul de rapoarte ([LimeReport](https://limereport.ru/ru/index.php)):  
       Biblioteca [LimeReport](https://limereport.ru/ru/index.php)- formează rapoarte sau formulare de tipar generate pe baza șablonului. Designer de rapoarte, care face parte din această bibliotecă, va forma rapid și intuitiv un formular de imprimare, care poate fi salvat în format XML și utilizat în viitor pentru a genera paginile de raport. Paginile obținute în acest fel pot fi prezentate prin previzualizarea, imprimate sau exportate în PDF.

* Asistență:  


  

