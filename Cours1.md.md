# Représentation des nombres

## Rappels sur la représentation des nombres (binaire, hexadécimal)

Convention d'écriture : 1 201 357 en France, 1,201,357 aux USA

préfixe : 0b pour binaire et 0x pour de l'hexadécimal.

**exercices :**

0b 1100 1100 = 204          

0b 1111 = 15

0b 1000 = 8

0b 1111 0001 = 241

0x0F = 15

0x0FF = 255

0xF001 = 61441

0xA015 = 40981

**exercices:** 
* conversion en binaire

17 = 0b 1 0001

11 = 0b 1011

51 = 0b 11 0011

64 = 0b 100 0000

* décimale vers binaire

17 = 0x11

11 = 0xB

51 = 0x33

64 = 0x40


Méthode par division permet de faire un algo qui convertit un entier vers la base 2.

**Opérateurs de décalage : >>, <<.** 

ex : 

0b1101 >> 2 = 0b0011 (division par 2²)

0b1001 >> 3 = OB0001 (division par 2³) 

## Rappels sur l'algèbre de Boole

**^ = et / v = ou**

vrai ^ faux v vrai = vrai

vrai v non faux = vrai 

non(vrai ^ faux) v vrai = vrai

P = vrai

Q = faux

P ^ Q = faux

P v Q = vrai

**Table de vérité de XoR**

|  a | b  | a XoR b |
|---|---|---|
|  vrai |  vrai | faux  |
|  vrai |  faux | vrai  |
|  faux |  vrai | vrai  |
|  faux |  faux | faux  |

**Table de vérité de EQV (équivalence)**

Si a = b alors a EQV b est vrai

|  a | b  | a EQV b |
|---|---|---|
|  vrai |  vrai | vrai  |
|  vrai |  faux | faux  |
|  faux |  vrai | faux  |
|  faux |  faux | vrai  |

**Table de vérité de IMP (implique)**

a IMP b = non a . b

|  a | b  | a IMP b |
|---|---|---|
|  vrai |  vrai | vrai  |
|  vrai |  faux | faux  |
|  faux |  vrai | vrai  |
|  faux |  faux | vrai  |

**Table de vérité de IMP (implique)**

a INH b = a et non b

|  a | b  | a INH b |
|---|---|---|
|  vrai |  vrai | faux  |
|  vrai |  faux | vrai  |
|  faux |  vrai | faux  |
|  faux |  faux | faux  |