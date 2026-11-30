b.OSCAR.aggregate([ {$group: {_id: "$categoria", total: {$sum: 1}}}, {$sort: {total: -1}} ])

**Resultado:** 116 categorias. As 6 primeiras: DIRECTING 479, FILM EDITING 460, ACTOR IN A SUPPORTING ROLE 450, ACTRESS IN A SUPPORTING ROLE 450, BEST PICTURE 391, DOCUMENTARY (Short Subject) 378.

**2.2 Qual categoria teve mais indicações ao longo da história do Oscar?**

**Código utilizado:** db.OSCAR.aggregate([{ $group: { _id: "$categoria", indicacoes: { $sum: 1 } } },{ $sort: { indicacoes: -1 } },{ $limit: 1 }]);

**Resultado:** DIRECTING, com 479 indicações (469 na base original).

**2.3 Qual categoria teve menos indicações ao longo da história?**

**Código utilizado:** db.OSCAR.aggregate([{ $group: { _id: "$categoria", indicacoes: { $sum: 1 } } },{ $group: { _id: "$indicacoes", categorias: { $push: "$_id" } } }, { $sort: { _id: 1 } },{ $limit: 1 }]);

**Resultado:** Empate com 1 indicação: AWARD OF COMMENDATION, GORDON E. SAWYER AWARD, SPECIAL ACHIEVEMENT AWARD (Sound Editing) e SPECIAL ACHIEVEMENT AWARD (Sound Effects).

**2.4 A partir de que ano a categoria "ACTRESS" deixou de existir? (Dica: procure a última cerimônia com essa categoria)**

**Código utilizado:** db.OSCAR.aggregate([ { $match: { categoria: "ACTRESS" } }, { $group: { _id: "$categoria", primeiro_ano: { $min: "$ano_cerimonia" },ultimo_ano: { $max: "$ano_cerimonia" } } }]);

**Resultado:** A última cerimônia com a categoria ACTRESS foi 1976. A partir de 1977, aparece ACTRESS IN A LEADING ROLE.

**2.5 Quais categorias existiam na primeira cerimônia (1928) e não existem mais hoje?**

**Código utilizado:** const atuais = db.OSCAR.distinct("categoria", {ano_cerimonia: {$gte: 2020}}) db.OSCAR.distinct("categoria", {ano_cerimonia: 1928, categoria: {$nin: atuais}})

**Resultado:** Na análise feita, as categorias antigas que não aparecem na cerimônia mais recente foram: ACTOR; ACTRESS; ART DIRECTION; DIRECTING (Comedy Picture); DIRECTING (Dramatic Picture); ENGINEERING EFFECTS; OUTSTANDING PICTURE; SPECIAL AWARD; UNIQUE AND ARTISTIC PICTURE; WRITING (Adaptation); WRITING (Original Story); WRITING (Title Writing).

**2.6 Liste todas as categorias que contêm a palavra "DIRECTING" no nome.**

**Código utilizado**: db.OSCAR.distinct("categoria", {categoria: /DIRECTING/i});

**Resultado:** DIRECTING; DIRECTING (Comedy Picture); DIRECTING (Dramatic Picture).

**Nível 3: Atores e Atrizes famosas**

**3.1 Quantas vezes Natalie Portman foi indicada ao Oscar?**

**Código utilizado:** db.OSCAR.countDocuments({nome_do_indicado: /Natalie Portman/i})

**Resultado:** 4 indicações: 3 como atriz e 1 como produtora da animação Arco, em 2026 (3 na base original).

**3.2 Quantos Oscars Natalie Portman ganhou?**

**Código utilizado**: db.OSCAR.countDocuments({nome_do_indicado: /Natalie Portman/i, vencedor: 1});

**Resultado:** Ela ganhou 1 vez, por Black Swan, na cerimônia de 2011.

**3.3 Em quais anos e por quais filmes Natalie Portman foi indicada?**

**Código utilizado:** db.OSCAR.find( {nome_do_indicado: /Natalie Portman/i},

{_id:0, ano_cerimonia:1, categoria:1, nome_do_filme:1, vencedor:1} ).sort({ano_cerimonia: 1});

**Resultado:** Foi indicada na categoria *Actress in a Supporting Role* por *Closer* (2005) e em *Actress in a Leading Role* por *Jackie* (2017), vencendo o prêmio de *Actress in a Leading Role* por sua atuação em *Black Swan* (2011).

**3.4 Liste todas as indicações de Natalie Portman mostrando: ano, categoria, filme e se venceu.**

**Código utilizado:** db.OSCAR.find( {nome_do_indicado: /Natalie Portman/i}, {_id:0, ano_cerimonia:1, categoria:1, nome_do_filme:1, vencedor:1}

).sort({ano_cerimonia: 1});

**Resultado:**

- 2005: *Closer* — Indicada a *Actress in a Supporting Role*

- 2011: *Black Swan* — Vencedora de *Actress in a Leading Role*

- 2017: *Jackie* — Indicada a *Actress in a Leading Role*

**3.5 Quantas vezes Viola Davis foi indicada ao Oscar?**

**Código utilizado:** db.OSCAR.countDocuments({nome_do_indicado: /Viola Davis/i});

**Resultado:** Ela foi indicada 4 vezes.

**3.6 Quantos Oscars Viola Davis ganhou?**

**Código utilizado:** db.OSCAR.countDocuments({nome_do_indicado: /Viola Davis/i, vencedor: 1});

**Resultado:** Viola Davis ganhou 1 vez.

**3.7 Por quais filmes Viola Davis foi indicada?**

**Código utilizado:** db.OSCAR.find( {nome_do_indicado: /Viola Davis/i}, {_id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1, vencedor: 1}

).sort({ano_cerimonia: 1});

**Resultado:** Doubt (2009), The Help (2012), Fences (2017) e Ma Rainey’s Black Bottom (2021).

**3.8 Amy Adams já ganhou algum Oscar?**

**Código utilizado:** db.OSCAR.countDocuments({nome_do_indicado: /Amy Adams/i, vencedor: 1});

**Resultado**: Não, segundo a pesquisa, ela nunca ganhou.

**3.9 Quantas vezes Amy Adams foi indicada sem ganhar?**

**Código utilizado:** db.OSCAR.countDocuments({nome_do_indicado: /Amy Adams/i, vencedor: 0});

**Resultado:** Ela foi indicada 6 vezes

**3.10 Denzel Washington já ganhou algum Oscar?**

**Código utilizado**: db.OSCAR.countDocuments({nome_do_indicado: /Denzel Washington/i, vencedor: 1});

**Resultado:** Sim, ganhou 2 Oscars de atuação por: Glory e Training Day.

**3.11 Quantas vezes Denzel Washington foi indicado ao Oscar?**

**Código utilizado:** db.OSCAR.countDocuments({nome_do_indicado: /Denzel Washington/i});

**Resultado:** Ele teve 10 indicações: 9 como ator e 1 como produtor (Fences, Melhor Filme)

**3.12 Liste todos os Oscars que Denzel Washington ganhou (ano, categoria, filme).**

**Código utilizado:** db.OSCAR.find( {nome_do_indicado: /Denzel Washington/i, vencedor: 1}, {_id: 0, ano_cerimonia: 1, categoria: 1, nome_do_filme: 1}

).sort({ano_cerimonia: 1});

**Resultado:**

- **1990:** *Actor in a Supporting Role* — *Glory*

- **2002:** *Actor in a Leading Role* — *Training Day*

**Nível 4: Vencedores Históricos**

**4.1 Quem ganhou o primeiro Oscar para Melhor Atriz (ACTRESS)? Em que ano e por qual filme?**

**Código utilizado:** db.OSCAR.find( {categoria: "ACTRESS", vencedor: 1}, {_id: 0, ano_cerimonia: 1, nome_do_indicado: 1, nome_do_filme: 1}

).sort({ano_cerimonia: 1}).limit(1);

**Resultado:** Janet Gaynor, em 1928, por 7th Heaven.

**4.2 Quem ganhou o primeiro Oscar para Melhor Ator (ACTOR)? Em que ano e por qual filme?**

**Código utilizado:** db.OSCAR.find( {categoria: "ACTOR", vencedor: 1}, {_id: 0, ano_cerimonia: 1, nome_do_indicado: 1, nome_do_filme: 1}

).sort({ano_cerimonia: 1}).limit(1);

**Resultado:** Emil Jannings, em 1928, por The Last Command.

**4.3 Quantos vencedores existem ao todo na base de dados?**

**Código utilizado:** db.OSCAR.countDocuments({vencedor: 1});

**Resultado:** 2.522 registros vencedores (2.465 na base original).

**4.4 Liste todos os filmes que ganharam o Oscar de Melhor Filme (categoria "OUTSTANDING PICTURE" ou "BEST PICTURE").**

**Código utilizado:** db.OSCAR.find({categoria: {$in: ["OUTSTANDING PICTURE", "BEST PICTURE", "OUTSTANDING PRODUCTION"]}, vencedor: 1}, {_id: 0, ano_cerimonia: 1, nome_do_filme: 1}).sort({ano_cerimonia: 1});

**Resultado:** Na análise de 2024, a consulta revisada encontrou 96 registros vencedores de Melhor Filme. Lista disponível no banco: 1928 — Wings; 1929 — The Broadway Melody; 1930 — All Quiet on the Western Front; 1931 — Cimarron; 1932 — Grand Hotel; 1933 — Cavalcade; 1935 — It Happened One Night; 1936 — Mutiny on the Bounty; 1937 — The Great Ziegfeld; 1938 — The Life of Emile Zola; 1939 — You Can't Take It with You; 1940 — Gone with the Wind; 1941 — Rebecca; 1942 — How Green Was My Valley; 1943 — Mrs. Miniver; 1944 — Casablanca; 1945 — Going My Way; 1946 — The Lost Weekend; 1947 — The Best Years of Our Lives; 1948 — Gentleman's Agreement; 1949 — Hamlet; 1950 — All the King's Men; 1951 — All about Eve; 1952 — An American in Paris; 1953 — The Greatest Show on Earth; 1954 — From Here to Eternity; 1955 — On the Waterfront; 1956 — Marty; 1957 — Around the World in 80 Days; 1958 — The Bridge on the River Kwai; 1959 — Gigi; 1960 — Ben-Hur; 1961 — The Apartment; 1962 — West Side Story; 1963 — Lawrence of Arabia; 1964 — Tom Jones; 1965 — My Fair Lady; 1966 — The Sound of Music; 1967 — A Man for All Seasons; 1968 — In the Heat of the Night; 1969 — Oliver!; 1970 — Midnight Cowboy; 1971 — Patton; 1972 — The French Connection; 1973 — The Godfather; 1974 — The Sting; 1975 — The Godfather Part II; 1976 — One Flew over the Cuckoo's Nest; 1977 — Rocky; 1978 — Annie Hall; 1979 — The Deer Hunter; 1980 — Kramer vs. Kramer; 1981 — Ordinary People; 1982 — Chariots of Fire; 1983 — Gandhi; 1984 — Terms of Endearment; 1985 — Amadeus; 1986 — Out of Africa; 1987 — Platoon; 1988 — The Last Emperor; 1989 — Rain Man; 1990 — Driving Miss Daisy; 1991 — Dances With Wolves; 1992 — The Silence of the Lambs; 1993 — Unforgiven; 1994 — Schindler's List; 1995 — Forrest Gump; 1996 — Braveheart; 1997 — The English Patient; 1998 — Titanic; 1999 — Shakespeare in Love; 2000 — American Beauty; 2001 — Gladiator; 2002 — A Beautiful Mind; 2003 — Chicago; 2004 — The Lord of the Rings: The Return of the King; 2005 — Million Dollar Baby; 2006 — Crash; 2007 — The Departed; 2008 — No Country for Old Men; 2009 — Slumdog Millionaire; 2010 — The Hurt Locker; 2011 — The King's Speech; 2012 — The Artist; 2013 — Argo; 2014 — 12 Years a Slave; 2015 — Birdman or (The Unexpected Virtue of Ignorance); 2016 — Spotlight; 2017 — Moonlight; 2018 — The Shape of Water; 2019 — Green Book; 2020 — Parasite; 2021 — Nomadland; 2022 — CODA; 2023 — Everything Everywhere All at Once; 2024 — Oppenheimer. Na coleção atualizada, são adicionados Anora (cerimônia de 2025) e One Battle After Another (cerimônia de 2026). Tendo 98 filmes ao todo.

**4.5 Quantos filmes diferentes já ganharam o Oscar?**

**Código utilizado:** db.OSCAR.distinct("nome_do_filme", {vencedor: 1, nome_do_filme: {$ne: "NULL"}}).length;

**Resultado:** 1.356 títulos diferentes (1.328 na base original).

**Nível 5: Análise de Indicações**

**5.1 Quais atores/atrizes foram indicados mais de uma vez? Liste o nome e o número de indicações.**

**Código utilizado:** db.OSCAR.aggregate([ { $match: { categoria: /^(ACTOR|ACTRESS)/i } }, { $group: {_id: { $trim: { input: "$nome_do_indicado" } },indicacoes: { $sum: 1 } }}, { $match: { indicacoes: { $gt: 1 } } },{ $sort: { indicacoes: -1, _id: 1 } }, { $project: { _id: 0, nome: "$_id", indicacoes: 1 } }]);

**Resultado:** Os atores mais indicados foram: Meryl Streep (21); Katharine Hepburn (12); Jack Nicholson (12); Bette Davis (11); Denzel Washington (9); Laurence Olivier (9); Paul Newman (9); Spencer Tracy (9); Al Pacino (9); Marlon Brando (8); Judi Dench (8); Glenn Close (8); Cate Blanchett (8); Robert De Niro (8); Jack Lemmon (8); Geraldine Page (8); Peter O’Toole (8); Greer Garson (7); Richard Burton (7); Ingrid Bergman (7).

**5.2 Qual ator ou atriz tem o maior número de indicações na história do Oscar?**

**Código utilizado:** db.OSCAR.aggregate([ { $match: { categoria: /^(ACTOR|ACTRESS)/i } },{ $group: {_id: { $trim: { input: "$nome_do_indicado" } },indicacoes: { $sum: 1 } }},{ $sort: { indicacoes: -1, _id: 1 } },{ $group: {_id: "$indicacoes", nomes: { $push: "$_id" } }}, { $sort: { _id: -1 } }, { $limit: 1 } { $project: { _id: 0, indicacoes: "$_id", nomes: 1 } }]);

**Resultado:** Meryl Streep, com 21 indicações nas categorias de atuação.

**5.3 Quais atores foram indicados mais de 3 vezes, mas nunca ganharam?**

**Código utilizado:** db.OSCAR.aggregate([{ $match: { categoria: /^(ACTOR|ACTRESS)/i } },{ $group: {_id: { $trim: { input: "$nome_do_indicado" } },indicacoes: { $sum: 1 },vitorias: { $sum: { $toInt: "$vencedor" } }}},{ $match: { indicacoes: { $gt: 3 }, vitorias: 0 } },{ $sort: { indicacoes: -1, _id: 1 } }, { $project: { _id: 0, nome: "$_id", indicacoes: 1 } }]);

**Resultado:** Os atores indicados mais de 3 vezes são: Peter O’Toole (8); Glenn Close (8); Richard Burton (7); Amy Adams (6); Deborah Kerr (6); Thelma Ritter (6); Michelle Williams (5); Annette Bening (5); Irene Dunne (5); Arthur Kennedy (5); Albert Finney (5); Bradley Cooper (5); Claude Rains (4); Marsha Mason (4); Willem Dafoe (4); Mickey Rooney (4); Agnes Moorehead (4); Ed Harris (4); Saoirse Ronan (4); Edward Norton (4).

**5.4 Encontre todos os artistas que foram indicados em categorias diferentes (ex: ator e diretor).**

**Código utilizado:** db.OSCAR.aggregate([ { $match: { nome_do_indicado: { $nin: ["NULL", "", null] } } }, { $group: { _id: "$nome_do_indicado",categorias: { $addToSet: "$categoria" }} },{ $project: { total_categorias: { $size: "$categorias" }, categorias: 1 } }, { $match: { total_categorias: { $gt: 1 } } }, { $sort: { total_categorias: -1, _id: 1 } }]);

**Resultado:** Considerando atuação e direção, 15 artistas: Laurence Olivier, Woody Allen, Clint Eastwood, John Huston, George Clooney, Warren Beatty, Kenneth Branagh, Robert Redford, John Cassavetes, Kevin Costner, Lionel Barrymore, Orson Welles, Roberto Benigni, Steve McQueen, Tim Robbins.

**5.5 Quantos indicados têm exatamente 1 indicação na história?**

**Código utilizado:** db.OSCAR.aggregate([{ $group: { _id: { $trim: { input: "$nome_do_indicado" } }, n: { $sum: 1 } } }, { $match: { n: 1 } }, { $count: "indicados_com_1_indicacao" }]);

**Resultado:** 5.762 nomes com exatamente 1 indicação em qualquer categoria (5.589 na original);

**5.6 Qual o maior número de indicados em um único ano? Essa é uma pergunta franca.**

**Código utilizado:** db.OSCAR.aggregate([ { $group: { _id: "$ano_cerimonia", registros: { $sum: 1 }, nomes: { $addToSet: "$nome_do_indicado" } } },{ $project: { registros: 1, nomes_distintos: { $size: "$nomes" } } },{ $sort: { registros: -1 } }, { $limit: 1 }]);

**Resultado:** 186 registros em 1943.

**Nível 6: Análise de Filmes**

**6.1 A série de filmes Toy Story ganhou Oscars em quais anos?**

**Código utilizado:** db.OSCAR.distinct("ano_cerimonia", { nome_do_filme: /^Toy Story/, vencedor: 1 });

**Resultado:** Prêmios competitivos: 2011 (Toy Story 3) e 2020 (Toy Story 4). Além disso, John Lasseter recebeu em 1996.

**6.2 Quantas indicações a franquia Toy Story recebeu no total?**

**Código utilizado:** db.OSCAR.countDocuments({ nome_do_filme: /^Toy Story/ });

**Resultado:** 11 indicações.

**6.3 Em quais categorias os filmes Toy Story foram indicados?**

**Código utilizado:** db.OSCAR.distinct("categoria", { nome_do_filme: /^Toy Story/ });

**Resultado:** ANIMATED FEATURE FILM; BEST PICTURE; MUSIC (Original Musical or Comedy Score); MUSIC (Original Song); SOUND EDITING; WRITING (Adapted Screenplay); WRITING (Screenplay Written Directly for the Screen).

**6.4 Em qual edição do Oscar o filme "Crash" concorreu?**

**Código utilizado:** db.OSCAR.aggregate([{ $match: { nome_do_filme: "Crash" } },{ $group: { _id: { edicao: "$cerimonia", ano: "$ano_cerimonia" } } }]);

**Resultado:** O filme Crash (2004) concorreu na cerimônia de 2006, a 78ª edição.

**6.5 Quantas indicações o filme "Crash" recebeu?**

**Código utilizado:** db.OSCAR.countDocuments({ nome_do_filme: "Crash" });

**Resultado:** 6 indicações.

**6.6 "Crash" ganhou o Oscar de Melhor Filme?**

**Código utilizado:** db.OSCAR.find( { nome_do_filme: "Crash", categoria: "BEST PICTURE" }, { _id: 0, categoria: 1, vencedor: 1 });

**Resultado:** Sim. Crash venceu BEST PICTURE na cerimônia de 2006.

**6.7 O filme "Central do Brasil" aparece no banco de dados?**

**Código utilizado:** db.OSCAR.find( { nome_do_filme: { $in: ["Central do Brasil", "Central Station"] } }, { _id: 0, ano_cerimonia: 1, categoria: 1, nome_do_indicado: 1, nome_do_filme: 1, vencedor: 1 });

**Resultado:** Sim, com o título em inglês: "Central Station" (1999).

**6.8 Se sim, quantas indicações "Central do Brasil" recebeu?**

**Código utilizado:** db.OSCAR.countDocuments({ nome_do_filme: { $in: ["Central do Brasil", "Central Station"] } });

**Resultado:** 2 indicações: Atriz (Fernanda Montenegro) e Filme Estrangeiro (Brasil). Não venceu nenhuma.

**Nível 7: Operações de Atualização**

**7.1 No campo "vencedor", altere todos os valores "true" (string) para true (booleano) e "false" (string) para false (booleano).**

**Código utilizado:** db.OSCAR_lab.updateMany({ vencedor: { $in: ["true", "false", 1, 0] } },[ { $set: { vencedor: { $in: ["$vencedor", ["true", 1]] } } } ]);

**Resultado:** 11.143 documentos convertidos para booleano. Na base, os valores estavam gravados como 1 e 0.

**7.2 Inclua no banco 3 filmes que nunca foram nomeados ao Oscar, mas que você acha que merecem. Use dados fictícios, mas realistas.**

**Código utilizado:** db.OSCAR_lab.deleteMany({ ficticio: true });

db.OSCAR_lab.insertMany([ { id_registro: 900001, ano_filmagem: 2016, ano_cerimonia: 2017,cerimonia: 89,categoria: "ANIMATED FEATURE FILM",nome_do_indicado: "Naoko Yamada", nome_do_filme: "A Voz do Silêncio",vencedor: false,ficticio: true}

,{id_registro: 900002,ano_filmagem: 2012,ano_cerimonia: 2013,cerimonia: 85,categoria: "COSTUME DESIGN",nome_do_indicado: "Judianna Makovsky",nome_do_filme: "The Hunger Games",vencedor: false,ficticio: true },

{id_registro: 900003,ano_filmagem: 2015,ano_cerimonia: 2016,cerimonia: 88,categoria: "ACTRESS IN A LEADING ROLE",nome_do_indicado: "Regina Casé",nome_do_filme: "Que Horas Ela Volta?",vencedor: false,ficticio: true}]);

**Resultado:** 3 documentos incluídos: A Voz do Silêncio, The Hunger games e Que Horas Ela Volta?.

**7.3 Adicione uma nova categoria chamada "BEST INTERNATIONAL FEATURE FILM" com alguns vencedores recentes (2020-2024).**

**Código utilizado:** db.OSCAR_lab.insertMany([

[900101, 2019, 2020, 92, "South Korea", "Parasite"],

[900102, 2020, 2021, 93, "Denmark", "Another Round"],

[900103, 2021, 2022, 94, "Japan", "Drive My Car"],

[900104, 2022, 2023, 95, "Germany", "All Quiet on the Western Front"],

[900105, 2023, 2024, 96, "United Kingdom", "The Zone of Interest"]

].map(([id_registro, ano_filmagem, ano_cerimonia, cerimonia, nome_do_indicado, nome_do_filme]) => ({ id_registro, ano_filmagem, ano_cerimonia, cerimonia, categoria: "BEST INTERNATIONAL FEATURE FILM", nome_do_indicado, nome_do_filme, vencedor: true})));

**Resultado:** 5 vencedores incluídos (cerimônias 2020-2024).

**7.4 Corrija possíveis erros de digitação nos nomes dos filmes (ex: espaços extras, caracteres especiais desnecessários).**

**Código utilizado:** db.OSCAR_lab.updateMany({ nome_do_filme: /;$|^\s|\s$|\s{2}/ }, [ { $set: { nome_do_filme: { $trim: { input: { $replaceAll: { input: "$nome_do_filme", find: " ", replacement: " " } }, chars: " ;" } } } } ]);

**Resultado:** 15 documentos corrigidos: 12 títulos terminados em ";" e 3 com espaços duplos.

**7.5 Remova todos os registros com valor NULL no campo nome_do_filme.**

**Código utilizado:** db.OSCAR_lab.deleteMany({ nome_do_filme: { $in: [null, "NULL"] } });

**Resultado:** 328 documentos removidos (319 da base original e 9 da carga 2025/2026).

**Nível 8: Análise Temporal**

**8.1 Quantas indicações aconteceram por década? Agrupe por década (1920s, 1930s, etc.) e mostre o total.**

**Código utilizado:** db.OSCAR.aggregate([ { $group: { _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] }, indicacoes: { $sum: 1 } } },{ $sort: { _id: 1 } }]);

**Resultado:** 1920: 73 | 1930: 711 | 1940: 1501 | 1950: 1188 | 1960: 1195 | 1970: 1056 | 1980: 1060 | 1990: 1113 | 2000: 1120 | 2010: 1250 | 2020: 876 (622 na original)

**8.2 Em qual década houve o maior número de indicações?**

**Código utilizado:** db.OSCAR.aggregate([{ $group: { _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] }, indicacoes: { $sum: 1 } } },{ $sort: { indicacoes: -1 } }, { $limit: 1 }]);

**Resultado:** Década de 1940, com 1.501 indicações.

**8.3 Como o número de categorias evoluiu ao longo dos anos? Mostre quantas categorias únicas existiam a cada década.**

**Código utilizado:** db.OSCAR.aggregate([ { $group: { _id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] }, categorias: { $addToSet: "$categoria" } } }, { $project: { total_categorias: { $size: "$categorias" } } }, { $sort: { _id: 1 } }]);

**Resultado:** 1920: 15 | 1930: 27 | 1940: 38 | 1950: 43 | 1960: 40 | 1970: 50 | 1980: 34 | 1990: 31 | 2000: 31 | 2010: 30 | 2020: 33 (31 na original).

**8.4 Qual foi o ano com o maior número de indicações registradas?**

**Código utilizado:** db.OSCAR.aggregate([{ $group: { _id: "$ano_cerimonia", indicacoes: { $sum: 1 } } }, { $sort: { indicacoes: -1 } }, { $limit: 1 }]);

**Resultado:** 1943, com 186 indicações.

**8.5 Calcule a taxa de crescimento de indicações comparando a primeira década com a última.**

**Código utilizado:** db.OSCAR.aggregate([{ $group: {_id: { $multiply: [{ $floor: { $divide: ["$ano_cerimonia", 10] } }, 10] }, total: { $sum: 1 }, cerimonias: { $addToSet: "$cerimonia" } } },{ $project: { total: 1, media: { $divide: ["$total", { $size: "$cerimonias" }] } } }, { $sort: { _id: 1 } },{ $group: { _id: null, primeira: { $first: "$_id" }, total_primeira: { $first: "$total" }, media_primeira: { $first: "$media" },ultima: { $last: "$_id" }, total_ultima: { $last: "$total" }, media_ultima: { $last: "$media" } } }, { $project: { _id: 0, primeira: 1, total_primeira: 1, ultima: 1, total_ultima: 1, crescimento_total_pct: { $round: [{ $multiply: [{ $subtract: [{ $divide: ["$total_ultima", "$total_primeira"] }, 1] }, 100] }, 1] },crescimento_media_por_cerimonia_pct: { $round: [{ $multiply: [{ $subtract: [{ $divide: ["$media_ultima", "$media_primeira"] }, 1] }, 100] }, 1] } } }]);

**Resultado (com o exercício 1.6):** as indicações passaram de 73 na década de 1920 para 876 na de 2020, um crescimento de **1.100%**. Na média por cerimônia, o crescimento foi de **242,9%**.

**Resultado (sem o exercício 1.6):** de 73 para 622 indicações, um crescimento de **752,1%**. Na média por cerimônia, **240,8%**.

**Nível 9: Questões Históricas e Sociais**

**9.1 Sidney Poitier foi o primeiro ator negro a ser indicado ao Oscar. Em que ano ele foi indicado? Por qual filme?**


categorias_unicas: { $first: "$categorias_unicas.n" }

} }

]);
