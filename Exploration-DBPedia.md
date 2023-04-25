# Les poètes

Les requêtes SPARQL sur le point d'accès: https://dbpedia.org/sparql

## Les propriétés avec effectifs
SELECT ?p1 (COUNT(*) as ?eff)
WHERE {
?s ?p dbr:Poet;
a dbo:Person;
?p1 ?o2.
}
GROUP BY ?p1
ORDER BY DESC(?eff)

Résultat en format CSV : [sparql_2023-04-25_17-32-32Z.csv](https://github.com/ellieiri/poets/files/11325250/sparql_2023-04-25_17-32-32Z.csv)

## Les dates de naissance
SELECT DISTINCT ?s ?birthDate
WHERE {
?s ?p dbr:Poet;
dbo:birthDate ?birthDate
}
ORDER BY ?birthDate

Résultat en format CSV : [sparql_2023-04-25_17-33-37Z.csv](https://github.com/ellieiri/poets/files/11325256/sparql_2023-04-25_17-33-37Z.csv)

# Pour l'exercice : assurances maladies

Data disponible en csv : [insurance.csv](https://github.com/ellieiri/poets/files/11325267/insurance.csv)


