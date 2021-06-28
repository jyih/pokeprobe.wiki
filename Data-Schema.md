![data-schema](https://github.com/jyih/pokeprobe/blob/main/assets/references/data-schema.png)

## Trainers
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| username | string | not nullable, unique
| firstName | string | not nullable
| lastName | string | not nullable
| email | string | not nullable, unique
| password | string | not nullable
| bio | text | 

## Pokedex
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| name | string | not nullable
| type1Id | integer | not nullable, FK
| type2Id | integer | FK 
* `type1Id` and `type2Id` references `Types` table

## Types
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| type | string | not nullable

## FusionPokemon
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| nickname | string | not nullable
| description | text | 
| pokedexId1 | integer | not nullable, FK
| pokedexId2 | integer | not nullable, FK
| trainerId | integer | not nullable, FK
* `pokedexId1` and `pokedexId2` references `Pokedex` table
* `trainerId` references `Trainers` table

## PokePages
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| trainerId | integer | not nullable, FK
| fusionPokemonId | integer | not nullable, FK
| content | text | not nullable
* `trainerId` references `Trainers` table
* `fusionPokemonId` references `FusionPokemon` table

## Comments
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| content | text | not nullable
| trainerId | integer | not nullable, FK
| pokePageId | integer | not nullable, FK
* `trainerId` references `Trainers` table
* `pokePageId` references `PokePages` table
