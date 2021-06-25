![data-schema](https://github.com/jyih/pokeprobe/blob/main/data-schema.png)

## Trainers
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| username | string | not nullable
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
| type1 | string | not nullable
| type2 | string | 

## FusionPokemon
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| nickname | string | not nullable
| description | text | 
| pokedexId1 | integer | not nullable
| pokedexId2 | integer | not nullable
| trainerId | integer | not nullable

## PokePages
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| trainerId | integer | not nullable
| fusionPokemonId | integer | not nullable
| content | text | not nullable

## Comments
| column name | data type | constraints |
| ------ | ------ | ------ |
| id | serial | primary key
| content | text | not nullable
| trainerId | integer | not nullable
| pokePageId | integer | not nullable

