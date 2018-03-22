11 //numarul de muchii ale grafului
0 //stare actuala
a //cu ce ma deplasez in urmatoarea stare
0 //urmatoarea stare
0
b
0
0
c
1
1
a
1
1
b
2
2
b
2
0
a
2
2
a
3
2
b
3
1
a
3
3
c
4
cuvantul introdus este aabcaaba.
Starea initiala este 0, iar starea finala este 4.
Pasul 1:Ma duc din 0 in 0 cu primul a (prima posibilitate gasita), cuvantul ramanand abcaaba(s-a sters prima litera, si anume a).
Pasul 2:Ma duc din 0 in 0 tot cu a, cuvantul ramanand acum bcaaba. Ma duc din 0 in 0 cu b, iar cuvantul devine caaba.
...
Dupa terminarea tuturor pasilor, vectorul global nu va contine nicio valoare de 1, ceea ce inseamna ca "aabcaaba" este un cuvant neacceptat.