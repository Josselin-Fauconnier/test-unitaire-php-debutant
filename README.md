# Tests Unitaires PHP — Débutant


```

## Étapes réalisées

### 1. Installation de PHPUnit via Composer

Initialisation du projet et installation de PHPUnit en dépendance de développement :

```bash
composer require --dev phpunit/phpunit
```

![Installation de PHPUnit](captures/init%20composer-phpunit.png)



---

### 2. Premier test réussi

Exécution du test unitaire sur la méthode `addition(900, 41)` avec le résultat attendu `941` :

```bash
vendor/bin/phpunit tests/MathTest.php
```

![Premier test réussi](captures/premier%20test%20reussi.png)



---

### 3. Test raté — détection d'une erreur

Modification de la valeur attendue dans le test (typo : `94` au lieu de `941`). PHPUnit détecte immédiatement l'incohérence :

![Test raté](captures/test%20rat%C3%A9%20.png)



---

### 4. Correction

Correction de la valeur attendue (`941`), puis relance des tests :

![Correction](captures/correction%20.png)

Après correction, le test repasse au vert : **OK (1 test, 1 assertion)**.


