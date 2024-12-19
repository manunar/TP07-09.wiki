# Implémentation de la classe `Fraction`

La classe `Fraction` a été implémentée pour gérer les fractions de manière intuitive. Elle offre des méthodes permettant de réaliser des opérations arithmétiques de base (addition, soustraction, multiplication, division), de comparer des fractions, et de convertir une fraction en nombre mixte. Voici une description des principales méthodes :

- `__init__(self, numerator, denominator)`: Initialise une fraction.
- `__add__(self, other)`, `__sub__(self, other)`, `__mul__(self, other)`, `__truediv__(self, other)`: Permet d'effectuer des opérations arithmétiques avec d'autres fractions.
- `__eq__(self, other)`: Compare deux fractions pour vérifier si elles sont égales.
- `as_mixed_number(self)`: Convertit la fraction en un nombre mixte.
- `is_zero(self)`, `is_integer(self)`, `is_proper(self)`, `is_unit(self)`: Vérifie les propriétés de la fraction.
- `is_adjacent_to(self, other)`: Vérifie si la fraction est adjacente à une autre fraction ou un entier.

## Lien vers la classe `Fraction`
La classe `Fraction` est disponible [ici](https://github.com/manunar/TP07-09/blob/master/TP07.py)  


---

# Fichier de test

Le fichier de test `TestFraction.py` utilise la bibliothèque `unittest` pour tester la fonctionnalité de la classe `Fraction`. Les tests incluent des vérifications sur les opérations arithmétiques, la gestion des erreurs, et la validité des propriétés des fractions. Chaque méthode est testée dans des scénarios différents pour s'assurer de son bon fonctionnement.

## Lien vers le fichier de test
Le fichier de test `TestFraction.py` est disponible [ici](https://github.com/manunar/TP07-09/blob/master/test_fraction.py)  

# Rapport de Couverture

Le rapport de couverture montre les parties du code de la classe `Fraction` qui sont couvertes par les tests. Cela permet de vérifier que toutes les fonctionnalités importantes ont été testées et que le code est bien couvert par des tests unitaires.
La couverture de tests est élevée, avec 89% de lignes couvertes par les tests. Cela indique que la plupart des fonctionnalités de la classe sont bien testées, mais il reste une petite portion de code non couverte.

## Lien vers le rapport de couverture
Le rapport de couverture peut être consulté [ici](https://github.com/manunar/TP07-09/blob/master/coverage_report.txt)



---

## Tableau avec les valeurs des tests

| Méthode                      | Paramètres                          | Valeur de retour                                        |
|------------------------------|-------------------------------------|---------------------------------------------------------|
| test_initialization_valid     | Fraction(1, 2)                      | numerator == 1, denominator == 2                        |
| test_initialization_zero_denominator | Fraction(1, 0)                   | ValueError exception                                    |
| test_addition                 | Fraction(1, 2), Fraction(1, 3)      | numerator == 5, denominator == 6                        |
| test_subtraction              | Fraction(5, 6), Fraction(1, 6)      | numerator == 2, denominator == 3                        |
| test_multiplication           | Fraction(2, 3), Fraction(4, 5)      | numerator == 8, denominator == 15                       |
| test_division                 | Fraction(3, 4), Fraction(2, 5)      | numerator == 15, denominator == 8                       |
| test_equality                 | Fraction(2, 3), Fraction(4, 6)      | True (fractions should be equal)                        |
| test_invalid_addition         | Fraction(1, 2), "string"            | TypeError exception                                     |
| test_as_mixed_number         | Fraction(7, 3)                      | "2 1/3"                                                 |
| test_is_zero                  | Fraction(0, 5)                      | True (fraction is zero)                                 |
| test_is_integer               | Fraction(10, 2)                     | True (fraction is an integer)                           |
| test_is_proper                | Fraction(1, 3)                      | True (fraction is proper)                               |
| test_is_unit                  | Fraction(1, 1)                      | True (fraction is a unit)                               |
| test_is_adjacent_to           | Fraction(2, 3), Fraction(3, 4)      | True (adjacent fractions)                               |
| test_comparisons              | Fraction(1, 2), Fraction(2, 3)      | True for 1/2 < 2/3, True for 2/3 > 1/2, True for equality|
| test_gcd_valid                | Fraction(24, 36)                    | gcd == 12                                               |
| test_gcd_invalid              | Fraction(24, 36), "string"          | TypeError exception                                     |
| test_string_representation    | Fraction(5, 2), Fraction(3, 1)      | "5/2", "3"                                              |
| test_mixed_number_representation | Fraction(7, 3), Fraction(5, 2)    | "2 1/3", "2 1/2"                                        |
| test_edge_case_integer_zero   | Fraction(0, 1)                      | True (fraction is zero)                                 |
| test_edge_case_negative_fraction | Fraction(-2, 3)                   | "-2/3"                                                  |
| test_edge_case_negative_integer | Fraction(-2, 1)                    | "-2"                                                    |








