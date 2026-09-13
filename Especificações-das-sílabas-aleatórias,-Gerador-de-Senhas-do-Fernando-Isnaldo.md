Aqui vai um breve resumo sobre as regras usadas pra gerar sílabas aleatórias.

O modo sílaba (-s, --sil, --silaba) não visa reproduzir nenhuma linguagem específica, mas apenas criar saídas que sejam pronunciaveis para facilitar o uso de senhas longas.

Cada sílaba é feita concatenando 1 consoante, 1 vogal e 1 terminação (consoante + vogal + terminaco), e depois unido num array do tipo String para seleção aleatória.

### Com base nestas informações, aqui vai as listas de elementos usados pra gerar cada sílaba
Nota: Todas as contagens também incluem as Strings nulas

Consoantes: (74)

`"", "b", "bl", "br", "by", "c", "ch", "cr","cl", "cy", "d", "dr", "dh", "dy", "f","fh","fl", "fr", "fy", "g","gl", "gh", "gr", "gy", "h", "hy", "j", "jy", "k","kh","kl", "kr", "ky", "l","ll", "lh", "ly", "m", "my", "n", "nt", "nh","ny","p","ph", "phr","pl","pr","py", "q", "qy", "r", "ry", "s", "st", "str", "sy", "t", "th","tr","ty", "v", "vr","vy", "w", "wh","wy","x","xy", "y", "z","zz", "zh","zy"`

Vogais: (35)

`"a", "aa", "ae", "ai", "ao", "aoe", "au", "aue", "e", "ea", "eai", "ee", "ei","eo", "eu", "i", "ia", "ie", "io", "iu", "o", "oa", "oe", "oi", "oo", "ou", "u","ua","uai", "ue","ui", "uia", "uo", "uoa", "uou"`


Terminações: (42)

`"","b", "bb", "ck", "d", "dd", "f", "ff", "g", "gg", "gl", "h","j","k","l","ll","m","mp","n", "nn", "nd","ng","p","pp","pt","r", "rr","s", "ss", "sd", "sh", "sk", "t","tt","th","tk", "w", "wd", "wm","wn","y","yk"`



### Lista total de sílabas geradas a partir destas informações

**Aviso: Esta lista é resultado da concatenação de fonemas.**

**Qualquer união de fonemas com quantia matematicamente relevante nos arrays, vai resultar em uma porcentagem de palavras conhecidas, mesmo sem endosso por parte do desenvolvimento. O processo de desenvolvimento escolhe diretamente os fonemas, e não as sílabas, e qualquer mudança nas sílabas afeta a segurança criptográfica do gerador de sílabas**

Sílabas: (108780)
[silabas.txt](https://github.com/user-attachments/files/32152822/silabas.txt)
