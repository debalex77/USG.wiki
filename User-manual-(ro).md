### 1. INTRODUCERE
**<u>USG - Evidența examinărilor ecografice</u>** - este o aplicație gratuită și deschisă, pentru evidența pacienților ce au trecut investigații ecografice, cu memorarea datelor de contact a pacienților, stocarea datelor investigațiilor ecografice, atașarea imaginelor, fișiere, link-uri etc. Stocarea datelor se efectuează cu ajutorul bazei de date [SQLite](https://ro.wikipedia.org/wiki/SQLite) sau [MySQL](https://ro.wikipedia.org/wiki/MySQL).   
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
     - Cod sursă.  
     - Manual online.  
     - Istoria versiunilor.  
     - Verifcarea versiunilor noi.  
     - Despre aplicația.  

### 4. CONFIGURAREA INIȚIALĂ  
* Setările inițiale:  
     - Limba aplicației (ro-RO sau ru-RU) – interfața în limba rusei este tradusă la      70-80 %
     - Tipul bazei de date
     - Unitatea de măsură – în dependență de unitatea de măsură ce folosește aparat de ultrasonografie  
![Picture](https://github.com/debalex77/USG/assets/148941267/7c51eb2b-9a37-4d72-923e-4b5a0c532a1a)
![Picture1](https://github.com/debalex77/USG/assets/148941267/257464ea-0f2f-4c9f-a76e-f8415bc6a781)  
![Picture2](https://github.com/debalex77/USG/assets/148941267/62247a38-48ec-4e09-9528-64564533fb6f)  

* Localizarea fișierelor aplicației (**se recomandă de nu modificat**)  
![Picture3](https://github.com/debalex77/USG/assets/148941267/b2e73c06-fe07-4621-8090-2ab07a081f8d)  

* Setările conectării ([SQLite](https://ro.wikipedia.org/wiki/SQLite) sau [MySQL/MariaDB](https://ro.wikipedia.org/wiki/MySQL))  
     - Baza de date [SQLite](https://ro.wikipedia.org/wiki/SQLite) – la dorință se schimbă denumirea bazei de date, alte setări nu sunt necesare.  
![Picture4](https://github.com/debalex77/USG/assets/148941267/a2d167a2-eae8-4cca-9897-400094cf83e8)

     - Baza de date [MySQL/MariaDB](https://ro.wikipedia.org/wiki/MySQL) - este nevoie de setări ce țin cont de specificul serverului (IP adresa serverului, denumirea bazei de date MySQL, port petru conectare etc) – de obicei setările se efectuiază cu ajutorul administratorului serverului.  
![Picture5](https://github.com/debalex77/USG/assets/148941267/bf89d9e7-e682-4d52-9334-78426f3f8aff)  

Setările complete, exemplu.  
![Picture6](https://github.com/debalex77/USG/assets/148941267/848df46e-3b0b-45f4-8fb9-eb02a63fa551)  

După validarea setărilor are loc crearea primului utilizator și administrator a aplicației  
![Picture7](https://github.com/debalex77/USG/assets/148941267/68e52f11-e276-422c-8198-9e4b75807bfa)  
![splash](https://github.com/debalex77/USG/assets/148941267/f18331bc-3636-4ecd-963b-0f946c0a25fb)

Prima lansare a aplicației este însoțită de completarea automată a catalogului **”Investigații”** din <u>Catalogul tarifelor unice (anexa nr.3)</u>, ce se prezintă prin mesaj și prezentarea ”Istoriei versiunilor”.  
![Picture8](https://github.com/debalex77/USG/assets/148941267/b0fdca6b-8028-43f0-b952-7e9e929ce961)
![Picture9](https://github.com/debalex77/USG/assets/148941267/43829f26-f0bc-4b1c-8852-d759edaa46d4)  

La aceasta etapă aplicația este configurată pentru lucru.











  

