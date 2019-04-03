# Objective:
Ce tutoriel a pour objectif de comprendre les bases de la pneumatiques, les différents éléments d’un système de saisie par ventouse.

# Requirement:

Un système pneumatique en robotique peut être une bonne solution pour déplacer des objets possédant une surface plane assez grande qui seraient plus compliqué à attraper avec une pince.

Notre problématique était de déplacer des palets de hoquets d’un point A à un point B. Les palets sont assez lourd et grand mais relativement fin. Dans notre cas, nous voulions nous pencher plus simplement sur un système pneumatique qui se voit souvent dans la compétition Eurobot pour saisir des éléments de jeu.

# Steps:

# Schema:
Ce schéma présente le montage global des éléments entre eux. Le montage suppose que la pompe est branchée en 12V continuellement, la solenoid est branchée en 12V grâce au montage ci-dessous et contrôlée par le microcontrôleur, et enfin en bout de montage est fixé la ventouse.

[Schema Pneumatique]

Ce schéma est utile pour contrôler n’importe quel élément à l’aide d’un microcontrôleur ne délivrant pas la tension nécessaire au bon fonctionnement de cet élément. Ici l’élément est une pompe, mais cela peut être aussi bien une solenoid. Ce schéma comprend un transistor, élément central du montage, qui doit répondre aux contraintes de puissance P = V x I imposées par l’élément à mettre en route. Une référence possible de transistor est le TIP120.

[Schema Electronique]

# Tips:
Il est nécessaire d’utiliser des filtres pour protéger son système (pompe, ventouse, etc). Il est conseillé de mettre des filtres sur toutes les entrées possibles de corps étrangers ou de poussière pouvant dégrader le matériel. Il est envisageable également d’inclure dans le système un filtre entre deux portions de tuyaux. 

Les matériels pneumatiques sont fragiles et donc il faut faire attention à la propreté des matériaux que nous aspirons. Si un corps étranger entre dans le système, il peut causer la dégradation voir la destruction des éléments du système.

Il préférable de toujours mettre une résistance entre le montage et la broche du microcontrôleur pour protéger ce dernier.

Il est important de vérifier les voltages ainsi que l’ampérage admis par les éléments utilisés dans leur datasheet respectives et ne pas dépasser les seuils conseillés. 

# References:
