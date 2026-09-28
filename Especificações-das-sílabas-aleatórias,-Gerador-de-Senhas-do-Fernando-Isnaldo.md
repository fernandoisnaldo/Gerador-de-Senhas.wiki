Aqui vai um breve resumo sobre as regras usadas pra gerar sílabas aleatórias.

O modo sílaba não visa reproduzir nenhuma linguagem específica, mas apenas criar saídas que sejam memorizáveis ou anotáveis para facilitar o uso de senhas longas.

Cada sílaba é feita concatenando 1 consoante, 1 vogal e 1 terminação (consoante + vogal + terminaco), e depois unindo-as num array do tipo String para seleção aleatória.

Observação: Atualmente o modo sílabas só é usado na [versão web](https://github.com/fernandoisnaldo/Gerador-de-Senhas-Web) desse programa.

Até seria possível implementar na versão Java CLI (e isso já aconteceu inclusive), mas consideramos preferível manter a versão Java mais simples e sem necessidade futura de filtros de conteúdo.

### Com base nestas informações, aqui vai as listas de elementos usados pra gerar cada sílaba
Nota: Todas as contagens também incluem as Strings nulas, pois as Strings nulas também são usadas pra formar sílabas.

Consoantes: (74)

`"", "b", "bl", "br", "by", "c", "ch", "cr","cl", "cy", "d", "dr", "dh", "dy", "f","fh","fl", "fr", "fy", "g","gl", "gh", "gr", "gy", "h", "hy", "j", "jy", "k","kh","kl", "kr", "ky", "l","ll", "lh", "ly", "m", "my", "n", "nt", "nh","ny","p","ph", "phr","pl","pr","py", "q", "qy", "r", "ry", "s", "st", "str", "sy", "t", "th","tr","ty", "v", "vr","vy", "w", "wh","wy","x","xy", "y", "z","zz", "zh","zy"`

Vogais: (39)

`"a", "aa", "ae", "ai", "ao", "aoe", "au", "aue", "e", "ea", "eai", "eao", "ee", "ei","eo", "eu", "eua", "i", "ia", "iao", "ie", "io", "iu", "o", "oa", "oe", "oi", "oo","ou","u","ua","uai", "uao", "ue","ui", "uia", "uo", "uoa", "uou"`


Terminações: (58)

`"","b", "bb", "c", "cc", "ck", "d", "dd", "f", "ff", "g", "gg", "gl", "h","j","k","l","ll","m","mp","n", "nn", "nd","ng","p","pp","pt", "q", "qq","r", "rn", "rr","s", "sn","ss","sd","sh", "sk", "t","tt","th","tk", "v","vv", "w", "wd", "wm","wn" ,"ww", "x","xx","y","yk","yx", "yy", "yz","z", "zz"`



### Lista total de sílabas geradas a partir destas informações

**Aviso: Esta lista é resultado da concatenação de fonemas.**

**Qualquer união de fonemas com quantia matematicamente relevante nos arrays, vai resultar em uma porcentagem de palavras conhecidas, mesmo sem endosso por parte do desenvolvimento. O processo de desenvolvimento escolhe diretamente os fonemas, e não as sílabas, e qualquer mudança nas sílabas afeta a segurança criptográfica do gerador de sílabas**

Devido a um elevado número de sílabas, elas estão no arquivo de texto com 1,5 MB de tamanho.

Sílabas: (167388)
[silabas.txt](https://github.com/user-attachments/files/32160630/silabas.txt)
