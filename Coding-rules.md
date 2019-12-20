# Ci-dessous les règles de codage :

Ces règles sont inspirées des règles java.

| Entités | Règles | Exemple |
|---------|--------|---------|
|Les packages |	Toujours écrits tout en minuscules | com.entreprise.projet|
|Les classes, les interfaces et les constructeurs | La première lettre est en majuscule.<br>Si le nom est composé de plusieurs mots, la première lettre de chaque mot doit être en majuscule, ne pas mettre de caractère underscore '_' | MaClasse<br>MonInterface<br>MaClasse()|
|Les méthodes | Leur nom devrait contenir un verbe.<br>La première lettre est obligatoirement une minuscule.<br>Si le nom est composé de plusieurs mots, la première lettre de chaque mot doit être en majuscule sans mettre de caractère underscore '_'<br>Les méthodes pour obtenir la valeur d'un champ doivent commencer par get suivi du nom du champ.<br>Les méthodes pour mettre à jour la valeur d'un champ doivent commencer par set suivi du nom du champ<br>Les méthodes pour créer des objets (factory) devraient commencer par new ou create<br>Les méthodes de conversion devraient commencer par to suivi par le nom de la classe renvoyée à la suite de la conversion|public float calculerMontant() {|
|Les variables | La première lettre est obligatoirement une minuscule<br>Les variables d'instances non publiques doivent commencer par un underscore pour éviter la confusion avec le nom d'une variable fournie en paramètre d'une méthode telle que le setter.<br>Si le nom est composé de plusieurs mots, la première lettre de chaque mot doit être en majuscule, ne pas mettre de caractère underscore '_'.<br>Les noms de variables composés d'un seul caractère doivent être évités sauf pour des variables provisoires (index d'une boucle).<br>Les noms communs pour ces variables provisoires sont i, j, k, m et n pour les entiers et c, d et e pour les caractères. | String nomPersonne;<br>Date dateDeNaissance;<br>int i;|
|Les constantes	| Toujours en majuscules, chaque mots est séparé par un underscore '_'.<br>Ces variables doivent obligatoirement être initialisées lors de leur déclaration. | static final int VAL_MIN = 0;<br>static final int VAL_MAX = 9;|
