## Objective
Comprendre comment fonctionne les capteurs infrarouge Sharp.

## Fonctionnement
![Image Sharp](https://www.bananarobotics.com/shop/image/cache/data/sku/BR/0/1/0/1/7/BR010173-Sharp-GP2Y0A21YK0F-IR-Distance-Sensor/Sharp-GP2Y0A21YK0F-IR-Distance-Sensor-600x600.jpg)

Composé d’un émetteur infrarouge et d’un récepteur, il fonctionne avec une alimentation de 5V.

Dans notre cas nous utilisons un capteur CP2Y0A21 qui détecte les obstacles entre 10 et 80 cm.

Ici la datasheet de notre capteur :

http://www.robotshop.com/ca/content/PDF/datasheet-gp2y0a21yk0f.pdf

On peut l’utiliser avec une carte arduino, branchement ci-dessous:

![Montage Sharp](http://wiki.t-o-f.info/uploads/Arduino/gp2d12_circuit.jpg)

Voici le code arduino :

    unsigned int analogval , val , z , sharp = 0;

    void setup()
    {
        Serial.begin(9600);
    }

    void loop() {

        if(millis()%10 == 0) //on récupère des valeurs toute les 10 milliseconde
        {
            analogval = analogRead(sharp); //on récupère la valeure
            z++; //on incrémente un compteur pour faire une moyenne de toute les valeure afin d’être le plus précis possible
        }
        if(millis()%100 == 0) //on affiche les valeurs toutes les 100 millisecondes
        {
             val = 10799*pow(analogval/z,-1.15); //on fait une moyenne de toute nos valeurs et on les convertit  en cm
             Serial.println(val); //on affiche les valeurs sur la console
        }

    }

Pour convertir nos valeurs en cm , nous avons réalisé plusieurs tests, pour plusieurs longueurs nous avons récupéré les valeurs du capteur et fait une courbe sur excel. L’équation de la courbe obtenue nous a permis de convertir les valeurs du capteur en cm.

L'équation trouvé est : -10799x ^-1,15.