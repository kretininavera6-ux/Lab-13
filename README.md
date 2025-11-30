# Lab-13
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>

int main() {
    char s[1000], w[100];
    int c = 0;

    printf("Enter string: ");
    fgets(s, 1000, stdin);
    s[strcspn(s, "\n")] = 0;

    printf("Enter word: ");
    scanf("%s", w);

    char* p = s;
    while ((p = strstr(p, w)) != NULL) {
        c++;
        p += strlen(w);
    }

    printf("Word '%s' appears %d times\n", w, c);
    return 0;
}
