Mode d'emploi de la classe DataMnist

1) Créer une instance de la classe Data Mnist : 

DataMnist database ; 



2) Charger les images (train et test) 

data.loadImages(0) ;
data.loadLabels(0) ;
//Le 0 est important, si vous mettez un autre nombre entier à la place, le programme ne chargera que la base de test



3) Accéder à la base de donnée chargée via les accesseurs prévus à cet effets (et oui la base de donnée est privée, normal il ne faut pas que l'utilisateur puisse la modifier)

testImage(i) ; //Renvoie un Eigen::VectorXd contenant l'image aplatie numéro i de la base de test
testLabel(i) ; //Renvoie un entier, label de l'image aplatie numéro i de la base de test

trainImage(i) et trainLabel(i) fonctionnent de la même manière pour la base de training. 

Voilà ;)