# Canonical K&R2 Data Structures (Ch. 6.5–6.6)

## 1. Self-Referential Binary Search Tree (K&R2 §6.5, p. 140)

Used by K&R for word-frequency counting (`addtree` / `treeprint`):

```c
#include <stdlib.h>
#include <string.h>

struct tnode {
    char *word;
    int count;
    struct tnode *left;
    struct tnode *right;
};

static char *xstrdup(const char *s)
{
    size_t len = strlen(s) + 1;
    char *p = malloc(len);
    if (p != NULL) {
        memcpy(p, s, len);
    }
    return p;
}

struct tnode *addtree(struct tnode *p, const char *w)
{
    int cond;

    if (p == NULL) {
        p = malloc(sizeof(*p));
        if (p == NULL) {
            return NULL;
        }
        p->word = xstrdup(w);
        if (p->word == NULL) {
            free(p);
            return NULL;
        }
        p->count = 1;
        p->left = p->right = NULL;
    } else if ((cond = strcmp(w, p->word)) == 0) {
        p->count++;
    } else if (cond < 0) {
        p->left = addtree(p->left, w);
    } else {
        p->right = addtree(p->right, w);
    }
    return p;
}

void freetree(struct tnode *p)
{
    if (p == NULL) {
        return;
    }
    freetree(p->left);
    freetree(p->right);
    free(p->word);
    free(p);
}
```
*Note:* K&R's original omits `freetree` and leaves `malloc` failure checks brief; production C should always check `malloc` return values and pair allocations with a teardown function.

---

## 2. Chained Hash Table (`lookup` / `install`, K&R2 §6.6, pp. 144–145)

Used by K&R for a macro symbol table:

```c
#include <stdlib.h>
#include <string.h>

#define HASHSIZE 101

struct nlist {
    struct nlist *next;
    char *name;
    char *defn;
};

static struct nlist *hashtab[HASHSIZE];

static unsigned int hash(const char *s)
{
    unsigned int hashval = 0;
    for (; *s != '\0'; s++) {
        hashval = (unsigned char)*s + 31u * hashval;
    }
    return hashval % HASHSIZE;
}

struct nlist *lookup(const char *s)
{
    for (struct nlist *np = hashtab[hash(s)]; np != NULL; np = np->next) {
        if (strcmp(s, np->name) == 0) {
            return np;
        }
    }
    return NULL;
}

struct nlist *install(const char *name, const char *defn)
{
    struct nlist *np = lookup(name);
    char *new_defn = xstrdup(defn);
    if (new_defn == NULL) {
        return NULL;
    }

    if (np == NULL) {
        np = malloc(sizeof(*np));
        if (np == NULL) {
            free(new_defn);
            return NULL;
        }
        np->name = xstrdup(name);
        if (np->name == NULL) {
            free(np);
            free(new_defn);
            return NULL;
        }
        unsigned int h = hash(name);
        np->next = hashtab[h];
        hashtab[h] = np;
    } else {
        free(np->defn); /* safe: new_defn already allocated */
    }

    np->defn = new_defn;
    return np;
}
```
*Safety upgrade over K&R's original:* Casting `*s` to `unsigned char` prevents negative signed-char values during hashing, and allocating `new_defn` *before* freeing `np->defn` keeps the table intact if `malloc` fails.
