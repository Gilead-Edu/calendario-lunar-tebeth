# Calendário Lunar Hebreu — Algoritmo do Talmud Babilônico & Modelo Gilead

Este repositório reúne a documentação e a estrutura de publicação para o website interativo sobre o **algoritmo do calendário lunar hebreu**, construído com base nos registros do **Talmud Babilônico** e na mecânica orbital lunar aplicada ao **modelo Gilead**. A aplicação web apresenta uma visualização dinâmica do mês de **Tebeth (Tevet)** no intervalo de **9 de dezembro de 2026 a 6 de janeiro de 2027**, estruturado como um mês de **29 dias** com marcação dos quatro Shabbats mensais, citações históricas e logotipo dedicado.

## 1. Estrutura do Repositório para Publicação no GitHub

A publicação deste projeto no GitHub foi concebida para hospedagem estática direta (como o GitHub Pages), exigindo apenas a página HTML principal e este documento de referência na raiz do repositório. O arquivo da página interativa deve ser exportado diretamente do painel do Studio e salvo na raiz com o nome `index.html`, acompanhado deste `README.md`.

Para compreender como os dois arquivos se complementam na raiz do repositório, a distribuição dos componentes segue a organização descrita abaixo:

| Arquivo | Função no Repositório | Origem |
| :--- | :--- | :--- |
| `index.html` | Aplicação web estática, dinâmica e interativa para visualização do calendário de Tebeth | Exportado do painel do Studio (`Website de Astronomia`) |
| `README.md` | Documentação técnica, parâmetros astronômicos, metodologia talmúdica e referências | Documento de referência do projeto |

Essa separação mantém o código da interface autocontido em um único ponto de entrada para navegadores, enquanto o `README.md` documenta as regras de cálculo e as fontes primárias que sustentam o algoritmo exibido na página. Para publicar o site no GitHub Pages, o fluxo padrão consiste em três passos simples:

1. **Baixar o arquivo do website:** Exporte a página gerada no painel do Studio e renomeie o arquivo HTML para `index.html`.
2. **Enviar os arquivos ao repositório:** Adicione `index.html` e este `README.md` na raiz do repositório no GitHub.
3. **Ativar o GitHub Pages:** Nas configurações do repositório, habilite a publicação estática apontando para a raiz do branch principal.

## 2. Fundamentos Astronômicos e o Ciclo de 29,5 Dias

A precisão do calendário lunar depende da distinção entre o movimento da Lua em relação às estrelas fixas e seu realinhamento aparente com o Sol visto da Terra. Segundo dados astronômicos documentados pela **Ohio State University (Ast161)** e pela **CycleCalcs**, a Lua completa uma órbita sideral em aproximadamente **27,32 dias** (27,3 dias). Durante esse mesmo intervalo, a Terra avança cerca de 27° em sua própria órbita ao redor do Sol, o que exige que a Lua percorra aproximadamente **2,2 dias adicionais** para retornar à mesma fase de conjunção solar.

A tabela a seguir sintetiza os três parâmetros orbitais que governam o modelo apresentado no website:

| Parâmetro Orbital | Duração Média | Significado Astronômico |
| :--- | :--- | :--- |
| **Ciclo Sideral** | 27,3 dias (27,32 dias) | Órbita completa da Lua em relação às estrelas fixas |
| **Diferença de Realinhamento** | ~2,2 dias | Tempo extra necessário devido ao deslocamento orbital da Terra ao redor do Sol |
| **Ciclo Sinódico** | 29,5 dias (29,530589 dias) | Intervalo médio entre duas Luas Novas consecutivas (base dos calendários lunares) |

Conforme analisado por **The Lehrhaus** e **Chabad.org**, essa dinâmica foi registrada no tratado *Rosh Hashanah* (25a) do Talmud Babilônico por Rabban Gamliel, que estabeleceu que a renovação lunar (*molad*) não ocorre em menos de 29 dias e meio, dois terços de hora e 73 partes (*chalakim*) — o equivalente a **29 dias, 12 horas, 44 minutos e 3,3 segundos**, valor que difere por menos de meio segundo da medição astronômica moderna.

## 3. O Algoritmo Talmúdico e o Mês de Tebeth (2026–2027)

Como o calendário civil opera com dias inteiros enquanto o ciclo sinódico médio dura cerca de 29,5 dias, os meses lunares alternam entre **29 dias** (mês deficiente ou *chaser*) e **30 dias** (mês pleno ou *malei*), com Kislev e Tevet (Tebeth) sujeitos a essa variação conforme descrito por **Chabad.org**. De acordo com **Talmudology (*Rosh Hashanah* 20b)** e **Sefaria (*Rosh Hashanah* 24a)**, durante a conjunção astronômica a face iluminada da Lua permanece invisível da Terra; somente após a saída da conjunção o primeiro crescente torna-se observável no céu vespertino, permitindo que o Sinédrio santificasse o novo mês (*Kiddush HaChodesh*) a partir do testemunho visual.

Na configuração adotada para o website, o algoritmo aplica essas etapas ao ciclo de **Tebeth** entre **9/12/2026 e 6/1/2027**, operando exclusivamente como um mês de **29 dias** (sem o dia 30). A sequência lógica que estrutura o calendário segue quatro passos contínuos:

1. **Identificação da Lua Nova e transição inicial:** Reconhecimento do ingresso da Lua Nova e do intervalo de invisibilidade orbital até o surgimento do primeiro crescente visível.
2. **Estabelecimento do verdadeiro 1º dia (*Rosh Chodesh*):** Fixação do início oficial do mês de Tebeth em **9 de dezembro de 2026**, iniciando a contagem ordinal da semana hebraica em *Yom Rishon* (Primeiro Dia).
3. **Alinhamento dos 4 Shabbats mensais:** Conforme a estrutura ordinal documentada pela **Hebrew Podcasts**, a contagem de sete dias a partir de *Yom Rishon* posiciona sistematicamente os quatro Shabbats nos dias **7, 14, 21 e 28** do mês.
4. **Encerramento do ciclo em 29 dias:** Sem o dia 30, o mês de Tebeth conclui-se em **6 de janeiro de 2027**, deixando **1 dia de transição lunar** após o quarto Shabbat (dia 28) até a chegada da próxima Lua Nova.

## 4. Referência Visual e Experiência Interativa

Para organizar dados cronológicos, parâmetros astronômicos e eventos mensais com clareza analítica, a interface do website toma como referência estrutural o painel de monitoramento digital **MonitorWorld (*Current Wars 2026*)**. Essa inspiração traduz-se em uma apresentação orientada a indicadores, listas cronológicas estruturadas e visualização interativa do calendário de Tebeth, permitindo inspecionar cada dia do ciclo de 29 dias e acompanhar a relação entre as fases lunares e os Shabbats.

## 5. Fontes e Citações

O conteúdo histórico, rabínico e astronômico exibido na aplicação e documentado neste repositório fundamenta-se nas seguintes fontes de referência:

| Fonte | Obra ou Artigo | Contribuição para o Projeto |
| :--- | :--- | :--- |
| **Sefaria** | *Rosh Hashanah* 24a | Texto primário talmúdico sobre o testemunho visual e a santificação da Lua Nova |
| **Talmudology** | *Rosh Hashanah* 20b ~ *When can the New Moon be Seen?* | Análise entre conjunção astronômica e visibilidade do primeiro crescente |
| **The Lehrhaus** | *The Jewish Calendar: A Scientific Perspective* | Perspectiva científica sobre o *molad* e a alternância entre observação e cálculo |
| **Chabad.org** | *Molad Times & Lunar Calculation* e *Why is Rosh Chodesh sometimes one day and sometimes two?* | Detalhamento do cálculo de 29d 12h 793 *chalakim* e variações de 29/30 dias em Kislev e Tevet |
| **Ohio State Astronomy** | *Lecture 8: The Phases of the Moon* | Dados acadêmicos sobre os períodos sideral (27,3d), sinódico (29,5d) e diferença de 2,2 dias |
| **CycleCalcs** | *The Synodic Month: New Moon to New Moon* | Decomposição técnica dos ciclos lunares de 29,53 e 27,32 dias |
| **Hebrew Podcasts** | *Hebrew Calendar & Rosh Chodesh Overview* | Estrutura ordinal dos dias da semana (*Yom Rishon* ao *Shabbat*) |
| **Jewish Encyclopedia** | *Calendar, History of (Babylonian & Talmudic Periods)* | Contexto histórico dos períodos babilônico e talmúdico do calendário hebreu |
| **MonitorWorld** | *Current Wars 2026: Live List and Map of Ongoing Wars* | Referência de arquitetura visual e painel analítico digital |
