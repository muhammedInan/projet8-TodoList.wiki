Ce fichier décrit comment contribuer à l'application ToDoList. Lorsque vous contribuez à ce référentiel, vous pouvez d’abord discuter du changement que vous souhaitez apporter via le problème.

Cloner le projet
Tout d'abord, vous devez cloner le projet sur votre machine locale.

Ensuite, exécutez la composer update commande pour installer les dépendances. 
Et courez php bin/console doctrine:database:create && php bin/console doctrine:schema:update --force pour installer la base de données.

Avant de commencer vos modifications, créez une nouvelle branche.

Faites vos changements
Vous pouvez maintenant apporter vos modifications au code ou ajouter une nouvelle fonctionnalité. 
Après le codage, effectuez des tests PHPUnit pour tester votre code et exécutez tous les tests avec la vendor/bin/phpunitcommande pour vous assurer que vos modifications fonctionnent et ne créent pas d'échec avec nos tests.

Si cela vous convient, vous pouvez soumettre une demande d'extraction et attendre qu'elle soit acceptée par le personnel.

Code de conduite
Utiliser un langage accueillant et inclusif 
Respecter les points de vue et les expériences différents Accepter 
gracieusement les critiques constructives 


Nous respectons certaines règles PSR, veuillez respecter PSR-1, PSR-2 et PSR-4. Vous pouvez utiliser vendor/bin/php pour le vérifier. 
Cette application est développée avec le framework Symfony, 