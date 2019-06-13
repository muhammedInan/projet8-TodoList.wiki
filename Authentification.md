Le système de sécurité est configuré dans app / config / security.yml. Les pages sont limitées aux utilisateurs authentifiés uniquement:

# app / config / security.yml 
pare - feu :
     main :
         motif : ^ /
Les utilisateurs s'authentifieront avec un formulaire de connexion (voir SecurityController: loginAction ):

# App / config / security.yml 
pare - feu :
     principale :
         anonyme : ~ 
        modèle : ^ / 
        form_login :
             login_path : connexion 
            check_path : login_check 
            always_use_default_target_path :   vrai 
            default_target_path :   / 
        fermeture de session : ~
L'accès au formulaire de connexion n'est pas restreint, tout le monde peut se connecter:

# app / config / security.yml 
access_control :
    - {chemin: ^ / login, rôles: IS_AUTHENTICATED_ANONYMOUSLY}
Seuls les utilisateurs de ROLE_ADMIN peuvent accéder à / users * routes:

// src / AppBundle / Controller / UserController.php

La classe  UserController  étend  Controller
 { 
/ **      * @Route ("/ users", name = "user_list")      * @Security ("has_role ('ROLE_ADMIN')") * / fonction publique listAction ()    


     
      
Les utilisateurs sont chargés depuis la base de données:

# app / config / security.yml 
fournisseurs :
     doctrine :
         entité :
             classe : AppBundle: 
            propriété de l' utilisateur : nom d'utilisateur