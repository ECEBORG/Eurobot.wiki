![](https://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwiHj_Sk4MLhAhVFVhoKHRw3ArwQjRx6BAgBEAU&url=https%3A%2F%2Fopenclassrooms.com%2Ffr%2Fcourses%2F2778161-programmez-vos-premiers-montages-avec-arduino%2F3285333-le-moteur-a-courant-continu-partie-1-transistors-et-sorties-pwm&psig=AOvVaw0jVsIN1oIv9g2o1tMkeYB3&ust=1554890152085180)# Objective:
Ce tutoriel a pour objectif de comprendre les bases de la pneumatiques, les différents éléments d’un système de saisie par ventouse.

# Requirement:

Un système pneumatique en robotique peut être une bonne solution pour déplacer des objets possédant une surface plane assez grande qui seraient plus compliqué à attraper avec une pince.

Notre problématique était de déplacer des palets de hoquets d’un point A à un point B. Les palets sont assez lourd et grand mais relativement fin. Dans notre cas, nous voulions nous pencher plus simplement sur un système pneumatique qui se voit souvent dans la compétition Eurobot pour saisir des éléments de jeu.

# Components:
Ventouse :

La ventouse est l’élément principal de notre système. C’est elle qui va être en contact direct avec la surface de l’objet à déplacer. Il existe différents type de ventouse (à soufflets, …). Il est important que celle-ci possède un filtre à son entrée pour protéger le système. La surface d’adhésion doit être la plus grande possible pour ainsi avoir une bonne prise et un maintien correct de l’objet. Il est important que la ventouse soit propre pour garantir une étanchéité parfaite et donc un maintien optimal.

Pompe :

La pompe est le second élément le plus important du système. Elle a pour but de dépressuriser le système pneumatique afin de créer un vide et donc la succion de la ventouse sur l’objet à soulever. Il est important de connaître le voltage de la pompe, si c’est une pompe à vide (capable d’aspirer l’air résiduel du système).

Electrovannes :

Les électrovannes ne sont pas nécessaires au système. En effet, nous avons décidé de les écarter de notre projet car c’était une source de plus à alimenter et à contrôler, donc une source d’erreur possible en plus.
Elle peuvent être utilise pour remplir le système d’air et donc arrêter net la succion de la ventouse sur l’objet. Il est intéressant de contrôler celle-ci avec le microcontrôleur en permanence.

Connexions et tuyaux :

Nous utilisons des tuyaux pneumatiques de la marque Parker de diamètre 3mm. Il est important pour le système qu’il n’y ait aucune fuite pour assurer une étanchéité maximale et un maintien de l’objet correct. Il faut utiliser des raccords pour relier les différents éléments et vérifier les diamètres extérieurs et intérieurs des différents éléments. Pour solidifier l’étanchéité, il est possible de chauffer les tubes en plastiques pour qu’ils collent au raccord. Il est aussi possible d’apposer des colliers de serrage pour renforcer l’imbrication des éléments.


# Schema:
Ce schéma présente le montage global des éléments entre eux. Le montage suppose que la pompe est branchée en 12V continuellement, la solenoid est branchée en 12V grâce au montage ci-dessous et contrôlée par le microcontrôleur, et enfin en bout de montage est fixé la ventouse.

[Schema Pneumatique]

Ce schéma est utile pour contrôler n’importe quel élément à l’aide d’un microcontrôleur ne délivrant pas la tension nécessaire au bon fonctionnement de cet élément. Ici l’élément est une pompe, mais cela peut être aussi bien une solenoid. Ce schéma comprend un transistor, élément central du montage, qui doit répondre aux contraintes de puissance P = V x I imposées par l’élément à mettre en route. Une référence possible de transistor est le TIP120.

[Schema Electronique]
![[Schema Electronique]](https://s3-eu-west-1.amazonaws.com/sdz-upload/prod/upload/moteurNPNBatt.pnghttps://www.google.com/url?sa=i&source=images&cd=&cad=rja&uact=8&ved=2ahUKEwiHj_Sk4MLhAhVFVhoKHRw3ArwQjRx6BAgBEAU&url=https%3A%2F%2Fopenclassrooms.com%2Ffr%2Fcourses%2F2778161-programmez-vos-premiers-montages-avec-arduino%2F3285333-le-moteur-a-courant-continu-partie-1-transistors-et-sorties-pwm&psig=AOvVaw0jVsIN1oIv9g2o1tMkeYB3&ust=1554890152085180)

# Tips:
Il est nécessaire d’utiliser des filtres pour protéger son système (pompe, ventouse, etc). Il est conseillé de mettre des filtres sur toutes les entrées possibles de corps étrangers ou de poussière pouvant dégrader le matériel. Il est envisageable également d’inclure dans le système un filtre entre deux portions de tuyaux. 

Les matériels pneumatiques sont fragiles et donc il faut faire attention à la propreté des matériaux que nous aspirons. Si un corps étranger entre dans le système, il peut causer la dégradation voir la destruction des éléments du système.

Il préférable de toujours mettre une résistance entre le montage et la broche du microcontrôleur pour protéger ce dernier.

Il est important de vérifier les voltages ainsi que l’ampérage admis par les éléments utilisés dans leur datasheet respectives et ne pas dépasser les seuils conseillés. 

# References:
[Pompe](http://ph.parker.com/us/12051/en/cts-micro-diaphragm-pump/e129-12-120)

[Ventouse](https://www.piab.com/Products/suction-cups/shape/flat-concave/fc---flat-concave-20-150-mm/0103706/#specs)

[Tuyau](https://www.orexad.com/fr/tube-polyurethane-flexible-25m-ur25/p-G1619008569)