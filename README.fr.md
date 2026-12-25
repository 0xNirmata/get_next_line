# get_next_line

[English](README.md) | Français

Une fonction en C qui lit depuis un descripteur de fichier et renvoie une ligne par appel.

## Contexte

C'est un projet individuel du cursus 42. La fonction est dans `get_next_line.c` et ses fonctions de chaînes sont dans `get_next_line_utils.c`.

## Fonctionnement

`char *get_next_line(int fd)` renvoie la ligne suivante, avec son `\n` quand la ligne en a un. Elle renvoie `NULL` quand il n'y a plus rien à lire, quand `read` échoue ou quand `fd` est négatif. L'appelant libère la chaîne renvoyée.

`read` fournit des blocs de `BUFFER_SIZE` octets, qui ne correspondent pas aux fins de ligne. La fonction conserve le texte pas encore renvoyé dans une variable statique :

1. Lire `BUFFER_SIZE` octets et les ajouter au texte conservé, jusqu'à ce qu'il contienne un `\n` ou que `read` renvoie 0.
2. Copier le texte conservé jusqu'au premier `\n` inclus. C'est la ligne renvoyée.
3. Garder ce qui suit pour l'appel suivant, ou libérer la mémoire s'il ne reste rien.

`BUFFER_SIZE` est fixé à la compilation et vaut 10 s'il n'est pas précisé. Chaque ajout construit une nouvelle chaîne, donc une petite valeur sur une longue ligne entraîne beaucoup de lectures et de copies.

Il y a une seule variable statique pour tous les descripteurs de fichiers. Alterner les appels entre deux descripteurs mélange leurs données.

## Dépendances

- Un compilateur C accessible sous le nom `cc`
- Un système POSIX, pour `read`

## Compilation et utilisation

Le dépôt fournit uniquement la fonction, sans `main` ni Makefile. Enregistrez ce programme sous le nom `main.c` à côté des sources. Il affiche entre crochets chaque ligne du fichier passé en argument, ou de l'entrée standard.

```c
#include <stdio.h>
#include "get_next_line.h"

int	main(int argc, char **argv)
{
	char	*line;
	int		fd;

	fd = 0;
	if (argc > 1)
		fd = open(argv[1], O_RDONLY);
	line = get_next_line(fd);
	while (line)
	{
		printf("[%s]", line);
		free(line);
		line = get_next_line(fd);
	}
	if (fd > 0)
		close(fd);
	return (0);
}
```

Compilez-le avec les deux fichiers sources. `-D BUFFER_SIZE=42` fixe la taille de lecture.

```sh
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 main.c get_next_line.c get_next_line_utils.c
```

Lire un fichier. Le crochet fermant de chaque ligne qui se termine par `\n` apparaît au début de la ligne de sortie suivante, parce que la chaîne renvoyée garde son `\n`.

```sh
./a.out get_next_line.h
```

Lire l'entrée standard. La dernière ligne n'a pas de `\n` et elle est quand même renvoyée.

```sh
printf 'first\nsecond' | ./a.out
```

Sortie :

```text
[first
][second]
```
