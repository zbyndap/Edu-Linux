# Zadání: výuková aplikace „[číslo]. [téma]“

## 1. Základ
- Projekt: Edu-Linux, předmět [Serverové služby], [4. ročník], SPŠ EI Ostrava
- Rozsah: [1] vyučovací hodina (45 min)
- Výstup: jeden samostatný soubor `kapitoly/[NN-téma].html`
- Metoda: challenge based learning (výzva → zkoumání → jednání → hodnocení → reflexe)

## 2. Vstupy (použij v tomto pořadí)
1. **Šablona aplikace:** `aplikace-navrh.md` – struktura kapitoly, hodnoticí rubrika, sebehodnocení, reflexe, zdroje.
2. **Grafický manuál:** `graficky-manual_1.md` – zenový styl, bílé pozadí vhodné pro projekci, SVG obrázky, barvy a písmo.
3. **Vzorová kapitola:** `kapitoly/[předchozí kapitola].html` – kopíruj stavbu a vykreslovací kód, měň jen obsah.
4. **Teorie od učitele:** `Linux-vyuka-spsei-opraveno.docx` – výchozí obsah a pořadí témat. Není to zdroj pro citaci.

## 3. Ověření správnosti a aktuálnosti
- Každé tvrzení, volbu, výchozí hodnotu a verzi porovnej s **oficiálními zdroji**: man stránky (manpages.debian.org), dokumentace Debianu, RFC, IANA a upstream projektu.
- Cílová platforma: **Debian [13]**. Zkontroluj verze balíků a zastaralé postupy (např. `netstat` → `ss`).
- Rozpor mezi docx a zdrojem: v aplikaci použij zdroj a v závěrečné zprávě rozpor popiš.
- Co nelze ověřit, výslovně označ („neověřeno“). Nic si nevymýšlej.
- Na konci stránky tabulka zdrojů (název, URL, typ, poznámka). Docx se necituje.

## 4. Praktické úkoly
- Všechny příkazy **nejdřív vyzkoušej v sandboxu** (izolovaném testovacím prostředí) a ověř skutečné výstupy a chybové hlášky.
- Žáci pracují jen v **izolovaných virtuálních strojích**, nikdy na ostrém serveru.
- Pokud sandbox neodpovídá cílové platformě (např. Ubuntu místo Debianu), napiš to.
- Úkoly jsou po krocích očíslované (A1.1, A1.2 …), s kontrolou výsledku po každém kroku.
- Příkazy s řešením jsou schované pod „Zobrazit řešení“, spolu se vzorovými odpověďmi na vysvětlovací otázky.
- Úkol má vždy: cíl, kroky, očekávaný výsledek a úklid do výchozího bezpečného stavu.

## 4a. Zadání cvičení (doplň)
**Cíle:** [co žák po hodině zvládne]

**Teoretický úvod:** [3–5 vět]

**Metodika práce:** [dvojice / dva virtuální stroje / ověřit po každém kroku]

**Část A:** [název] – [kroky]

**Část B:** [název] – [kroky]

**Část C:** [název] – [kroky]

## 5. Požadavky na kapitolu
- Části: Engage (výzva) · Investigate (zkoumání) · kvíz · Act (zadání) · Evaluate (hodnocení) · Reflect · zdroje.
- Hodnoticí rámec: 4 kritéria (teorie 25 %, praxe 40 %, aplikace 20 %, samostatnost 15 %).
- 8 položek sebehodnocení, 4 reflexní otázky, odkaz na Tuxíka.
- Grafika: 1–2 SVG, popisky nesmí přetékat, text čitelný při projekci.

## 6. Kontrola před odevzdáním
- [ ] stránka se načte bez chyb v konzoli
- [ ] obrázky zkontrolované vizuálně
- [ ] příkazy otestované v sandboxu
- [ ] zdroje ověřené a uvedené
- [ ] aktualizovaný rozcestník `index.html`

## 7. Odevzdání
Soubor ulož do `kapitoly/`, uprav `index.html` a v odpovědi uveď: výsledek, co nebylo ověřeno, a rozpory mezi docx a oficiálními zdroji.
