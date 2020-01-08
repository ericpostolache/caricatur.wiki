# Documentul de Proiectare a Soluţiei Aplicaţiei Software (Software Design Document)
### Version 1.0
### 6 Noiembrie, 2019

### Caricatur App - Aplicație pentru crearea unei caricaturi

### Echipa:
* Postolache Eric, Project Manager, Developer, Tehnical Writer
* Cremenescu Raul, Developer, Designer
* Stefanescu Andreea, Developer, Tester
* Mormocea Daniela, Developer, Tester
* Labusca Teodora, Developer, Tester
* Bagrin Radu, Developer

**1. Scopul documentului**

Acest document are rolul de a descrie detaliat structura și componentele sistemului software, ale aplicației noastre: Caricatur App. Mai mult, documentul faciliteaza intelegerea proiectului, oferind o vedere mai largă de proiectare a acestuia.


**2. Obiective**

Obiectivul acestui proiect este realizarea unei aplicatii pentru mobil, Android, pentru a facilita obtinerea unei caricaturi dintr-o poza.

Aplicatia are doua moduri de a obtine fotografia de caricaturizat:

* Prin selectarea acesteia din Galeria
* Prin crearea unei poze noi folosind camera dispozitivului

Dupa selectarea fotografiei, se pot aplica filtre asupra ei si caricaturi asupra ei. La final, aceasta se poate salva in telefon.
    
**3. Conţinutul documentului**

Documentul este format din patru secţiuni esenţiale:
* Modelul datelor – prezintă principalele structuri de date folosite, precum şi schema bazei de date
* Modelul arhitectural şi modelul componentelor – prezintă şabloanele arhitecturale folosite, arhitectura sistemului şi descrie componentele arhitecturii
* Modelul interfeţei cu utilizatorul – prezintă interfaţa cu utilizatorul şi succesiunea ferestrelor acesteia
* Elemente de testare – prezintă componentele critice şi alternative de proiectare a acestora.


**4. Modelul datelor**

**4.1 Structuri de date globale**

Nu folosim structuri de date globale.

**4.2 Structuri de date de legătură**

Nu folosim structuri de date de legatura.

**4.3 Structuri de date temporare**

Structurile de date temporare folosite sunt Bitmap-uri pentru a pastra imaginile incarcate ce urmeaza a fi editate.

**4.4 Formatul fișierelor utilizate**

Aplicația folosește fișiere .Java ce implementează functionalitatile și .xml ce implementează designul aplicației.

**5. Modelul arhitectural și modelul componentelor**

**5.1 Arhitectura sistemului**

**5.1.1. Sabloane arhitecturale folosite**


Proiectul nostru a fost proiectat după modelul de arhitectural Android Model View Presenter.

* View - interfata pasiva in care se face legatura intre utilizator si logica din spate a aplicatiei. Este reprezentata prin View-uri.

* Model - Api-ul de la Google pentru detectia faciala.

* Presenter - utilizatorul care doreste obtinerea unei caricaturi


**5.1.2 Diagrama de arhitectura**

![](https://miro.medium.com/max/1200/1*oCd0RKoBxNJYQKSHtGkIOQ.png)

**5.2 Descrierea componentelor**

Componenta Front-End contine activități pentru fiecare acțiune/fereastra. Aplicația se axeaza pe interactiunea cu utilizatorul, deoarece toate datele necesare sunt setate de către acesta. Partea de back-end, baza de date doar stocheaza datele necesare pentru autentificare, formularele de grading, leader board etc. care devin disponibile de asemenea in componenta front-end.


**5.3 Restricțiile de implementare**

Modulele aplicației trebuie sa acopere următoarele restricții de implementare:
* Componenta Front-End va fi dezvoltată utilizând limbajul de programare Java.
* Respectarea în scrierea codului a “Android code style guidelines”.
* Interfața grafica va fi implementată folosind Android framework.

**5.4.1 Interacțiunea dintre componente**

![Untitled Diagram(1)](https://user-images.githubusercontent.com/48839945/68147485-ce905280-ff42-11e9-8731-75c62228dc24.png)


**5.4.2 Diagrama claselor**

![Untitled Diagram(3)](https://user-images.githubusercontent.com/48839945/68246889-644edf00-0022-11ea-9f65-8ea60f2f1f6c.png)



**6. Modelul interfeței cu utilizatorul**
    
**6.1 Succesiunea interfețelor**

In cadrul componentei front-end,  ferestrele aplicatiei sunt afisate respectand un flux stabilit.
Acest flux este descris in figura de mai jos.

![Untitled Diagram(2)](https://user-images.githubusercontent.com/48839945/68242453-39ac5880-0019-11ea-8a38-962bc10794ec.png)



**6.2 Ferestrele aplicației**

**6.2.1 Fereastra principala (Main)**

Din fereastra principala, aplicatia poate fifolosita de utilizatorii neînregistrați pentru a 
vizualiza leader-boardul (Leader board) împărțit pe runde (numarul de runde setat de catre admin). 

De asemenea cei care detin un cont in aplicatie (admin sau jury) se pot log (Log In).

![74634679_2338944242902006_3850617203690831872_n](https://user-images.githubusercontent.com/48839945/68154575-71030280-ff50-11e9-821e-66830a80f010.jpg)

**6.2.1.1 Fereastra de log-in (Auth)**

Din aceasta fereastra se pot conecta doua tipuri de utilizatori:
* admin: cu credentialele “admin/adminmps”
* jurat: cu credentialele “jury1/jury1mps” etc. in functie de numarul de jurati setati de admin in fereastra “Set Up Jury”.

![73388537_2474028722875416_1349589319811072000_n](https://user-images.githubusercontent.com/48839945/68154614-90019480-ff50-11e9-8138-698e1f1981af.jpg)

**6.2.1.2 Fereastra de Leader Board (LeaderBoard)**

In aceasta fereastra poate avea acces orice utilizator, nu neaparat logat.
In functie de numarul de runde setat de administrator, vor fi generate atatea liste:

![75264796_2578702008880711_5365468635894644736_n](https://user-images.githubusercontent.com/48839945/68291110-d0b4f700-0091-11ea-82cd-3da5a899d885.jpg)


**6.2.1.1.1 Fereastra pentru admin (AdminMenu)**

In aceasta pagina are acces doar organizatorul concursului.
Aici se afla toate setarile necesare bunei organizari ale concursului: inscriere participanti, setare numar de jurati, setare tip de concurs, setare numar de serii, setare ponderi categorii, start concurs (atunci cand toti juratii sunt logati), stop concurs (dupa ce toti juratii au votat) si vizualizarea tuturor participantilor dupa inscriere.

De asemenea doar un cont de administrator poate fi conectat. Daca se doreste conectarea de pe un alt dispozitiv, trebuie ca cel conectat in acel moment sa se delogheze.

![72657098_951409658579441_1666324857035423744_n](https://user-images.githubusercontent.com/48839945/68290063-fa6d1e80-008f-11ea-8c18-b42842c564d1.jpg)


**6.2.1.1.1.1 Fereastra pentru setare număr jurați (Jury)**

Aici organizatorul poate seta numarul de jurati din acest concurs.

De asemenea, dupa ce setat un numar, in baza de date se genereaza tot atatea intrari (conturi de jurat).

De exemplu, daca numarul setat este “2” conturile de jurat vor fi: jury1, jury2.

Daca nu se seteaza niciun numar, se va considera “0”, adica niciun jurat nu se va putea loga/vota.

![73422540_438604606859370_6273604024268750848_n](https://user-images.githubusercontent.com/48839945/68154728-d820b700-ff50-11e9-8b14-be0be91d8847.jpg)

**6.2.1.1.1.2 Fereastra pentru setare concurs(ContestSetUp)**

Aici sunt afisate numarul de runde: in functie de numarul de participanti inscrisi in concurs.

Se alege tipul de concurs si numarul de serii in care acestia vor intra in concurs in cursul unei runde.

Tot in aceasta fereastra se pot seta ponderile pentru criteriile de evaluare in cadrul acestui concurs: 0 - nu se ia in considerare la votare.

![74237641_465034857463517_6259320943022178304_n](https://user-images.githubusercontent.com/48839945/68290155-212b5500-0090-11ea-97c0-9713dad5b8c0.jpg)


**6.2.1.1.1.3 Fereastra pentru setare numar participanti și numele lor (Contestants)**

Se seteaza numarul de participanti din cadrul acestui concurs si numele fiecaruia.

![75534832_786764931752731_6144823939613851648_n](https://user-images.githubusercontent.com/48839945/68289970-d1e52480-008f-11ea-8406-7ebc927632a9.jpg)

**6.2.1.1.1.4 Fereastra pentru vizualizarea participantilor**

Aici admin-ul poate descalifica concurenti si de asemenea poate vedea lista participantilor.

![74417327_554485751977324_5092059246988623872_n](https://user-images.githubusercontent.com/48839945/68290726-19b87b80-0091-11ea-9e1f-756b00463acd.png)


**6.2.1.1.2 Fereastra pentru jurat - lista participantilor inscrisi (Grading)**

In aceasta fereastra au acces doar juratii inregistrati (un numar fix de jurati setat de catre administrator). Se pot loga doar juratii care nu sunt conectati simultan. 

Inainte ca juratul sa voteze, toti concurentii sunt colorati cu mov.

Dupa ce juratul si-a exprimat votul, numele devine verde.

Participantii descalificati sunt gri.

Dupa ce a votat tot participantii disponibili, pentru a se considera punctajele acordate, un jurat trebuie sa apese pe “submit” pentru a retine in baza de date punctajele (doar atunci cand toti a acordat note tutuoror participantilor promovati).

Butonul verde - votat
Butonul gri - descalificat
Butonul mov inchis - promovat, dar nevotat
Butonul mov dechis - nepromovat

![75412070_2447740558880745_7241562160977936384_n](https://user-images.githubusercontent.com/48839945/68154936-5715ef80-ff51-11e9-9654-c99fdb5cf3ac.jpg)


**6.2.1.1.2.1 Fereastra pentru formularul de votare**

In functie de criteriile de votare setate de catre administrator din fereastra "Set Up Contest", juratul acorda note unui participant. Pentru ca votul sa fie luat in considerare, trebuie la final sa apese "Done"

![75439289_2492365454178964_5349044968717549568_n](https://user-images.githubusercontent.com/48839945/68155108-b1af4b80-ff51-11e9-8448-14923deb9f5e.jpg)


**6.2.1.1.2 Fereastra pentru terminarea votului - submit**

Ajuns aici, juratul si-a exprimat votul pentru toti participantii si a fost deconectat.


“Return” inseamna intoarcerea la pagina principala.


![submit](https://user-images.githubusercontent.com/48839945/68148086-fe8c2580-ff43-11e9-8505-50db98b79a97.jpg)

**6.2.1.2.1 Fereastra pentru rundele**


![71522450_417542135849512_7330499809712799744_n](https://user-images.githubusercontent.com/48839945/68297409-863a7700-009f-11ea-844e-adc8fdebf6f5.jpg)


Aici este afisat leader boardul pt fiecare runda.

**7. Elemente de testare**
**7.1 Elemente critice**

Componenta critica a aplicatiei este interactiunea cu back-end-ul, FireBase. Fara server-ul
functional, aplicatia este nefunctionala, deoarece stocarea datelor este facuta de catre
server.

**7.2 Alternative**

Nu am gasit inca o alternativa.

