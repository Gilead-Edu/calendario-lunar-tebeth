# Curso Gilead — Astrologia Qabbalística

> **Conhecimento, Tradição e Investigação**

Plataforma web estática em **HTML, CSS e JavaScript** dedicada à investigação integrada entre **astronomia lunar** (movimentos sinódico e sideral), **calendário hebraico**, **zodíaco sideral** e **simbolismo qabbalístico** (Sefirot, planetas clássicos e Gematria).

---

## Arquitetura do Website (5 Páginas)

| Página | Módulo | Conteúdo Principal |
| :--- | :--- | :--- |
| **01** | **Portal** | Apresentação do projeto, proposta metodológica e os cinco fundamentos (Astronomia Lunar, Calendário Luni-Solar, Astrologia Sideral, Qabbalah e Gematria). |
| **02** | **Calendário Lunar** | Ciclo sinódico de 29,5 dias (ciclo de **Kislev**, de **10/11** a **08/12**, sem dia 30), início convencional em **Yom Rishon**, simbolismo do número **8**, quatro fases lunares e distinção entre dia civil gregoriano e dia hebraico (iniciado ao pôr do sol). |
| **03** | **Sideral e Tropical** | Comparação entre o zodíaco tropical (equinócios e solstícios) e o zodíaco sideral (estrelas fixas e *ayanāṃśa*), precessão dos equinócios e a vantagem metodológica do sistema sideral para acompanhar as posições reais diante do fundo estelar. |
| **04** | **Conversor** | Ferramenta interativa para converter datas de nascimento do calendário gregoriano para o Lunar Sideral, exibindo UTC, Dia Juliano (JD), idade da Lua, fase lunar, dia do mês lunar Gilead e longitudes eclípticas sideral e tropical. |
| **05** | **Análise Qabbalística** | Correspondências simbólicas com as **dez Sefirot** e os **sete planetas clássicos**, o papel central da Lua (fase sinódica + posição sideral) e o método interpretativo Gilead (*Peshat, Remez, Derash, Sod* e *Ma'aseh*). |

---

## Parâmetros Astronômicos e Nota Metodológica

* **Mês sinódico médio:** `29,53059 dias` (~29 dias, 12 horas e 44 minutos; referência rabínica tradicional de 29 dias, 12 horas e 793 partes).
* **Mês sideral médio:** `27,32166 dias` (retorno da Lua à mesma posição em relação às estrelas fixas).
* **Marco mensal:** Lua Nova astronômica (conjunção Sol–Lua), com início convencional em *Yom Rishon* no método Gilead.
* **Transparência epistêmica:** O projeto separa explicitamente dados astronômicos observacionais, convenções calendáricas próprias do método Gilead e leituras simbólicas ou espirituais da tradição qabbalística.

---

## Como Publicar no GitHub Pages

O website foi gerado como um arquivo HTML único e autocontido (estilos e scripts integrados). Para colocá-lo no ar gratuitamente via **GitHub Pages**:

1. Baixe o arquivo HTML do website no painel **Studio** e renomeie-o para **`index.html`**.
2. Coloque **`index.html`** e este **`README.md`** na raiz do seu repositório no GitHub (branch `main`).
3. No GitHub, acesse **Settings → Pages**.
4. Em **Build and deployment**, selecione:
   * **Source:** `Deploy from a branch`
   * **Branch:** `main` e pasta `/ (root)`
5. Clique em **Save**. Após alguns instantes, o GitHub exibirá a URL pública do seu site.

---

## Fontes de Fundamentação

* **Tradição Judaica:** *Talmud Bavli* (*Rosh Hashanah* 20a–25a); Maimônides (*Mishneh Torah — Hilchot Kiddush HaChodesh*); *Sefer Yetzirah*.
* **Estudos de Kabbalah:** Gershom Scholem (*Major Trends in Jewish Mysticism*); Moshe Idel (*Kabbalah: New Perspectives*).
* **Astronomia e Cálculo:** Jean Meeus (*Astronomical Algorithms*); *Explanatory Supplement to the Astronomical Almanac*; *Swiss Ephemeris* / *JPL Development Ephemeris (DE)*.
