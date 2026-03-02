Echipa tema 3 SD:
tudor_vasile.stafi
roberto_giulio.pal

TASK1 - Retea de prieteni (Stafi Tudor Vasile)
    Principiul pe care functioneaza acest cod este construirea si 
utilizarea unei matrice de adiacenta pentru a reprezenta graful.
1. <ADD_EDGE>
    Aceasta functie marcheaza in matricea plina de zero-uri cu 1 elementul
al caror indecsi reprezinta id-urile extrase pe baza numelor din input.

2. <REMOVE_EDGE>
    Opus functiei de mai sus, marcheaza cu 0 elementul matrix[id1][id2].

3. <FIND_DISTANCE>
    Functia aplica algoritmul DFS pentru aflarea distantelor de la un
nod primit prin src, la toate celelalte noduri, ulterior returnandu-se
doar elementul din vectorul de distante al carui index corespunde cu
dest, primit de asemenea ca parametru.

4. <SUGGESTIONS>
    Functia incepe prin a verifica daca persoana are macar o sugestie ( daca
un prieten de-ai lui are macar un prieten cu care acesta nu este prieten ),
afisandu-se mesajul corespunzator in cazul in care nu este indeplinita
aceasta conditie. In caz afirmativ, se marcheaza intr-un vector la index-ul
care corespunde si cu id-ul persoanelor considerate sugestii si se vor afisa.

5. <COMMON>
    Ideea este simpla, se verifica in acelasi timp toti indecsii posibili in
acelasi timp daca sunt prieteni atat cu id-ul extras din primul nume, cat si
cu cel extras din al doilea, afisandu-se mesaje corespunzatoare atat in caz
afirmativ, cat si in caz negativ.

6. <NUMBER_FRIENDS>
    Se returneaza valoarea pe care o va avea o variabila, initializata cu 0,
valoare care creste cu 1 in momentul in care se gaseste o legatura intre
id-ul primit ca parametru si toate id-urile posibile.

7. <POPULAR>
    Folosind apeluri utile ale functiei <NUMBER_FRIENDS>, comparam si salvam
numele persoanei care are cei mai multi prieteni.

TASK2 - Postari si repostari (Pal Roberto Giulio)
    In cadrul acestui task vom simula un sistem de postari si repostari
reprezentat in cadrul memoriei prin intermediul unui arbore generic. Pentru
fiecare postare noua(cazul CREATE()), vom aloca un nou arbore ce va avea ca
radacina un nod ce contine informatii despre postarea nou adaugata(vezi struct
tree_node_t din fisierul posts.h pentru mai multe detalii). In cazul unui
repost, vom cauta in vectorul cu toti arborii de postari pe cea pe care am dori
sa o redistribuim. Aceasta repostare va reprezenta, in cadrul arborelui, un fiu
al postarii originale(sau un fiu al unui repost, depinde de caz).
    Acum ca am stabilit cum va arata reprezentare in memorie a unei postari,
restul taskurilor nu consta decat in parcurgerea vectorului de arbori sau a
unui arbore, in functie de fiecare cerinta(pentru explicatii detaliate ale
fiecarei functii folosite, vezi fisierul posts.h). Aici voi alege sa prezint
mai amanuntit doar get_common_repost, pentru ca el nu foloseste algoritmul
clasic de LCA. Am optat pentru salvarea fiecarei rute de la radacina catre
repostul pe care il cautam intr-un vector. Cel mai recent common_repost
va fi cea mai mare valoare comuna a celor 2 vectori. Restul taskurilor
presupun, in mare, parcurgeri de arbori si verificari a datelor.

TASK3 - Social media (Stafi Tudor Vasile + Pal Roberto Giulio)

<FEED> - Parcurge vectorul de postari de la final catre inceput si afiseaza
cele mai recente k postari sau repostari ale unui utilizator si ale prietenilor
sai.

<View Profile> - Afiseaza toate postarile si repostarile unui utilizator

<Friends that reposted> - Parcurge vectorul de postari si cauta toata repostarile
prietenilor utilizatorului.

<CLICA> - FUNCTIILE <BRON_KERBOSCH> SI <COMMON_GROUPS>
    Ideea principala a algoritmului este bazata pe algoritmul BRON-KERBOSCH,
care gaseste cea mai mare clica. In cazul de fata este modificat pentru a
gasi cea mai mare clica dar care contine un anumit id pe care il primim in
input.
